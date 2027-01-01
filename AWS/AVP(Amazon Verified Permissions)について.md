# Amazon Verified Permissions（AVP）
- 自作アプリケーション向けの **認可（Authorization）** のマネージドサービス
- ポリシー言語は **[Cedar](https://docs.cedarpolicy.com/)**。2026年12月時点でAVPが使っているのは **Cedar 4.12**
- 認可ロジックをアプリのコードから切り出して、ポリシーとして一元管理できる
- **認証（Authentication）はしない**。principalは別の手段（Cognito、OIDC IdPなど）で認証済みであることが前提
- 対応モデル
  - **RBAC**: ロール（グループ）ベース
  - **ABAC**: 属性ベース
  - **ReBAC**: 関係ベース（エンティティの階層やポリシーテンプレートで表現）

## 他サービスとの役割分担

| サービス | 役割 |
|---|---|
| IAM | **AWSリソース**に対する認可 |
| Cognito | アプリのユーザの認証、トークン発行 |
| AVP | **自作アプリのリソース・操作**に対する認可 |
| AgentCore Policy | AIエージェントがAgentCore Gateway経由でツールを呼ぶ際の認可（同じくCedarを使う別サービス） |

## 全体像

```mermaid
flowchart LR
    U[ユーザ] -->|認証| IdP[Cognito / OIDC IdP]
    IdP -->|ID / Access Token| U
    U -->|リクエスト + Token| APP["アプリ / Lambda Authorizer<br>(PEP)"]
    APP -->|"IsAuthorized(WithToken)"| AVP["AVP<br>(PDP)"]
    AVP -->|ALLOW / DENY| APP
    PS[("Policy Store<br>Schema / Policy / Template")] --- AVP
```

- **PDP**（Policy Decision Point）: 許可・拒否を判定する役割。ここではAVP
- **PEP**（Policy Enforcement Point）: 判定結果に従ってアクセスを通す・止める役割。ここではアプリ / Lambda Authorizer
- AVPは判定（PDP）をするだけで、**結果を強制する（PEP）のはアプリ側の責任**
- AVPはユーザやリソースのデータを持たない。判定に必要な属性や階層は**リクエストのたびに渡す**（もしくはトークンから取り込む）

---

# Cedar
- AWSが開発してOSS化した、**認可ポリシーを書くための言語**（Apache-2.0、Rust実装）
- ポリシーと、それをもとに認可を判定する仕組みを提供する
- 設計の狙いは、表現力、性能、**分析可能性**（自動推論でポリシーを分析できる）

## 基本構造（principal / action / resource / context）
- 認可リクエストは「**principal**は、**context**の状況で、**resource**に**action**してよいか？」という問いになる

| 要素 | 意味 | 値 | 例 |
|---|---|---|---|
| principal | 操作する主体 | エンティティ | `DocApp::User::"alice"` |
| action | 行う操作 | エンティティ | `DocApp::Action::"view"` |
| resource | 操作の対象 | エンティティ | `DocApp::Document::"doc-1"` |
| context | リクエスト時の状況（MFAの有無、接続元IPなど） | Record | `{ "mfa": true }` |

## エンティティ
- principal、action、resourceは、すべて**エンティティ**
- **型とID**の組（UID）で識別する。書式は`名前空間::型::"ID"`
- 持てる情報
  - **属性（attributes）**: キーと値の組。例: ドキュメントの`owner`、`isPrivate`
  - **親（parents）**: 階層やグループを表す。例: `alice`の親が`UserGroup::"editors"`。グループは入れ子にできる
  - **タグ（tags）**: 属性と同じ形式のキーと値。`hasTag`と`getTag`で参照する
- 名前空間（`DocApp::`）は型名の接頭辞で、入れ子にできる

## データ型
| 分類 | 型 |
|---|---|
| 基本 | Bool、String、Long（64bit符号付き整数）、Set（`[...]`）、Record（`{...}`）、Entity |
| 拡張 | `decimal("1.23")`（小数点以下4桁まで）、`ip("10.0.0.0/24")`、`datetime("2026-01-01T00:00:00Z")`、`duration("2h30m")` |

## ポリシーの構造
```
@id("...")                          // アノテーション（任意）
effect (principal, action, resource) // effectとscope（必須）
when { 条件 }                        // 条件（任意）
unless { 条件 };                     // 条件（任意）
```

- **effect**: `permit`（許可）か`forbid`（禁止）
- **scope**: 対象となるprincipal、action、resourceを絞る。3つとも書く必要があり、`principal`のように名前だけを書くと「すべて」が対象
- **条件**: `when`がすべて`true`、かつ`unless`がすべて`false`のときに成立する
- 末尾は`;`

## ポリシーの例
```cedar
// RBAC: editorsグループはドキュメントを閲覧できる
permit (
  principal in DocApp::UserGroup::"editors",
  action == DocApp::Action::"view",
  resource
);

// ABAC: 所有者は閲覧・削除できる
permit (
  principal,
  action in [DocApp::Action::"view", DocApp::Action::"delete"],
  resource
)
when { resource.owner == principal };

// 禁止ルール: MFAなしではprivateなドキュメントに何もできない
forbid (principal, action, resource)
when { resource.isPrivate }
unless { context.mfa };
```

## 評価ルール
以下の例では、次の2つのポリシーがあり、`doc-1`の所有者は`bob`とする。

```cedar
// P1: 所有者は閲覧できる
permit (principal, action == DocApp::Action::"view", resource)
when { resource.owner == principal };

// P2: MFAなしではprivateなドキュメントを操作できない
forbid (principal, action, resource)
when { resource.isPrivate }
unless { context.mfa };
```

1. **forbidが1つでも成立すれば DENY**（permitより優先）

   ```text
   リクエスト: bobが doc-1 を view（isPrivate = true、mfa = false）

   P1（permit）: 成立    … bobは所有者
   P2（forbid）: 成立    … privateで、MFAなし
   判定: DENY            … permitが成立していても、forbidが優先
   ```

2. それ以外で、permitが1つでも成立すれば ALLOW

   ```text
   リクエスト: bobが doc-1 を view（isPrivate = false、mfa = false）

   P1（permit）: 成立    … bobは所有者
   P2（forbid）: 不成立  … privateではない
   判定: ALLOW
   ```

3. どれも成立しなければ DENY（デフォルト拒否）

   ```text
   リクエスト: carolが doc-1 を view（isPrivate = false、mfa = false）

   P1（permit）: 不成立  … carolは所有者ではない
   P2（forbid）: 不成立  … privateではない
   判定: DENY            … 禁止されていなくても、許可がなければ拒否
   ```

> [!CAUTION]
> **評価中にエラーになったポリシーは、スキップされる**。`forbid`がエラーになると禁止が効かず、ALLOWになり得る。  
> 任意属性は`has`で存在確認する、`STRICT`検証を有効にする、レスポンスの`errors`を監視する、といった対策を取る。

### エラーでスキップされる例
`department`属性が任意（持たないユーザもいる）で、`STRICT`検証を使っていない場合。

```cedar
// P1: 誰でも閲覧できる
permit (principal, action == DocApp::Action::"view", resource);

// P2: 部署が一致しなければ禁止（したつもり）
forbid (principal, action, resource)
unless { principal.department == resource.department };
```

```text
リクエスト: dave（departmentなし）が、department = "sales" のドキュメントを view

P1（permit）: 成立
P2（forbid）: エラー  … daveにdepartment属性がない → P2はスキップされる
判定: ALLOW           … 部署が分からないユーザに閲覧できてしまう
```

### 対策1: `has`で存在確認する
属性がなければ`unless`が`false`になり、`forbid`が成立する。

```cedar
forbid (principal, action, resource)
unless {
  principal has department &&
  resource has department &&
  principal.department == resource.department
};
```

| daveの`department` | ドキュメントの`department` | 修正前 | 修正後 |
|---|---|---|---|
| なし | `sales` | **ALLOW** | DENY |
| `dev` | `sales` | DENY | DENY |
| `sales` | `sales` | ALLOW | ALLOW |

### 対策2: `STRICT`検証を有効にする
スキーマで任意属性（`"required": false`）と定義しておくと、`has`なしで参照するポリシーは**作成・更新の時点で失敗する**。

```json
"User": {
  "shape": {
    "type": "Record",
    "attributes": {
      "department": { "type": "String", "required": false }
    }
  }
}
```

```text
修正前のP2を登録しようとすると、検証エラーになる（Cedar SDKのメッセージ）

unable to guarantee safety of access to optional attribute `department`
on entity type `DocApp::User`
```

```terraform
resource "aws_verifiedpermissions_policy_store" "this" {
  validation_settings {
    mode = "STRICT"
  }
}
```

- `Document`の`department`も任意なら、同じように定義する
- 既存のポリシーは再検証されないので、`OFF`から切り替えた場合は、ポリシーを更新し直して確認する

### 対策3: レスポンスの`errors`を監視する
エラーがあっても`decision`は返るので、アプリ（PEP）側で確認する。

```json
{
  "decision": "ALLOW",
  "determiningPolicies": [{ "policyId": "<P1のID>" }],
  "errors": [{ "errorDescription": "<P2の評価で発生したエラーの内容>" }]
}
```

```python
import logging

logger = logging.getLogger(__name__)

res = avp.is_authorized(**request)  # requestは認可リクエストの内容

if res["errors"]:
    # ログに残して、アラートの対象にする
    logger.error("policy evaluation error: %s", res["errors"])

# エラーが1件でもあれば拒否する（fail closed）
allowed = res["decision"] == "ALLOW" and not res["errors"]
```

- 上のコードは安全側に倒す例。`permit`のエラーでも拒否になるので、可用性への影響も考えて決める

## 主な構文
| 構文 | 意味 |
|---|---|
| `==` / `!=` | 一致 / 不一致（`!=`は`when`/`unless`内のみ） |
| `in` | 階層・グループの所属（推移的） |
| `is` | エンティティタイプの判定 |
| `has` | 属性の存在確認 |
| `like` | `*`ワイルドカードのマッチ |
| `.contains()` `.containsAll()` `.containsAny()` `.isEmpty()` | Set操作 |
| `@id("...")` など | アノテーション（評価には影響しない） |

---

# 主要コンポーネント

## Policy Store
- ポリシー、ポリシーテンプレート、スキーマを入れるコンテナ
- 基本は**アプリごとに1つ**、マルチテナントではテナントごとに1つという構成も可能

> [!CAUTION]
> **削除保護（Deletion protection）は、コンソールで作ると有効だが、API/SDKで作ると無効**。CLIやIaCで作る場合は明示的に有効化する。  
> Policy Storeを削除すると、スキーマ、ポリシー、テンプレート、エイリアスもすべて消える。

### Policy Store Alias（2026年4月〜）
- `policy-store-alias/<name>` という名前で、`policyStoreId`の代わりに指定できる
- テナントID → Policy Store IDの対応表を自前で持たなくてよくなる
- 仕様
  - アカウント・リージョン内で一意、大文字小文字を区別、名前の変更は不可
  - 1つのPolicy Storeに複数のエイリアスを付けられる（デフォルト上限10）
  - `DeletePolicyStore`の指定には使えない
  - IAMポリシーの`Resource`で**Policy Storeを指すためには使えない**（Alias名もAliasのARNも）。AliasのARNは、Alias自体の権限の指定に使う
  - 秘密情報ではない（CloudTrailに平文で出ることがある）
- 削除
  - デフォルトは**ソフトデリート**（`PendingDeletion`になり、名前が24時間予約される）
  - `--deletion-mode HardDelete`で即時削除できる。ただし結果整合性のため、同じ名前をすぐ別のStoreに向けると、しばらく旧Storeに解決される可能性がある
- **Policy Storeの切り替えには使わない**（公式の注意）
  - 向き先の変更は削除と再作成になり、アトミックではない。しばらくの間、新旧どちらのStoreでも判定され得る
  - Storeを移行するときは、新Storeに別のAliasを付けて、**アプリ側の設定（フィーチャーフラグなど）で切り替える**

> [!IMPORTANT]
> **Alias経由でAPIを呼ぶには、Aliasに対する`verifiedpermissions:GetPolicyStoreAlias`の権限も必要**。Policy Storeに対する`IsAuthorized`などの権限だけでは足りない。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "verifiedpermissions:GetPolicyStoreAlias",
      "Resource": "arn:aws:verifiedpermissions:ap-northeast-1:123456789012:policy-store-alias/docapp"
    },
    {
      "Effect": "Allow",
      "Action": "verifiedpermissions:IsAuthorized",
      "Resource": "arn:aws:verifiedpermissions::123456789012:policy-store/PSEXAMPLEabcdefg111111"
    }
  ]
}
```

- AliasのARNにはリージョンが入り、Policy StoreのARNには入らない

## Schema
- 「このアプリに、**どんなエンティティ、属性、操作があるか**」を宣言する型定義（データベースのテーブル定義に近い）
  - 操作ごとに、対象にできるプリンシパルとリソース、`context`の型も定義する
  - 誰に何を許可するかはポリシーで書く
- 任意だが、本番では強く推奨
- `ValidationSettings`の`Mode`で、ポリシーをスキーマと照合するかを決める（ポリシーストア単位）
  - `STRICT`：スキーマに合わないポリシーやテンプレートは、作成・更新時にエラーになる。**スキーマが必須**（ないとポリシーを登録できない）
  - `OFF`：照合しない
- スキーマを変更しても、**既存のポリシーは再チェックされない**
  - 属性の改名や削除をするときは、関係するポリシーとアプリも一緒に直す

下のスキーマの例で宣言していること

| 宣言すること | 例 |
|---|---|
| どんなエンティティタイプがあるか | `User`、`UserGroup`、`Document` |
| タイプの親子関係 | `User`は`UserGroup`に所属できる |
| タイプが持つ属性と、その型 | `Document`は`owner`（User）と`isPrivate`（Boolean）を持つ |
| どんなアクションがあるか | `view`、`delete` |
| アクションの対象 | `view`は、`User`が`Document`に対して行う |
| アクションで渡すcontext | `mfa`（Boolean） |

```json
{
  "DocApp": {
    "entityTypes": {
      "UserGroup": {},
      "User": {
        "memberOfTypes": ["UserGroup"]
      },
      "Document": {
        "shape": {
          "type": "Record",
          "attributes": {
            "owner": { "type": "Entity", "name": "User" },
            "isPrivate": { "type": "Boolean" }
          }
        }
      }
    },
    "actions": {
      "view":   { "appliesTo": { "principalTypes": ["User"], "resourceTypes": ["Document"], "context": { "type": "Record", "attributes": { "mfa": { "type": "Boolean" } } } } },
      "delete": { "appliesTo": { "principalTypes": ["User"], "resourceTypes": ["Document"], "context": { "type": "Record", "attributes": { "mfa": { "type": "Boolean" } } } } }
    }
  }
}
```

### namespace
- **型名の前に付ける、グループ名のようなもの**（プログラミング言語のパッケージ名に近い）
- `DocApp::User::"alice"`の`DocApp`の部分。`DocApp::User`と`BillingApp::User`は別の型になる
- スキーマのJSONでは、一番外側のキー（上の例では`"DocApp"`）
- 1つのPolicy Storeで**複数Namespaceに対応**（2026年5月〜、上限100）

### スキーマが必要な理由
**スキーマで検証しないと、ポリシーの書き間違いが黙って通ってしまう。**

| 書き間違い | 検証がない場合 | `STRICT`検証の場合 |
|---|---|---|
| `forbid ... when { resource.isPrivte }`（属性名） | 評価エラーで`forbid`がスキップされ、**ALLOWになる** | 登録に失敗する |
| `forbid ... when { resource.isPrivate == "true" }`（型） | エラーも出ず常に不成立で、**ALLOWになる** | 登録に失敗する |
| `action == DocApp::Action::"veiw"`（アクション名） | どのリクエストにも一致せず、気づきにくい | 登録に失敗する |

- 上の2つの「ALLOWになる」は、別の`permit`が成立する場合
- **スキーマを登録するだけでは検証されない**。Policy Storeの検証モードを`STRICT`にする

### APIでの登録（`cedarJson`キー）
- `cedarJson`は、**「中身はCedarのJSON形式のスキーマ」という目印**
- 値はJSONオブジェクトではなく、**JSONを文字列にしたもの**を入れる

```python
import json

import boto3

avp = boto3.client("verifiedpermissions")

schema = {"DocApp": {"entityTypes": {...}, "actions": {...}}}  # 中身は上のスキーマ（...は省略）

avp.put_schema(
    policyStoreId="PSEXAMPLEabcdefg111111",
    definition={"cedarJson": json.dumps(schema)},  # 文字列にして渡す
)
```

- Terraformでは、`aws_verifiedpermissions_schema`の`definition.value`に`jsonencode(...)`を渡す（`cedarJson`は書かない）

### 検証モード（Validation mode）
- `STRICT`（推奨）と `OFF`
- `STRICT`では、スキーマに合わないポリシーやテンプレートの作成・更新が失敗する
- 開発中はOFF、テスト以降はSTRICTが公式の推奨

> [!IMPORTANT]
> **スキーマを変更しても、既存のポリシーは再検証されない**。次にそのポリシーを更新するときに、新しいスキーマで検証される。

## Policy
- [Cedar](#cedar)で書いた`permit` / `forbid`の文（書き方と評価ルールは[Cedar](#cedar)を参照）

### ポリシーの種類
- **Static policy**: principalやresourceを直接書いたポリシー
  - 更新できるのは **action**、**条件（`when`/`unless`）**、**ポリシー名** だけ
  - effect（`permit`/`forbid`）、principal、resourceを変えるには、削除して作り直す
- **Template-linked policy**: テンプレートから作るポリシー
  - 直接は編集できない。テンプレートを更新すると、**紐づく全ポリシーに反映される**

### Policy Template
- `?principal`と`?resource`のプレースホルダを持つ雛形（プレースホルダはこの2つのscopeのみ）

```cedar
permit (
  principal == ?principal,
  action in [DocApp::Action::"view"],
  resource == ?resource
);
```

- 「ユーザAにドキュメントXを共有する」のような、個別の権限付与に使う
- AVPではテンプレートのprincipalとresourceを**無制約にできない**（純粋なCedarとの違い）

### ポリシー名（2026年4月〜）
- ポリシーとテンプレートに`name/<任意の名前>`を付けて、IDの代わりに指定できる
- Policy Store内で一意

---

# 認可API

| API | principalの指定 | 件数 |
|---|---|---|
| `IsAuthorized` | 呼び出し側がエンティティを指定 | 1 |
| `IsAuthorizedWithToken` | ID/Access Token（JWT） | 1 |
| `BatchIsAuthorized` | 呼び出し側がエンティティを指定 | 1〜30 |
| `BatchIsAuthorizedWithToken` | JWT（1 principal） | 1〜30 |

- `BatchIsAuthorized`は、全リクエストで**principalかresourceのどちらかが同一**である必要がある
  - entitiesはprincipal、resourceそれぞれ最大100件
  - 専用のIAMアクションはなく、`verifiedpermissions:IsAuthorized`で許可する
- `WithToken`系では、principalやグループの情報を`entities`で追加できない（すべてトークンに含める）

## リクエスト例（boto3）

```python
import boto3

avp = boto3.client("verifiedpermissions")

res = avp.is_authorized(
    policyStoreId="policy-store-alias/docapp",  # AliasにはGetPolicyStoreAliasの権限も必要
    principal={"entityType": "DocApp::User", "entityId": "alice"},
    action={"actionType": "DocApp::Action", "actionId": "view"},
    resource={"entityType": "DocApp::Document", "entityId": "doc-1"},
    context={"contextMap": {"mfa": {"boolean": True}}},
    entities={
        "entityList": [
            {
                "identifier": {"entityType": "DocApp::User", "entityId": "alice"},
                "parents": [{"entityType": "DocApp::UserGroup", "entityId": "editors"}],
            },
            {
                "identifier": {"entityType": "DocApp::Document", "entityId": "doc-1"},
                "attributes": {
                    "owner": {"entityIdentifier": {"entityType": "DocApp::User", "entityId": "bob"}},
                    "isPrivate": {"boolean": False},
                },
            },
        ]
    },
)

print(res["decision"])  # ALLOW / DENY
```

## レスポンス

```json
{
  "decision": "ALLOW",
  "determiningPolicies": [{ "policyId": "SPEXAMPLEabcdefg111111" }],
  "errors": []
}
```

- `determiningPolicies`: 判定を決めたポリシー。どれにも一致せずDENYの場合は空
- `errors`: 評価中のエラー。**HTTP 200のまま返る**ので、アプリ側で確認する

## 純粋なCedarとの主な違い
- entitiesのJSON形式が違う（`uid`→`identifier`、`attrs`→`attributes`、値は型名でラップするなど）。`cedarJson`で渡すこともできる
- スキーマに定義したアクショングループは、自動でentitiesに追加される
- サイズ上限がある（後述）

---

# Identity Source（Cognito / OIDC連携）
- JWTを渡すと、AVPがトークンを検証してprincipalと属性を組み立てる
- **1つのPolicy StoreにつきIdentity Sourceは1つ**（引き上げ不可）

## トークンの種類とマッピング

| トークン | クレームの入り先 | 向いている用途 |
|---|---|---|
| ID Token | principalの属性 | ABAC |
| Access Token | `context.token.*` | グループクレームを使ったRBAC |

- `cognito:groups`などのグループクレームは、principalの親グループになる
- `:`を含むクレームは`principal["cognito:username"]`のように書く
- **後からトークンの種類を変えると、ポリシーとスキーマの大幅な作り直しになる**ので、最初に決める

## Cognito
- entityIdは **`<userPoolId>|<sub>`** 形式
  - 例: `DocApp::User::"ap-northeast-1_XXXXXXXXX|a1b2c3d4-..."`
- User PoolはPolicy Storeと**同じAWSアカウント**である必要がある
- app client IDの検証: ID Tokenは`aud`、Access Tokenは`client_id`

> [!CAUTION]
> `cognito:groups`はグループ名しか持たない。グループを削除して同じ名前で作り直すと同一扱いになるので、ポリシー側の参照も消す

## OIDC
- `.well-known/openid-configuration`を公開しているissuerが必要
- entityIdのプレフィックスはCLI/APIで指定できる（コンソールのデフォルトはissuerから`https://`を除いた値）
- audienceの検証
  - ID Token: `aud`
  - Access Token: `aud`。なければ`cid`か`client_id`
- **AVPはトークンの種類を検証しない**（標準のクレームがないため）

> [!CAUTION]
> - **トークンの失効は確認されない**。失効済みトークンや削除済みユーザでも、有効期限内ならALLOWになり得る。有効期限を短くするなどで対応する

---

# 組み込みパターン

## API Gateway（REST API）+ Lambda Authorizer
- コンソールのウィザードが、APIのパスとメソッドを取り込んで、Policy Store、Lambda Authorizerなどを作る
- 流れ
  1. ユーザがCognito / OIDCでログインしてトークンを取得
  2. トークンをヘッダーに付けてAPIを呼ぶ
  3. Lambda Authorizerが`IsAuthorizedWithToken`を呼ぶ（action = メソッド+パス。例: `MyAPI::Action::get /photo`）
  4. ALLOW / DENYをAPI Gatewayに返す
- 注意点
  - 認可結果のキャッシュTTLはデフォルト**120秒**（権限変更やトークン失効の反映が遅れる）
  - APIの取り込みは**作成時点のスナップショット**
  - ウィザードで作ったものはそのまま本番に使わず、Terraformに落とし込む
  - プライベートVPCに限定されたAPIには対応できない

---

# Terraform
- 確認時点のバージョン: `hashicorp/aws` 6.75.0、`hashicorp/awscc` 1.112.0（どちらも2026年12月3日リリース）

## 作れる範囲

| AVPの機能 | `aws`（`aws_verifiedpermissions_*`） | `awscc`（`awscc_verifiedpermissions_*`） |
|---|---|---|
| Policy Store（検証モード、削除保護、タグ） | ✅ `policy_store` | ✅ `policy_store` |
| スキーマ | ✅ `schema` | ✅ `policy_store`の`schema` |
| Static / Template-linkedポリシー | ✅ `policy` | ✅ `policy` |
| ポリシーテンプレート | ✅ `policy_template` | ✅ `policy_template` |
| Identity Source（Cognito / OIDC） | ✅ `identity_source` | ✅ `identity_source` |
| カスタマーマネージドキー | ❌ | ✅ `policy_store`の`encryption_settings` |
| Policy Store Alias | ❌（[PR #48911](https://github.com/hashicorp/terraform-provider-aws/pull/48911)が未マージ） | ✅ `policy_store_alias` |
| ポリシー / テンプレートの`name` | ❌（[Issue #52080](https://github.com/hashicorp/terraform-provider-aws/issues/52080)が未解決） | ✅ `name` |
| AliasのHardDelete指定 | ❌ | ❌ |

## 注意点
- `deletion_protection`は**デフォルトで`DISABLED`**。`ENABLED`のStoreを`terraform destroy`するときは、先に`DISABLED`にしてapplyする
- `STRICT`では、ポリシーやテンプレートに`depends_on`でスキーマを指定する（スキーマより先に作られないように）
- `aws_verifiedpermissions_policy`は、`statement`の**effect、principal、resourceを変えると作り直し**になる（actionと条件の変更はその場で更新）
  - デフォルトは削除してから作成。`forbid`は`create_before_destroy`を付けて、禁止ルールがない時間を作らない
- Cognitoのグループは、ポリシーでは`UserGroup::"<userPoolId>|<グループ名>"`と書く
- カスタマーマネージドキーは**Policy Storeの作成時にしか指定できない**
  - Terraformの実行ロールには`kms:Decrypt`、`kms:Encrypt`、`kms:ReEncryptTo`、`kms:ReEncryptFrom`、`kms:DescribeKey`、`kms:GenerateDataKeyWithoutPlaintext`が必要
  - 認可APIを呼ぶアプリのロールには`kms:Decrypt`が必要

## サンプルの検証状況
- 下の2つは`terraform validate`と、モックプロバイダを使った`terraform test`が通ることを確認済み（Terraform 1.17.3）
- 1つ目のポリシーは、Cedar SDK 4.12.0の`STRICT`検証と判定テストも確認済み
- **実際のAWSアカウントへのapplyはしていない**
- IDトークンのクレームを属性として使う場合は、スキーマの`User`に定義を追加する（定義していないクレームがある場合の挙動は未確認）

## サンプル1: 基本構成（`aws`のみ）
Policy Store、スキーマ、ポリシー、テンプレート、Cognito連携、アプリ用IAMポリシー

```terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75"
    }
  }
}

provider "aws" {
  region = "ap-northeast-1"
}

# 既存のCognito User Pool（Policy Storeと同じAWSアカウントのもの）
variable "user_pool_id" { type = string }
variable "user_pool_arn" { type = string }
variable "app_client_id" { type = string }

# ドキュメントを個別に共有する相手（Cognitoのsub）と、そのドキュメントID
variable "shared_user_sub" { type = string }
variable "shared_document_id" { type = string }

# ---------- Policy Store ----------
resource "aws_verifiedpermissions_policy_store" "this" {
  description         = "DocApp"
  deletion_protection = "ENABLED" # デフォルトはDISABLED

  validation_settings {
    mode = "STRICT"
  }
}

# ---------- Schema ----------
resource "aws_verifiedpermissions_schema" "this" {
  policy_store_id = aws_verifiedpermissions_policy_store.this.policy_store_id

  definition {
    value = jsonencode({
      DocApp = {
        entityTypes = {
          UserGroup = {}
          # IDトークンのクレームを属性として使う場合は、ここに定義を追加する
          User = { memberOfTypes = ["UserGroup"] }
          Document = {
            shape = {
              type = "Record"
              attributes = {
                owner     = { type = "Entity", name = "User" }
                isPrivate = { type = "Boolean" }
              }
            }
          }
        }
        actions = {
          for action in ["view", "delete"] : action => {
            appliesTo = {
              principalTypes = ["User"]
              resourceTypes  = ["Document"]
              context = {
                type       = "Record"
                attributes = { mfa = { type = "Boolean" } }
              }
            }
          }
        }
      }
    })
  }
}

# ---------- Static policy ----------
resource "aws_verifiedpermissions_policy" "editors_view" {
  policy_store_id = aws_verifiedpermissions_policy_store.this.policy_store_id

  definition {
    static {
      description = "editorsグループは閲覧できる"
      # Cognitoのグループは "<userPoolId>|<グループ名>"
      statement = <<-CEDAR
        permit (
          principal in DocApp::UserGroup::"${var.user_pool_id}|editors",
          action == DocApp::Action::"view",
          resource
        );
      CEDAR
    }
  }

  depends_on = [aws_verifiedpermissions_schema.this] # STRICTではスキーマが先
}

resource "aws_verifiedpermissions_policy" "owner" {
  policy_store_id = aws_verifiedpermissions_policy_store.this.policy_store_id

  definition {
    static {
      description = "所有者は閲覧・削除できる"
      statement   = <<-CEDAR
        permit (
          principal,
          action in [DocApp::Action::"view", DocApp::Action::"delete"],
          resource
        )
        when { resource.owner == principal };
      CEDAR
    }
  }

  depends_on = [aws_verifiedpermissions_schema.this]
}

resource "aws_verifiedpermissions_policy" "private_requires_mfa" {
  policy_store_id = aws_verifiedpermissions_policy_store.this.policy_store_id

  definition {
    static {
      description = "MFAなしではprivateなドキュメントを操作できない"
      statement   = <<-CEDAR
        forbid (principal, action, resource)
        when { resource.isPrivate }
        unless { context.mfa };
      CEDAR
    }
  }

  depends_on = [aws_verifiedpermissions_schema.this]

  # 作り直しになる変更でも、forbidがない時間ができないようにする
  lifecycle {
    create_before_destroy = true
  }
}

# ---------- Policy template / Template-linked policy ----------
resource "aws_verifiedpermissions_policy_template" "share_view" {
  policy_store_id = aws_verifiedpermissions_policy_store.this.policy_store_id
  description     = "ドキュメントを個別に共有する"
  statement       = <<-CEDAR
    permit (
      principal == ?principal,
      action in [DocApp::Action::"view"],
      resource == ?resource
    );
  CEDAR

  depends_on = [aws_verifiedpermissions_schema.this]
}

resource "aws_verifiedpermissions_policy" "shared" {
  policy_store_id = aws_verifiedpermissions_policy_store.this.policy_store_id

  definition {
    template_linked {
      policy_template_id = aws_verifiedpermissions_policy_template.share_view.policy_template_id

      principal {
        entity_type = "DocApp::User"
        entity_id   = "${var.user_pool_id}|${var.shared_user_sub}"
      }
      resource {
        entity_type = "DocApp::Document"
        entity_id   = var.shared_document_id
      }
    }
  }
}

# ---------- Identity Source（Cognito） ----------
resource "aws_verifiedpermissions_identity_source" "this" {
  policy_store_id       = aws_verifiedpermissions_policy_store.this.policy_store_id
  principal_entity_type = "DocApp::User"

  configuration {
    cognito_user_pool_configuration {
      user_pool_arn = var.user_pool_arn
      client_ids    = [var.app_client_id]

      group_configuration {
        group_entity_type = "DocApp::UserGroup"
      }
    }
  }

  depends_on = [aws_verifiedpermissions_schema.this]
}

# ---------- アプリ（PEP）用のIAMポリシー ----------
data "aws_iam_policy_document" "app" {
  statement {
    actions   = ["verifiedpermissions:IsAuthorizedWithToken"]
    resources = [aws_verifiedpermissions_policy_store.this.arn]
  }
}

resource "aws_iam_policy" "app" {
  name   = "docapp-authorization"
  policy = data.aws_iam_policy_document.app.json
}

output "policy_store_id" {
  value = aws_verifiedpermissions_policy_store.this.policy_store_id
}
```

## サンプル2: カスタマーマネージドキー、Alias、名前付きポリシー（`awscc`を併用）
サンプル1とは別の構成（別ディレクトリで使う）

```terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75"
    }
    awscc = {
      source  = "hashicorp/awscc"
      version = "~> 1.112"
    }
  }
}

provider "aws" {
  region = "ap-northeast-1"
}

provider "awscc" {
  region = "ap-northeast-1"
}

data "aws_caller_identity" "current" {}

locals {
  account_id       = data.aws_caller_identity.current.account_id
  policy_store_arn = "arn:aws:verifiedpermissions::${local.account_id}:policy-store/*" # リージョン欄は空
}

# ---------- KMSキー（対称キー） ----------
data "aws_iam_policy_document" "key" {
  # Terraformの実行ロールやアプリのロールには、IAMポリシー側でKMSの権限を付ける
  statement {
    sid       = "EnableIAMPolicies"
    actions   = ["kms:*"]
    resources = ["*"]
    principals {
      type        = "AWS"
      identifiers = ["arn:aws:iam::${local.account_id}:root"]
    }
  }

  statement {
    sid       = "AVPDescribeKey"
    actions   = ["kms:DescribeKey"]
    resources = ["*"]
    principals {
      type        = "Service"
      identifiers = ["verifiedpermissions.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [local.account_id]
    }
    condition {
      test     = "ArnLike"
      variable = "aws:SourceArn"
      values   = [local.policy_store_arn]
    }
  }

  statement {
    sid = "AVPEncryptDecrypt"
    actions = [
      "kms:Decrypt",
      "kms:Encrypt",
      "kms:GenerateDataKeyWithoutPlaintext",
      "kms:ReEncryptFrom",
      "kms:ReEncryptTo",
    ]
    resources = ["*"]
    principals {
      type        = "Service"
      identifiers = ["verifiedpermissions.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [local.account_id]
    }
    condition {
      test     = "ArnLike"
      variable = "aws:SourceArn"
      values   = [local.policy_store_arn]
    }
    condition {
      test     = "StringLike"
      variable = "kms:EncryptionContext:aws:verifiedpermissions:policy-store-arn"
      values   = [local.policy_store_arn]
    }
  }
}

resource "aws_kms_key" "avp" {
  description = "Verified Permissions"
  policy      = data.aws_iam_policy_document.key.json
}

# ---------- Policy Store（awscc） ----------
resource "awscc_verifiedpermissions_policy_store" "this" {
  validation_settings = {
    mode = "STRICT"
  }
  deletion_protection = {
    mode = "ENABLED"
  }
  # 作成時にしか指定できない
  encryption_settings = {
    kms_encryption_settings = {
      key = aws_kms_key.avp.arn
    }
  }
}

resource "awscc_verifiedpermissions_policy_store_alias" "this" {
  alias_name      = "policy-store-alias/docapp" # 接頭辞は必須
  policy_store_id = awscc_verifiedpermissions_policy_store.this.policy_store_id
}

resource "aws_verifiedpermissions_schema" "this" {
  policy_store_id = awscc_verifiedpermissions_policy_store.this.policy_store_id

  definition {
    value = jsonencode({
      DocApp = {
        entityTypes = {
          User     = {}
          Document = {}
        }
        actions = {
          view = { appliesTo = { principalTypes = ["User"], resourceTypes = ["Document"] } }
        }
      }
    })
  }
}

# ---------- 名前付きのポリシー（awscc） ----------
resource "awscc_verifiedpermissions_policy" "admin_view" {
  policy_store_id = awscc_verifiedpermissions_policy_store.this.policy_store_id
  name            = "name/admin-view" # 接頭辞は必須

  definition = {
    static = {
      statement = <<-CEDAR
        permit (
          principal == DocApp::User::"admin",
          action == DocApp::Action::"view",
          resource
        );
      CEDAR
    }
  }

  depends_on = [aws_verifiedpermissions_schema.this]
}
```

---

# 設計

## 認可モデル設計のポイント（公式の推奨）
- ユーザ体験から逆算して設計する（唯一の正解はない）
- APIではなく、**データやリソースと、その操作**をモデル化する
- principalやresourceのIDは**UUID**にする。個人情報や機密情報を入れない（CloudTrailに残る）
- どのポリシーにも一致しないリソースへのアクセスは、404ではなく**403**を返す（存在の有無を漏らさない）
- `entities`や`context`の値は判定にそのまま使われるので、クライアントの自己申告ではなく信頼できるソースから組み立てる

## マルチテナント

| 観点 | 共有Policy Store | テナントごとのPolicy Store |
|---|---|---|
| テナント分離 | ポリシーとリクエストにテナントIDを含める必要がある | デフォルトで分離される |
| オフボーディング | 手間が大きい | Storeを削除するだけ |
| クォータ | 全テナントで共有 | テナントごと |
| 運用 | Store IDが1つで済む | テナントとStoreの対応管理が必要（Aliasで解消できる） |
| 向いているケース | テナント固有ポリシーがなく、Identity Sourceが1つ | テナント固有ポリシーが多い、Identity Sourceが複数 |

- テナントごとの構成では、`CreatePolicyStore`が**アカウント・リージョンあたり1 TPS**である点に注意（オンボーディングが集中する場合）

---

# セキュリティ・運用

## 暗号化
- デフォルトでAWSマネージドキーで暗号化される。通信はTLS 1.2が必須
- カスタマーマネージドキー（対称キーのみ）も使える

> [!CAUTION]
> カスタマーマネージドキーを使う場合は、**Policy Storeの作成時に指定する**。後から設定、変更、解除はできない。

## ログ（CloudTrail）

| API | イベント種別 |
|---|---|
| `CreatePolicy`、`PutSchema`などの管理系 | 管理イベント（デフォルトで記録） |
| `IsAuthorized`系の4つ | **データイベント（デフォルトでは記録されない）** |

- **認可判定の監査ログが必要なら、データイベントを明示的に有効化する**
- 判定結果（`decision`）は`responseElements`ではなく**`additionalEventData`**に入る

## ネットワーク
- VPCインターフェースエンドポイント（PrivateLink）に対応: `com.amazonaws.<region>.verifiedpermissions`
- ドキュメントには、VPCエンドポイントポリシーは非サポートとある（同じページにポリシー例も載っていて矛盾しているので、使う場合は要検証）

## 結果整合性
- ポリシーやスキーマの作成・変更は、**反映まで数秒かかることがある**

---

# クォータ（主なもの）

| 項目 | デフォルト値 | 引き上げ |
|---|---|---|
| Policy Store数（アカウント・リージョン） | 30,000 | 可 |
| Policy Template数（Storeあたり） | **40** | 可 |
| Identity Source数（Storeあたり） | 1 | 不可 |
| Alias数（Storeあたり） | 10 | 可 |
| Namespace数（Storeあたり） | 100 | 可 |
| ポリシーサイズ | 10,000バイト | 可 |
| スキーマサイズ | 100,000バイト | 可 |
| 1リソースあたりのポリシー合計サイズ | 1 MB | 可 |
| resourceとprincipalの組み合わせあたりのポリシーサイズ | 200,000バイト | 不可 |
| 認可リクエストサイズ | 1 MB | 不可 |
| 推移的な親の数（principal / action / resourceそれぞれ） | 100 | 不可 |
| `IsAuthorized` / `IsAuthorizedWithToken` | 200 TPS（Storeごと） | 可 |
| `BatchIsAuthorized` / `BatchIsAuthorizedWithToken` | 30 TPS（Storeごと） | 可 |
| `CreatePolicy`などの管理API | 多くは10 TPS | 多くは可 |

---

# 料金
- https://aws.amazon.com/verified-permissions/pricing/

| 種類 | 料金 |
|---|---|
| 単発の認可リクエスト（`IsAuthorized`系） | $0.000005 / リクエスト（**100万件で$5**） |
| バッチの認可リクエスト（月4,000万件まで） | $0.00015 / APIコール |
| 〃（次の6,000万件） | $0.000075 / APIコール |
| 〃（1億件超） | $0.00004 / APIコール |
| ポリシー管理リクエスト | $0.00004 / リクエスト |

- 2025年6月に、単発の認可リクエストが最大97%値下げされた
- 最低利用料金はない

> [!IMPORTANT]
> **バッチは安くなるとは限らない**（上の単価からの計算）。バッチは中の件数に関係なく1コール単位の課金で、最初の価格帯では**単発30件分**にあたる。30件未満をまとめると、単発で呼ぶより高くなる。  
> レイテンシやTPSの削減が目的か、コストが目的かを分けて考える。

---

# リージョン
- 東京（`ap-northeast-1`）、大阪（`ap-northeast-3`）を含む主要リージョンで利用できる
- https://docs.aws.amazon.com/general/latest/gr/verifiedpermissions.html

# 主なアップデート履歴

| 時期 | 内容 |
|---|---|
| 2023年6月 | ユーザガイド初版公開（GAの時期）、CloudFormation対応 |
| 2024年4月 | API GatewayからのPolicy Store作成、`BatchIsAuthorizedWithToken` |
| 2024年6月 | OIDC Identity Source対応 |
| 2025年6月 | 認可リクエストの値下げ |
| 2025年8月 | Cedar 4.5対応（`is`演算子など） |
| 2026年4月 | Policy Store Alias、ポリシー/テンプレート名、AliasのHardDelete |
| 2026年4月〜 | **Cedar 2のPolicy Storeで認可APIを順次無効化** |
| 2026年5月 | 複数Namespace対応 |

- AliasとPolicy名は、ユーザガイドの更新履歴では2025年2月・3月の日付になっているが、AWSの発表は2026年4月

## Cedar 2を使っている既存環境の場合
- `get-policy-store`の`cedarVersion`で確認する（`CEDAR_2` / `CEDAR_4`）
- 同じアカウント・リージョンのPolicy Storeは、すべて同じCedarバージョンになる
- Cedar 4からCedar 2には戻せない
- https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/cedar4-faq.html

## OSSのCedarとのバージョン差
- Cedarには**言語バージョン**と**SDKバージョン**（`cedar-policy`クレート）の2つがある
- AVPの「Cedar 4.12」（AWSの表記）は、どちらなのか明記されていないが、**SDKバージョンと考えられる**（言語バージョンでは4.5に相当）
  - 言語バージョンは4.7までしかない
  - AWSが2025年8月に発表した「Cedar 4.5」は、SDKのv4.5.0にリンクしている（言語4.5の公開は2026年4月）
- Cedarの最新は、言語4.7 / SDK 4.16.0（2026年12月）で、AVPより新しい
- Cedar公式ドキュメントの新しい機能が、AVPで使えるとは限らない
  - 例: `external`宣言は言語4.6（SDK 4.14.0）で追加されたので、AVPではまだ使えないと考えられる

---

# 参考URL
- ユーザガイド
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/terminology.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-stores.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-store-aliases.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-store-aliases-using.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-store-aliases-control-access.html
  - https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-verified-permissions-cedar-4-5/
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/identity-sources.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-stores-api-userpool.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/design-authz-strategy.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/terminology-differences-avp-cedar.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/monitoring-cloudtrail.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/security-data-protection-cmk.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/quotas.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/doc-history.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/cognito-map-token-to-schema.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policies-examples.html
- Terraform
  - https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/verifiedpermissions_policy_store
  - https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/verifiedpermissions_policy_store
- Cedar
  - https://docs.cedarpolicy.com/
  - https://docs.cedarpolicy.com/overview/terminology.html
  - https://docs.cedarpolicy.com/policies/syntax-policy.html
  - https://docs.cedarpolicy.com/policies/syntax-datatypes.html
  - https://docs.cedarpolicy.com/auth/authorization.html
  - https://docs.cedarpolicy.com/other/doc-history.html
  - https://github.com/cedar-policy/cedar
