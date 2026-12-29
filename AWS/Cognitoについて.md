# Amazon Cognito

> [!NOTE]
> 2026-12-17時点のAWS公式ドキュメント／What's Newをもとにまとめたもの。料金・クォータは変わりやすいので、設計・見積もり時は必ず公式ページを確認する。

## 目次
- [全体像](#全体像)
- [料金プラン（Lite / Essentials / Plus）](#料金プランlite--essentials--plus)
- [後から変更できない設定](#後から変更できない設定)
- [User Pool：認証](#user-pool認証)
- [User Pool：トークン](#user-poolトークン)
- [OAuth 2.0 / OIDC](#oauth-20--oidc)
- [M2M・AIエージェント・MCP向け機能](#m2maiエージェントmcp向け機能)
- [MCP認証](#mcp認証)
- [ログイン画面とドメイン](#ログイン画面とドメイン)
- [外部IdP連携（フェデレーション）](#外部idp連携フェデレーション)
- [Lambdaトリガー](#lambdaトリガー)
- [Identity Pool](#identity-pool)
- [他サービスとの連携](#他サービスとの連携)
- [セキュリティ](#セキュリティ)
- [可用性・復旧（SLA / MRR / PITR）](#可用性復旧sla--mrr--pitr)
- [クォータ](#クォータ)
- [2026年の主なアップデート](#2026年の主なアップデート)

---

## 全体像
- Webアプリ・モバイルアプリ向けの認証・認可サービス
- **User Pool**と**Identity Pool**の2つがあり、それぞれ単独でも組み合わせても使える

| | User Pool | Identity Pool |
|---|---|---|
| 役割 | 「このユーザは誰か」（認証） | 「このユーザはどのAWSリソースを使えるか」（認可） |
| 中身 | ユーザディレクトリ兼OAuth 2.0 / OIDCの認可サーバ | 外部トークンをAWSの一時クレデンシャルに交換する仕組み |
| 発行するもの | IDトークン／アクセストークン／リフレッシュトークン（JWT等） | STSの一時クレデンシャル |
| 未認証(ゲスト)ユーザ | 不可 | 可 |

```mermaid
flowchart LR
  U[アプリ] -->|1. サインイン| UP[User Pool]
  IdP[Google / SAML / OIDC] --> UP
  UP -->|2. JWT| U
  U -->|3a. アクセストークン| API[API Gateway / ALB / 自前API]
  U -->|3b. IDトークン| IP[Identity Pool]
  IP -->|4. 一時クレデンシャル| U
  U -->|5. AWS API呼び出し| AWS[S3 / DynamoDB など]
```

- 自前のAPIを守るだけならUser Poolのみで良い。**アプリから直接AWS APIを呼ぶ場合にIdentity Poolが必要**

- https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html

---

## 料金プラン（Lite / Essentials / Plus）
- **User Pool単位**で選択する（App Client単位は不可）
- 新規User Poolのデフォルトは**Essentials**

| 機能 | Lite | Essentials | Plus |
|---|:-:|:-:|:-:|
| パスワード認証、ソーシャル／SAML／OIDC連携 | ○ | ○ | ○ |
| MFA（SMS、TOTP） | ○ | ○ | ○ |
| M2M（client credentials）、リソースサーバ | ○ | ○ | ○ |
| IDトークンのカスタマイズ | ○ | ○ | ○ |
| Classic Hosted UI | ○ | ○ | ○ |
| Managed Login（新ログイン画面） | × | ○ | ○ |
| パスキー、メール／SMS OTPでのパスワードレス（`USER_AUTH`） | × | ○ | ○ |
| メールMFA | × | ○ | ○ |
| アクセストークンのカスタマイズ | × | ○ | ○ |
| パスワード再利用の防止 | × | ○ | ○ |
| リフレッシュトークンローテーション | × | ○ | ○ |
| セッション管理、ステップアップ認証 | × | ○ | ○ |
| Token Exchange、DCR、CIMD、Resource Binding | × | ○ | ○ |
| カスタマー管理KMSキー | × | ○ | ○ |
| PITR | × | 最大1日 | 最大14日 |
| マルチリージョンレプリケーション | × | 追加料金 | 追加料金 |
| 脅威保護（アダプティブ認証、漏洩認証情報の検出、ユーザアクティビティログ） | × | × | ○ |
| SLA | 99.9% | 99.9% | **99.99%** |

### 料金
- **MAU（月間アクティブユーザ）課金**

| 対象 | 無料枠 | 単価 |
|---|---|---|
| Lite（直接サインイン／ソーシャル） | 10,000 MAU | $0.0055/MAU〜（ボリュームディスカウントあり） |
| Essentials（同上） | 10,000 MAU | $0.015/MAU |
| Plus（同上） | **なし** | $0.020/MAU |
| SAML／OIDCフェデレーションユーザ（全プラン） | 50 MAU | $0.015/MAU |
| M2M | **なし** | トークン発行成功ごとに課金（例：us-east-1で$0.00225/回） |
| MRRアドオン | - | Essentialsの場合 $0.0045/MAU |

- 別途かかるもの
  - SMS（SNS / AWS End User Messaging）、メール（SES）、AWS WAF
  - クォータを引き上げる場合のProvisioned limits（追加RPSごと）
- **M2Mはトークン発行のたびに課金されるので、アクセストークンは期限内キャッシュする**
- Identity Poolの認証・ID発行は無料
- 経過措置
  - 2024/11/22 10:00(PT)以前に作成されたLiteのUser Poolは、無料枠50,000 MAUが維持される

### プランの切り替え
- コンソールの`Settings` > `Feature plans`、またはAPIの`UserPoolTier`で変更
- ダウングレード時は、上位プラン専用の機能（アクセストークンのカスタマイズ、脅威保護、ログエクスポート、メールMFA等）を**先に無効化する必要がある**
- Plus → EssentialsにするとPITRの期間は即座に1日に縮む

- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-sign-in-feature-plans.html
- https://aws.amazon.com/cognito/pricing/

---

## 後から変更できない設定
> [!CAUTION]
> 以下は作り直し（＝ユーザ移行）になるので、User Pool作成前に決めること

| 項目 | 内容 |
|---|---|
| サインイン方法 | ユーザ名か、メール／電話番号等のエイリアスか |
| 必須属性 | 追加・削除・必須⇔任意の切り替えは不可 |
| カスタム属性 | 追加はできるが、**削除・名前変更・型変更・mutable設定の変更は不可** |
| 大文字小文字の区別 | 区別する(case-sensitive) → 区別しない への変更は不可。**API/CLIで作るとデフォルトは区別する**（コンソール作成は区別しない） |
| ユーザの`username` | ユーザ作成後は変更不可 |
| App Clientのシークレット有無 | App Client単位。作り直せば良いのでUser Pool再作成は不要 |

- ユーザを一意に識別するキーには、`email`ではなく **`sub`** を使う（`sub`はUUID形式とは限らないので、形式チェックは厳密にしない）
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-attributes.html
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-case-sensitivity.html

---

## User Pool：認証

### 認証フロー
| フロー | 内容 |
|---|---|
| `USER_AUTH` | **Choice-based**。パスワード、SRP、メールOTP、SMS OTP、パスキーから選択（Essentials以上） |
| `USER_SRP_AUTH` | SRPでパスワードそのものを送らずに認証。実装はAmplify等のライブラリを使う |
| `USER_PASSWORD_AUTH` | ユーザ名とパスワードを送る。移行トリガーを使う場合などに利用 |
| `ADMIN_USER_PASSWORD_AUTH` | サーバ側から`AdminInitiateAuth`で実行（IAM認証が必要） |
| `CUSTOM_AUTH` | Lambdaトリガー3つで独自のチャレンジを実装 |
| `REFRESH_TOKEN_AUTH` | トークン更新（ローテーション有効時は使えない） |

- App Clientの`ExplicitAuthFlows`（`ALLOW_USER_AUTH`など）で有効化する
- https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-authentication-flow-methods.html

### SRP（Secure Remote Password）とは
- **パスワードそのものを送らずに「パスワードを知っていること」を証明する**認証プロトコル
- サーバはパスワードの代わりに、**ソルト**と、パスワードから一方向の計算で作った**検証値（verifier）** を保存する

| | `USER_PASSWORD_AUTH` | `USER_SRP_AUTH` |
|---|---|---|
| サインイン時に送るもの | パスワード（TLSで暗号化） | 使い捨ての公開値と、計算結果の署名 |
| サーバがパスワードを受け取るか | 受け取る | 受け取らない |
| クライアントの実装 | 簡単 | 複雑（Amplify等のライブラリを使う） |

```mermaid
sequenceDiagram
  participant C as クライアント
  participant S as Cognito
  C->>S: InitiateAuth（ユーザ名、公開値 SRP_A）
  S->>C: PASSWORD_VERIFIERチャレンジ（ソルト、公開値 SRP_B）
  Note over C,S: 双方が同じ共有鍵を計算する（鍵は送らない）<br/>クライアントはパスワードから、サーバは検証値から
  C->>S: RespondToAuthChallenge（共有鍵で作った署名）
  S->>C: 署名が一致すればトークンを発行（MFAがあれば追加のチャレンジ）
```

- 公開値は毎回変わる乱数から作るので、通信内容を盗んで再送しても認証は通らない
- 注意点
  - **パスワードが一切送られないわけではない**。`SignUp`、`ChangePassword`、`ConfirmForgotPassword`ではTLSで暗号化して送る
  - TLSの代わりにはならない
  - サーバにパスワードが届かないため、**漏洩した認証情報の検出**と**Migrate userトリガー**は働かない
- 使い分け：基本は`USER_SRP_AUTH`。上の2つが必要な場合は`USER_PASSWORD_AUTH`を検討する
- プロトコルの仕様：https://datatracker.ietf.org/doc/html/rfc5054

### パスキー（WebAuthn）
- Essentials以上。**`USER_AUTH`フローかManaged Loginでのみ**利用可（Classic Hosted UIは不可）
- 1ユーザ最大20個
- RP IDを変更すると再登録が必要（デフォルトはカスタムドメインがあればそれ、なければプレフィックスドメイン）
- `FactorConfiguration`を`MULTI_FACTOR_WITH_USER_VERIFICATION`にすると、パスキー単体でMFA要件を満たせる
- パスワード認証の**2要素目としては使えない**

### MFA
- 方式：SMS、メール（Essentials以上、SES設定が必要）、TOTP
- 設定：`必須` / `任意` / `なし`
- 制約
  - **MFA必須のUser Poolでは、メール／SMS OTPによるパスワードレスは使えない**
  - 同じメールアドレス（電話番号）で、MFAコードとパスワードリセットコードの両方は受け取れない。MFAをメールにするなら復旧はSMS、またはその逆
  - 脅威保護をフル機能モードにするには、MFAは`任意`である必要がある
  - フェデレーションユーザのMFAはIdP側の責任（Cognitoでは設定不可）
- MFAコードを5回間違えると指数バックオフのロックアウト
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-mfa.html

### パスワードポリシー・アカウント復旧
- 最小文字数は6〜99、パスワードは最大256文字
- パスワード履歴（Essentials以上）：現在＋過去23個まで再利用を禁止できる
- ローカルユーザのパスワードに有効期限はない
- 復旧方法は`AccountRecoverySetting`で`verified_email` / `verified_phone_number` / `admin_only`を指定。未指定の場合は電話 → メールの順
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-policies.html

### 属性
- 標準属性（OIDC準拠）と、`custom:`プレフィックスのカスタム属性（最大50個、名前は20文字まで、値は2048文字まで）
- カスタム属性は必須にできない。値はすべて文字列として扱われる
- 読み取り・書き込み権限はApp Clientごとに設定する
  - **`WriteAttributes`を指定しないと全属性が書き込み可能**（`custom:tenant_id`のような認可に使う属性は要注意）

### デバイス記憶
- `記憶しない` / `常に記憶` / `ユーザが選択`
- MFAが有効な場合、記憶済みデバイスはMFAチャレンジを`DEVICE_SRP_AUTH`に置き換えられる
- https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-device-tracking.html

### セッション管理（2026/11〜、Essentials以上）
- User Pool単位のオプトイン。ユーザのセッションの追跡・一覧・失効・同時数制限ができる
- トークンセッションの上限はデフォルト20・最大100、SSOセッションは10固定。超えると最も使われていないものが失効
- https://docs.aws.amazon.com/cognito/latest/developerguide/managing-user-sessions.html

---

## User Pool：トークン

| トークン | 用途 | 有効期限（App Clientごとに設定） |
|---|---|---|
| IDトークン | ユーザが誰かをアプリが知る（`aud`=App Client ID） | 5分〜1日 |
| アクセストークン | **APIの認可に使う**（`scope`、`client_id`） | 5分〜1日 |
| リフレッシュトークン | トークンの再発行（暗号化されていて中身は読めない） | 60分〜10年（デフォルト30日） |

- ID／アクセストークンの両方に`cognito:groups`が入る
- `acr` / `amr`クレーム（認証の強度と方式）が入る（2026/11〜）

### JWTの検証
- 署名は`RS256`。JWKSは`https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json`
- 検証項目
  1. 署名（ヘッダの`kid`に対応する公開鍵。未知の`kid`が来たらJWKSを再取得）
  2. `exp`
  3. `iss`
  4. `token_use`（`id` or `access`）
  5. **IDトークンは`aud`、アクセストークンは`client_id`** がApp Client IDと一致するか（Resource Binding時はアクセストークンの`aud`がリソース識別子）
- `https://issuer-cognito-idp.{region}.amazonaws.com/{userPoolId}`という新しい形式のissuerもあり、AWSはこちらを推奨している
- JavaScript/TypeScriptなら`aws-jwt-verify`ライブラリが使える
- https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html

### 失効とローテーション
- 失効方法：`RevokeToken` API、`/oauth2/revoke`エンドポイント、`GlobalSignOut` / `AdminUserGlobalSignOut`
- **失効させてもJWTのオフライン検証（署名＋期限）は通ってしまう** → アクセストークンの有効期限は短めにする
- リフレッシュトークンローテーション（Essentials以上）
  - 更新のたびに新しいリフレッシュトークンを発行。**有効期限は延長されない**
  - 猶予期間は最大60秒
  - `REFRESH_TOKEN_AUTH`は使えないので、`GetTokensFromRefreshToken`を使う
- https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html

---

## OAuth 2.0 / OIDC

### 主なエンドポイント（User Poolドメイン配下）
| パス | 用途 |
|---|---|
| `/oauth2/authorize` | 認可エンドポイント |
| `/oauth2/token` | トークンエンドポイント |
| `/oauth2/userInfo` | ユーザ情報 |
| `/oauth2/revoke` | リフレッシュトークン失効 |
| `/oauth2/register` | Dynamic Client Registration |
| `/oauth2/idpresponse`、`/saml2/idpresponse` | 外部IdPからのコールバック |
| `/logout` | ログアウト |

### グラントタイプ
- **Authorization Code（＋PKCE）**：推奨。PKCEは`S256`のみ対応。認可コードの有効期限は5分
- Implicit：非推奨
- Client Credentials：M2M用
- Token Exchange（`urn:ietf:params:oauth:grant-type:token-exchange`）

### App Client
| 種類 | シークレット | 用途 |
|---|---|---|
| Public | なし | SPA、モバイルアプリ（PKCEを使う） |
| Confidential | あり | サーバサイドアプリ、M2M |

- シークレットは最大2つ持てるので、無停止でローテーションできる（2026/1〜）
- Secrets Managerでのマネージドシークレット（自動ローテーション、デフォルト7日）も利用可（2026/11〜）

### リソースサーバとカスタムスコープ
- スコープは`{リソースサーバ識別子}/{スコープ名}`の形式（例：`orders-api/orders.read`）
- `aws.cognito`で始まる識別子は予約されている
- **Resource Binding（RFC 8707）**：認可リクエストの`resource`パラメータで、アクセストークンの`aud`を指定できる
  - Essentials以上、**Managed Loginのみ**。client credentialsやSDK認証では使えない
- https://docs.aws.amazon.com/cognito/latest/developerguide/federation-endpoints.html
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html

---

## M2M・AIエージェント・MCP向け機能
2026年に特に強化された領域

### M2M
| 方式 | ドメイン | App Clientの設定 |
|---|---|---|
| `/oauth2/token`に`client_credentials` | 必要 | `AllowedOAuthFlows`に`client_credentials` |
| `GetClientToken` API（2026/8〜） | **不要** | `ExplicitAuthFlows`に`ALLOW_CLIENT_TOKEN_AUTH`のみ |

- どちらもクライアントシークレットが必要で、返るのはアクセストークンのみ
- `GetClientToken`はIAM権限ではなくクライアントシークレットで認可される
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html#get-client-token

### Token Exchange（RFC 8693、2026/11〜）
- 受け取ったユーザのトークンを、下流サービス向けの**権限を絞ったトークン**に交換する（`GetDerivedToken` APIまたはトークンエンドポイント）
- なりすまし(impersonation)と委任(delegation、`act`クレームが付く)の2種類
- スコープは絞ることしかできない。リフレッシュトークンは発行されない
- Essentials以上。機能がアカウントで有効化されていないと`OperationNotEnabledException`になる
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-token-exchange.html

### Dynamic Client Registration（DCR、RFC 7591、2026/10〜11）
- MCPクライアントやAIエージェントが実行時に自分でApp Clientを登録できる（MCP仕様ではDCRは非推奨になった。[MCP認証](#mcp認証)を参照）
- 登録方式
  - **認証あり**：`aws.cognito/dcr/register`スコープのアクセストークンが必要
  - **オープン登録**：誰でも登録できる（利用は慎重に）
- Essentials以上、Managed Loginが必要
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-dynamic-client-registration.html

### Client ID Metadata Documents（CIMD、2026/11〜）
- App Clientを個別に作らず、**HTTPSのURLをclient_idにする**方式。クライアントはそのURLにメタデータJSONを公開する
- User PoolごとにURLパターンのポリシー（最大10個）を作り、既存のApp Clientに紐づける
- Public clientのみ対応
- Essentials以上
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-client-id-metadata.html

---

## MCP認証
> [!NOTE]
> 2026-12-18時点。MCPの仕様は`2026-07-28`版をもとにしている。

### 役割分担
| MCPの役割 | OAuthの役割 | 担当 |
|---|---|---|
| MCPクライアント（Claude Code、IDEなど） | クライアント | クライアントアプリ |
| MCPサーバ | **リソースサーバ** | 自前のサーバ、AgentCore Runtime / Gatewayなど |
| - | **認可サーバ** | **Cognito User Pool** |

- MCPの認可はオプション
  - HTTPトランスポート：認可仕様に準拠すべき（SHOULD）
  - STDIOトランスポート：この仕様は使わず、環境から認証情報を取得する（SHOULD NOT）
- **Cognitoは認可サーバの役割のみ**。Protected Resource Metadata（PRM、RFC 9728）はMCPサーバ側で返す必要がある

### 認可の流れ
```mermaid
sequenceDiagram
  participant C as MCPクライアント
  participant M as MCPサーバ
  participant A as Cognito
  C->>M: トークンなしでリクエスト
  M->>C: 401 + WWW-Authenticate（resource_metadata、scope）
  C->>M: PRMを取得
  M->>C: authorization_servers = CognitoのIssuer
  C->>A: ディスカバリ（openid-configuration）
  Note over C,A: client_idを用意（事前登録 / CIMD / DCR）
  C->>A: /oauth2/authorize（PKCE、scope、resource）
  A->>C: ユーザがログイン後、認可コード
  C->>A: /oauth2/token（code_verifier、resource）
  A->>C: アクセストークン（aud = MCPサーバのURL）
  C->>M: Authorization: Bearer トークン
  M->>M: 署名・iss・exp・aud・scopeを検証
```

### MCP仕様の主な要件
| 項目 | 要件 |
|---|---|
| PRM | MCPサーバは実装必須。`authorization_servers`を1つ以上含める |
| 認可サーバのディスカバリ | RFC 8414かOIDC Discoveryのどちらかを提供。クライアントは両方に対応必須 |
| PKCE | 必須。**メタデータに`code_challenge_methods_supported`がなければ、クライアントは処理を中止しなければならない** |
| クライアント登録 | 優先順位：事前登録 → CIMD → DCR → ユーザに手入力させる |
| DCR | **`2026-07-28`版で非推奨**（後方互換のために残っている。新規実装はCIMD） |
| `resource`パラメータ（RFC 8707） | クライアントは**認可リクエストとトークンリクエストの両方**に付ける |
| `iss`パラメータ（RFC 9207） | 認可サーバは認可レスポンスに付けるべき（SHOULD）。クライアントは付いていれば検証必須 |
| トークン検証 | MCPサーバは**自分宛て（audience）のトークンだけを受け付ける** |
| トークンパススルー | **受け取ったトークンを下流APIにそのまま渡すのは禁止** |
| 権限不足 | `403` + `error="insufficient_scope"`で追加の認可を促す（step-up） |
| リフレッシュトークン | Public clientにはローテーション必須 |

- クライアントがCognitoのIssuer（パスあり）からメタデータを探す順番
  1. `/.well-known/oauth-authorization-server/{userPoolId}`
  2. `/.well-known/openid-configuration/{userPoolId}`
  3. `/{userPoolId}/.well-known/openid-configuration` ← **Cognitoが提供しているのはこれ**
  - 仕様に準拠したクライアントなら3で見つかる。RFC 8414しか見ないクライアントは失敗する可能性がある
- https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/authorization-server-discovery
- https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration
- https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations

### Cognitoの対応状況
| 項目 | 状況 |
|---|---|
| OIDC Discovery | ○ |
| RFC 8414（`oauth-authorization-server`） | 公式ドキュメントに記載なし（OIDCがあれば仕様は満たせる） |
| `code_challenge_methods_supported` | 公式ドキュメントに記載なし（下の注意を参照） |
| PKCE | ○（`S256`のみ） |
| 事前登録のApp Client | ○ |
| CIMD | ○（Public clientのみ） |
| DCR | ○ |
| ループバックのリダイレクトURI | ○（実行時のポート番号は任意） |
| `resource`（認可エンドポイント） | △（**Managed Loginのみ**。ユーザ認可のみで、M2Mは不可） |
| `resource`（トークンエンドポイント） | 公式ドキュメントに記載なし（`aud`は認可時の指定が引き継がれる） |
| `iss`（RFC 9207） | 公式ドキュメントに記載なし（認可サーバが対応を宣言せず`iss`も返さない場合、クライアントは処理を続行する仕様） |
| PRM | ×（MCPサーバ側で用意する） |

> [!IMPORTANT]
> **`code_challenge_methods_supported`は必ず実機で確認する。**
> 第三者の報告では、2026年3月時点ではこのフィールドがなくMCPクライアントの認証が失敗していたが、2026年12月7日の実機確認では`["S256"]`が返っている。AWS公式の記載は見つからなかった。
> 2026年前半の記事にある「API Gatewayでメタデータを差し替えるファサード」は、不要になっている可能性がある。

```bash
curl -s https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/openid-configuration \
  | jq '{issuer, code_challenge_methods_supported, registration_endpoint,
         client_id_metadata_document_supported, token_endpoint_auth_methods_supported}'
```

- `registration_endpoint`はDCR有効＋ドメインありの場合、`client_id_metadata_document_supported`はCIMDポリシーがある場合にのみ出る
- 第三者の報告では、CIMD有効時も`token_endpoint_auth_methods_supported`に`none`が含まれない（未検証。クライアントによっては影響する可能性がある）
- 参考（第三者）
  - https://github.com/anthropics/claude-code/issues/35846
  - https://github.com/hamazlabo/mcp-mail-manager/issues/14

### 設定手順
1. User Poolを**Essentials以上**にする
2. ドメインを追加し、**Managed Login**にする（DCRを使う場合は全ドメインで必須）
3. MCPサーバ用の**リソースサーバ**を作る
   - **識別子はMCPサーバのURL**（`resource`の値と完全一致させる。末尾の`/`は付けないのが推奨）
   - カスタムスコープを定義する（例：`https://mcp.example.com/mcp/tools.read`）
4. クライアントの登録方式を選ぶ

| 方式 | 向いている場面 | 設定 |
|---|---|---|
| 事前登録 | 使うクライアントが決まっている | Public clientを作り、コールバックURLとスコープを設定 |
| CIMD | 不特定だが、信頼するクライアントのURLを絞れる（推奨） | URLパターンのポリシーを作り、App Clientに紐づける |
| DCR | CIMD未対応のクライアントがある | DCRを有効化し、許可スコープにMCPのスコープを追加 |

5. リフレッシュトークンローテーションを有効にする（DCRで登録されたクライアントのデフォルトは公式に記載なし）
6. MCPサーバにPRM、401応答、トークン検証を実装する

### MCPサーバ側の実装

PRM（`https://mcp.example.com/.well-known/oauth-protected-resource/mcp`）
```json
{
  "resource": "https://mcp.example.com/mcp",
  "authorization_servers": [
    "https://cognito-idp.ap-northeast-1.amazonaws.com/ap-northeast-1_XXXXXXXXX"
  ],
  "scopes_supported": ["https://mcp.example.com/mcp/tools.read"]
}
```

トークンがない／無効な場合の応答
```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource/mcp",
                  scope="https://mcp.example.com/mcp/tools.read"
```

トークン検証（Python / PyJWT）
```python
import jwt
from jwt import PyJWKClient

ISSUER = "https://cognito-idp.ap-northeast-1.amazonaws.com/ap-northeast-1_XXXXXXXXX"
MCP_URL = "https://mcp.example.com/mcp"
jwks = PyJWKClient(f"{ISSUER}/.well-known/jwks.json")

def verify(token: str) -> dict:
    key = jwks.get_signing_key_from_jwt(token)
    claims = jwt.decode(
        token, key.key, algorithms=["RS256"],
        issuer=ISSUER, audience=MCP_URL,
        options={"require": ["exp", "iss", "aud"]},
    )
    if claims.get("token_use") != "access":
        raise jwt.InvalidTokenError("not an access token")
    return claims  # 操作ごとに claims["scope"] を確認する
```

- **`resource`を付けずに取得したトークンには`aud`がない** → 上の検証では拒否される（仕様どおり）
- CIMD／DCRではクライアントが増えるので、`client_id`の固定リストではなく`aud`と`scope`で判定する

### AgentCoreを使う場合
- PRMと`WWW-Authenticate`はAgentCore側が返すので、自前実装は不要
- `CUSTOM_JWT`オーソライザーの主な設定

| 設定 | 検証対象 |
|---|---|
| `discoveryUrl` | Cognitoの`openid-configuration`のURL（`iss`と一致すること） |
| `allowedClients` | `client_id`クレーム |
| `allowedAudience` | `aud`クレーム |
| `allowedScopes` | `scope`クレーム |

- 複数指定した場合はすべて検証される
- **CIMD／DCRでは`client_id`を事前に列挙しにくいので、`allowedAudience`を使うことになる**（＝`resource`で`aud`を付ける必要がある）
- Runtime
  - 認証はIAM（SigV4）かJWTのどちらか一方
  - PRMのURLは`.../runtimes/{ARN}/invocations/.well-known/oauth-protected-resource?qualifier=...`
  - `resource`の値がクエリ付きURLになる場合、Cognitoのリソースサーバ識別子と一致させられるかは要検証
- Gateway
  - 401の`WWW-Authenticate`に`resource_metadata`と`scope`（＝Allowed scopesの設定値）が入る。権限不足は403
- AgentCoreのドキュメントには、CognitoでのMCP OAuth（PKCE＋`resource`＋CIMD/DCR）を通しで説明した例は見つからなかった。Cognitoで`USER_PASSWORD_AUTH`を使ってトークンを取る例はあるが、MCPの認可フローではない（`aud`も付かない）
- https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html
- https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-inbound-auth.html

### M2M（ユーザがいないエージェント）の場合
- MCP本体の認可仕様は、client credentialsのフローを定めていない（拡張仕様：https://github.com/modelcontextprotocol/ext-auth ）
- Cognitoのclient credentialsでは`resource`が使えないため、`aud`が付かない
  - 代わりに`client_id`と、MCPサーバ専用のスコープで検証する（仕様のaudience検証を厳密には満たさない）

### MCPサーバから下流APIを呼ぶ場合
- 受け取ったトークンをそのまま渡さない
- **Token Exchange**で下流向けのトークンに交換する（委任なら`act`クレームで代理元がわかる）
  - スコープは絞ることしかできないので、下流で必要なスコープは元のトークンにも必要
- ユーザの情報が不要なら、MCPサーバ自身のM2Mトークンを使う

### セキュリティ上の注意（DCR）
- **オープン登録は、ドメインに到達できる人なら誰でもApp Clientを作れる**
  - AWS WAFで`/oauth2/register`にレートベースルールを設定する
  - 許可スコープは最小限にする（`aws.cognito.signin.user.admin`は入れない）
  - client credentialsグラントをオープン登録で許可しない
- **Managed Loginのセッションがあるユーザは、登録されたクライアントに確認なしでサインインできる場合がある** → 登録されたクライアントの`CallbackURLs`を確認する
- 登録されたクライアントは自動では削除されず、App Clientのクォータ（DCR有効時は10,000）を消費する
  - `ListUserPoolClients`（`ClientType=DCR`）で定期的に確認・削除する
  - 登録はCloudTrailの`Register_POST`で監視できる
- カスタム認証トリガーでSMS／メールを送っている場合は、登録されたクライアント経由の乱用に注意する
- CIMDの場合は、URLパターンを狭くする
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-dynamic-client-registration.html#cognito-user-pools-dynamic-client-registration-mcp

---

## ログイン画面とドメイン

### Managed Login と Classic Hosted UI
| | Managed Login | Classic Hosted UI |
|---|---|---|
| プラン | Essentials以上 | 全プラン（Liteはこちらのみ） |
| デザイン | ブランディングエディタ | 限定的なCSS |
| パスキー | ○ | × |
| 多言語（日本語は`lang=ja`） | ○ | × |

- 1つのドメインではどちらか一方。**切り替えると既存のセッションはすべて終了する**
- Managed Loginでできないこと
  - カスタム認証チャレンジ（`CUSTOM_AUTH`）
  - プロフィール変更やMFA設定の変更といったセルフサービス画面
- CLI/SDKで作ったApp Clientは、`CreateManagedLoginBranding`を実行しないとManaged Loginが使えない
- ログイン後のブラウザCookieは1時間固定
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html

### ドメイン
- **プレフィックスドメイン**：`https://{prefix}.auth.{region}.amazoncognito.com`
  - `aws`、`amazon`、`cognito`の文字列は使えない
- **カスタムドメイン**
  - ACM証明書は**us-east-1**に必要（User Poolのリージョンに関係なく）
  - 親ドメインにAレコードが必要
  - 追加後に表示されるCloudFrontのエイリアス先をDNSに登録する
  - 新規作成の反映は最大1時間
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-add-custom-domain.html

---

## 外部IdP連携（フェデレーション）
- ソーシャル（Google、Apple、Facebook、Amazon）、OIDC、SAML 2.0に対応
- フェデレーションユーザはUser Pool内にプロファイルが作られ、属性マッピングで同期される
  - ユーザ名は`{IdP名}_{識別子}`
  - IdPごとに`{userPoolId}_{IdP名}`というグループが自動作成される
- サインインはauthorizeエンドポイント経由のみ（`InitiateAuth`は使えない）
  - `identity_provider`パラメータを付けると、ログイン画面を飛ばして直接IdPにリダイレクトする
- **アカウントリンク**（`AdminLinkProviderForUser`）
  - 1ユーザに最大5つの外部IDを紐づけられる（リンクされたプロファイルは1 MAU扱い）
  - **信頼できるIdPと属性でのみ使うこと**（アカウント乗っ取りにつながる）
  - コンソールからは実行できない
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-identity-federation.html
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-identity-federation-consolidate-users.html

---

## Lambdaトリガー
| 分類 | トリガー | 主な用途 |
|---|---|---|
| サインアップ | Pre sign-up | 自動確認、ドメイン制限 |
| | Post confirmation | 自前DBへのユーザ登録 |
| | Migrate user | 既存システムからの段階的なユーザ移行 |
| 認証 | Pre authentication | 追加の拒否条件 |
| | Post authentication | ログ記録 |
| | Pre token generation | クレーム・スコープの追加／削除 |
| カスタム認証 | Define / Create / Verify auth challenge | 独自の認証方式 |
| フェデレーション | Inbound federation（2026/1〜） | 外部IdPの属性を保存前に加工・絞り込み |
| メッセージ | Custom message | メール／SMS本文のカスタマイズ |
| | Custom email / SMS sender | 外部の配信サービスを使う（非同期） |

- **同期トリガーは5秒以内に応答が必要**（変更不可）
- 設定変更の反映に最大70秒
- 関数を削除する前にトリガー設定を外すこと（残っているとエラーになる）

### Pre token generationのイベントバージョン
| バージョン | できること | プラン |
|---|---|---|
| `V1_0` | IDトークンのカスタマイズ、グループ上書き | 全プラン |
| `V2_0` | ＋ユーザのアクセストークン | Essentials以上 |
| `V3_0` | ＋M2Mのアクセストークン | Essentials以上 |

- `sub`、`iss`、`exp`、`client_id`、`cognito:username`などは変更できない

### Migrate userの注意
- **SRP認証やパスワードレスでは呼ばれない** → 移行期間中は`USER_PASSWORD_AUTH`等を使う
- `finalUserStatus`を`CONFIRMED`にしないと`RESET_REQUIRED`になる
- 移行時はパスワードポリシーが適用されない
- 一括移行はCSVインポート（2026/7からパスワードハッシュのインポートにも対応）

- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-working-with-lambda-triggers.html

---

## Identity Pool
- User Pool、ソーシャル、SAML、OIDC、独自の認証基盤（Developer authenticated identities）のトークンを、AWSの一時クレデンシャルに交換する

### 認証フロー
| フロー | 流れ | 特徴 |
|---|---|---|
| Enhanced（推奨） | `GetId` → `GetCredentialsForIdentity` | ロールはIdentity Pool側で決まる。有効期限1時間 |
| Basic（Classic） | `GetId` → `GetOpenIdToken` → `AssumeRoleWithWebIdentity` | アプリがロールを選ぶ。ロールマッピングと併用不可 |

### ロールの決め方
- **認証済みロール**と**未認証（ゲスト）ロール**を設定する
- **ロールベース**
  - ルール：クレームの値に応じてロールを割り当てる（最大25ルール、先に一致したものが優先）
  - トークンベース：User Poolのグループに紐づくロール（`Precedence`が小さいものが優先）
- **属性ベース（ABAC）**
  - クレームをプリンシパルタグにマッピングし、IAMポリシーで`${aws:PrincipalTag/...}`を参照
  - 信頼ポリシーに`sts:TagSession`が必要
- 信頼ポリシーは`cognito-identity.amazonaws.com`をプリンシパルにし、`aud`（Identity Pool ID）と`amr`の条件を付ける

> [!WARNING]
> ユーザ自身が書き換えられる属性を、ロールマッピングやABACに使わないこと（権限昇格になる）。App Clientの書き込み権限から外すか、イミュータブルにする

### Developer authenticated identities
- 自前の認証基盤を使う方式。**バックエンドから**`GetOpenIdTokenForDeveloperIdentity`を呼ぶ
- トークンの有効期限はデフォルト15分、最大24時間

- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html
- https://docs.aws.amazon.com/cognito/latest/developerguide/role-based-access-control.html
- https://docs.aws.amazon.com/cognito/latest/developerguide/attributes-for-access-control.html

---

## 他サービスとの連携

### API Gateway
- **REST API**：`COGNITO_USER_POOLS`タイプのオーソライザーを使う
  - ユーザ情報が必要ならIDトークン、カスタムスコープで認可するならアクセストークン
- **HTTP API**：JWTオーソライザーを使う
- https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html

### ALB
- `authenticate-cognito`アクションで、アプリを改修せずに認証を追加できる
- 条件
  - **HTTPSリスナーのみ**
  - App Clientはシークレットあり＋Authorization Code Grant
  - コールバックURLは`https://{DNS名}/oauth2/idpresponse`
- セッションタイムアウトはデフォルト7日
- バックエンドでは`x-amzn-oidc-data`ヘッダの署名(ES256)を検証する（`x-amzn-oidc-accesstoken`と`x-amzn-oidc-identity`は署名なし）
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-authenticate-users.html

### きめ細かい認可
- 「このユーザはこのドキュメントを編集できるか」のようなリソース単位の認可は、[Amazon Verified Permissions](AVP%28Amazon%20Verified%20Permissions%29について.md)と組み合わせる

---

## セキュリティ

### 脅威保護（Plus、旧Advanced security features）
- **漏洩した認証情報の検出**：**SRPとカスタム認証では検出できない**
- **アダプティブ認証**：リスクに応じて許可／MFA要求／ブロック／通知
- IPの許可・拒否リスト
- ログはS3、CloudWatch Logs、Data Firehoseにエクスポートできる
- まず監査(Audit)モードで2週間以上運用してから、フル機能モードにする
- フェデレーションとM2Mは評価対象外。レート制限の機能はない
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-settings-threat-protection.html

### AWS WAF
- 全プランで利用可。User Poolごとに1つのWeb ACL
- Managed Loginと、AWSクレデンシャルを使わないAPIが対象
- ATPマネージドルール（`AWSManagedRulesATPRuleSet`）は使えない
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-waf.html

### メール／SMS
- デフォルトのメール送信は**1日50通（アカウント単位）** → 本番はSESを設定する
- 新規User PoolのSMSは、AWS End User Messaging SMSの直接送信が推奨
- SMSはサンドボックス解除と送信上限の引き上げが必要。認証手段としてもセキュリティ上は非推奨

### 暗号化
- デフォルトはAWS所有キー。カスタマー管理キー（対称キー）も選べる（Essentials以上、2026年〜）

### 設定チェックリスト
- [ ] 削除保護を有効化（**API/CLI/IaCで作るとデフォルト無効**）
- [ ] `PreventUserExistenceErrors`を有効化（ユーザの存在を推測させない）
- [ ] セルフサインアップが不要なら無効化（`AllowAdminCreateUserOnly`）
- [ ] SPA／モバイルはPublic client＋PKCE。Implicit Grantは無効化
- [ ] MFAまたはパスキーを利用
- [ ] App Clientの属性の書き込み権限を最小化
- [ ] アクセストークンの有効期限を短くする
- [ ] 必要に応じてWAFを関連付ける

- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-security-best-practices.html

---

## 可用性・復旧（SLA / MRR / PITR）

### SLA
- Plusは**99.99%**（2026/11/1〜）、Essentials／Liteは99.9%
- https://aws.amazon.com/cognito/sla/

### マルチリージョンレプリケーション（MRR、2026/6〜）
- ユーザや設定を別リージョンのセカンダリUser Poolに準リアルタイムで複製する
- 要件
  - Essentials以上（追加料金。フェイルオーバーしなくても課金される）
  - **マルチリージョンのカスタマー管理KMSキー**
- フェイルオーバー
  - Managed Login／フェデレーション／M2Mは、Route 53ヘルスチェックで自動切り替え
  - SDK/APIを直接使うアプリは、**アプリ側でリージョンを切り替える**
- セカンダリの制限
  - **ユーザの新規作成、パスワードリセット、プロフィール変更は不可**
  - **TOTP MFAは使えない**
  - フェデレーションユーザは、プライマリでサインインしたことがある人のみ
  - ログイン失敗回数は同期されない
- セカンダリは作成直後は`INACTIVE`。`ACTIVE`にしてから使う
- Lambdaトリガー、メール／SMS設定、WAFなどはリージョンごとに設定する
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-multi-region.html

### ポイントインタイムリカバリ（PITR、2026/11〜）
- ユーザデータを過去の時点に戻す。Essentials／Plusで**自動的に有効・追加料金なし**
- 期間はEssentialsが最大1日、Plusが最大14日
- 同じUser Poolに上書きで復元する（別のプールには復元できない）
- 復元中は**書き込みが停止**する（サインインとトークン更新は可能）

| 復元される | 復元されない |
|---|---|
| ユーザと属性、グループと所属、MFA設定、パスキー、削除されたユーザのパスワード | User Poolの設定、App Client、IdP、ドメイン、Lambdaトリガー、セッション |

- 指定時点より後のパスワード変更は元に戻らない
- **設定は復元されないので、IaCで管理する**
- https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-point-in-time-recovery.html

---

## クォータ

### APIのレート（リージョン・アカウント単位、デフォルトRPS）
| カテゴリ | RPS | 引き上げ |
|---|---:|:-:|
| UserAuthentication | 120 | 可 |
| UserCreation | 50 | 可 |
| UserFederation | 25 | 可 |
| UserAccountRecovery | 30 | 不可 |
| UserRead | 120 | 可 |
| UserUpdate | 25 | 不可 |
| UserToken | 120 | 可 |
| UserList | 30 | 不可 |
| ClientAuthentication | 150 | 不可 |

- カテゴリ内の全APIの合計で判定される
- ユーザ単位でも、読み取り・書き込みそれぞれ10回/秒の制限がある
- 引き上げ可のカテゴリは、Provisioned limits（2026/7〜）でセルフサービスで増減できる

### リソース
| 項目 | 上限（括弧内は引き上げ後の最大） |
|---|---|
| User Pool数／リージョン | 1,000（10,000） |
| App Client数／User Pool | 1,000（10,000） |
| ユーザ数／User Pool | 10億 |
| IdP数／User Pool | 300（1,000） |
| リソースサーバ数／User Pool | 100（300） |
| グループ数／User Pool | 10,000 |
| 1ユーザが所属できるグループ | 100 |
| スコープ数 | リソースサーバあたり100、App Clientあたり50 |
| コールバックURL／App Client | 100 |
| カスタムドメイン／リージョン | 4 |

- https://docs.aws.amazon.com/cognito/latest/developerguide/quotas.html

---

## 2026年の主なアップデート
| 時期 | 内容 |
|---|---|
| 1月 | Inbound federation Lambdaトリガー |
| 2月 | クライアントシークレットのローテーション |
| 3月 | 台北・ニュージーランドリージョン対応 |
| 6月 | マルチリージョンレプリケーション、カスタマー管理KMSキー |
| 7月 | Provisioned limits、パスワードハッシュのインポート |
| 7/30 | **Cognito Syncが新規受付終了**（代替はAppSync、DynamoDB） |
| 8月 | `GetClientToken`（ドメインなしM2M） |
| 10月 | リソースサーバ数のデフォルトが25 → 100 |
| 11月 | Token Exchange、DCR、CIMD、PITR、セッション管理、`acr`/`amr`クレーム、PlusのSLA 99.99%、MRR対応リージョン拡大（大阪を含む） |
| 12月 | Identity SDK for JavaScript v10（パスキー、Choice-based認証、MRRフェイルオーバー対応）。App ClientのPinpoint分析連携は廃止 |

- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-document-history.html
- https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-whats-new.html
