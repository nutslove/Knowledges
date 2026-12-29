# Amazon Verified Permissions（AVP）
- 自作アプリケーション向けの**認可（Authorization）**のマネージドサービス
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

- AVPは判定（PDP）をするだけで、**結果を強制する（PEP）のはアプリ側の責任**
- AVPはユーザやリソースのデータを持たない。判定に必要な属性や階層は**リクエストのたびに渡す**（もしくはトークンから取り込む）

---

# 主要コンポーネント

## Policy Store
- ポリシー、ポリシーテンプレート、スキーマを入れるコンテナ
- 基本は**アプリごとに1つ**、マルチテナントではテナントごとに1つという構成も可能
- 作成方法（コンソール）
  1. Guided setup
  2. API GatewayとIdentity Sourceから生成
  3. サンプル（PhotoFlash、DigitalPetStore、TinyTodo）
  4. 空のPolicy Store（スキーマなし＝検証されない）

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
  - **IAMポリシーの`Resource`には指定できない**
  - 秘密情報ではない（CloudTrailに平文で出ることがある）
- 削除
  - デフォルトは**ソフトデリート**（`PendingDeletion`になり、名前が24時間予約される）
  - `--deletion-mode HardDelete`で即時削除できる。ただし結果整合性のため、同じ名前をすぐ別のStoreに向けると、しばらく旧Storeに解決される可能性がある

## Schema
- エンティティタイプ（principal、resource）とアクションの定義
- 任意だが、本番では強く推奨
- 1つのPolicy Storeで**複数Namespaceに対応**（2026年5月〜、上限100）
- APIで登録する場合は、JSON形式のスキーマを文字列化して`cedarJson`キーに入れる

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

### 検証モード（Validation mode）
- `STRICT`（推奨）と `OFF`
- `STRICT`では、スキーマに合わないポリシーやテンプレートの作成・更新が失敗する
- 開発中はOFF、テスト以降はSTRICTが公式の推奨

> [!IMPORTANT]
> **スキーマを変更しても、既存のポリシーは再検証されない**。次にそのポリシーを更新するときに、新しいスキーマで検証される。

## Policy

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

### Cedarの評価ルール
1. **forbidが1つでも成立すれば DENY**（permitより優先）
2. それ以外で、permitが1つでも成立すれば ALLOW
3. どれも成立しなければ DENY（デフォルト拒否）

> [!CAUTION]
> **評価中にエラーになったポリシーは、スキップされる**。`forbid`がエラーになると禁止が効かず、ALLOWになり得る。  
> 任意属性は`has`で存在確認する、`STRICT`検証を有効にする、レスポンスの`errors`を監視する、といった対策を取る。

### 主な構文
| 構文 | 意味 |
|---|---|
| `==` / `!=` | 一致 / 不一致（`!=`は`when`/`unless`内のみ） |
| `in` | 階層・グループの所属（推移的） |
| `is` | エンティティタイプの判定 |
| `has` | 属性の存在確認 |
| `like` | `*`ワイルドカードのマッチ |
| `.contains()` `.containsAll()` `.containsAny()` `.isEmpty()` | Set操作 |
| `@id("...")` など | アノテーション（評価には影響しない） |

### ポリシーの種類
- **Static policy**: principalやresourceを直接書いたポリシー
  - 更新できるのは **action** と **条件（`when`/`unless`）** だけ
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
    policyStoreId="policy-store-alias/docapp",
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

## OIDC
- `.well-known/openid-configuration`を公開しているissuerが必要
- entityIdのプレフィックスはCLI/APIで指定できる（コンソールのデフォルトはissuerから`https://`を除いた値）
- audienceの検証
  - ID Token: `aud`
  - Access Token: `aud`。なければ`cid`か`client_id`
- **AVPはトークンの種類を検証しない**（標準のクレームがないため）

> [!CAUTION]
> - **トークンの失効は確認されない**。失効済みトークンや削除済みユーザでも、有効期限内ならALLOWになり得る。有効期限を短くするなどで対応する
> - `cognito:groups`はグループ名しか持たない。グループを削除して同じ名前で作り直すと同一扱いになるので、ポリシー側の参照も消す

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
  - ウィザードで作ったものはそのまま本番に使わず、CloudFormationやCDKに落とし込む
  - プライベートVPCに限定されたAPIには対応できない

## Express.js
- パッケージ
  - `@cedar-policy/authorization-for-expressjs`（ミドルウェア）
  - `@verifiedpermissions/authorization-clients-js`（AVP用クライアント）
- OpenAPI定義からCedarのスキーマとサンプルポリシーを生成できる

## IaC
- CloudFormation: `AWS::VerifiedPermissions::PolicyStore` / `Policy` / `PolicyTemplate` / `IdentitySource` / `PolicyStoreAlias`
- CDK: [cdk-verified-permissions](https://github.com/cdklabs/cdk-verified-permissions)（L2 Construct）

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
- Cedar言語の最新は4.7（2026年12月、SDK 4.15.0〜4.16.0）で、AVPの4.12より新しい
- Cedar公式ドキュメントの新しい機能（`external`宣言など）が、AVPで使えるとは限らない

---

# 参考URL
- ユーザガイド
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/terminology.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-stores.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-store-aliases.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/identity-sources.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/policy-stores-api-userpool.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/integration-express.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/design-authz-strategy.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/terminology-differences-avp-cedar.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/monitoring-cloudtrail.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/security-data-protection-cmk.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/quotas.html
  - https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/doc-history.html
- Cedar
  - https://docs.cedarpolicy.com/
  - https://github.com/cedar-policy/cedar
