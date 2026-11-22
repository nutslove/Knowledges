## CORS（Cross-Origin Resource Sharing）

### まず全体像（図で理解する）

#### 1. 一言でいうと
- **ブラウザが「別オリジンのレスポンスは、サーバーが許可していない限りJavaScriptに渡さない」というルール(SOP)を持っていて、サーバーが「このオリジンならOK」と伝える仕組みがCORS**
- 例え: ブラウザ = 「受付の警備員」、サーバー = 「荷物の送り主」、JavaScript = 「受取人」
  - 警備員(ブラウザ)は、見知らぬ他所の送り主(別オリジン)の荷物(レスポンス)は、送り主の「この人に渡してOK」というメモ(`Access-Control-Allow-Origin`)がない限り、受取人(JavaScript)に渡さない
  - ルールを決めているのは警備員(ブラウザ)で、メモを書くのは送り主(サーバー)

#### 2. 「同じオリジン」か「別オリジン」か
~~~
基準: https://app.example.com:443/index.html   （:443 は https の既定ポートなので省略可）
       └─┬─┘ └──────┬──────┘ └┬┘
       スキーム      ホスト    ポート      ← この3つが全部同じなら「同一オリジン」

https://app.example.com/other.html      → 同一オリジン  ✅（パスが違うだけ）
http://app.example.com/                 → 別オリジン    ❌（スキームが違う）
https://api.example.com/                → 別オリジン    ❌（ホストが違う）
https://app.example.com:8443/           → 別オリジン    ❌（ポートが違う）
~~~

#### 3. CORSがない/ある場合の流れ（simple request の例）
~~~
【サーバーが許可していない場合】
 ブラウザ(https://foo.example のJS)              サーバー(https://bar.other)
   │  GET /data  Origin: https://foo.example  ───────▶│
   │                                                   │ （リクエストは普通に処理される）
   │◀────── 200 OK  + データ  （Access-Control-Allow-Originなし）
   │
   ✖ ブラウザ「許可のメモがない」→ JSにはレスポンスを渡さず、コンソールにCORSエラーを出す

【サーバーが許可している場合】
   │  GET /data  Origin: https://foo.example  ───────▶│
   │◀────── 200 OK  + データ
   │         Access-Control-Allow-Origin: https://foo.example
   │
   ✅ ブラウザ「メモと一致」→ JSにレスポンスを渡す
~~~
- ポイント: **リクエストはサーバーに届いている**。ブラウザが止めるのは「JSがレスポンスを読むこと」
  - なので「CORSエラー = サーバーに届いていない」とは限らない。サーバーのログには残っていることが多い

#### 4. preflight が必要かの判定フロー
~~~
fetch / XHR でクロスオリジンにリクエスト
        │
        ▼
 メソッドは GET / HEAD / POST のどれか？ ──いいえ──┐
        │はい                                      │
        ▼                                          │
 独自ヘッダーや Authorization ヘッダーを付けている？ ──はい──┤
        │いいえ                                    │
        ▼                                          │
 Content-Type が form形式 / text/plain 以外？ ──はい──┤
 （e.g. application/json）                         │
        │いいえ                                    │
        ▼                                          ▼
  simple request                            preflight が必要
  （そのまま送信）                        （先に OPTIONS を送る）
~~~
- よくある落とし穴: `fetch(url, { method: 'POST', headers: {'Content-Type': 'application/json'}, body: ... })` は **POSTでもpreflightになる**

#### 5. preflight ありのときの流れ
~~~
 ブラウザ(https://foo.example のJS)                    サーバー(https://bar.other)
   │
   │ ① 「この条件で本番リクエスト送っていい？」（preflight）
   │  OPTIONS /doc
   │  Origin: https://foo.example
   │  Access-Control-Request-Method: POST
   │  Access-Control-Request-Headers: content-type, x-pingother ───▶│
   │                                                                  │
   │ ② 「いいよ」（※2xxで返す。Cookie等の認証情報は付かない）        │
   │◀──  204 No Content
   │      Access-Control-Allow-Origin: https://foo.example
   │      Access-Control-Allow-Methods: POST, GET, OPTIONS
   │      Access-Control-Allow-Headers: X-PINGOTHER, Content-Type
   │      Access-Control-Max-Age: 86400   ← この間はpreflightを省略(キャッシュ)
   │
   │ ③ 本番リクエスト
   │  POST /doc   Origin: https://foo.example ─────────────────────▶│
   │                                                                  │
   │ ④ 本番レスポンス（ここにも Allow-Origin が必要！）               │
   │◀──  200 OK
   │      Access-Control-Allow-Origin: https://foo.example
   ▼
 ②が許可していない/2xxでない場合は、③の本番リクエスト自体が送られない
~~~

#### 6. エラーから原因を探す早見表
| ブラウザに出る症状 | よくある原因 | 対処 |
|---|---|---|
| `No 'Access-Control-Allow-Origin' header is present` | サーバーがヘッダーを返していない（preflightか本番どちらか） | 本番レスポンスにも `Access-Control-Allow-Origin` を付ける |
| `Response to preflight request doesn't pass access control check` | preflight(OPTIONS)が失敗している（404/405/401/3xxなど、または`Allow-*`が不足） | OPTIONSを2xxで返す。認証より前で処理。`Allow-Methods`/`Allow-Headers`を確認 |
| `Request header field xxx is not allowed by Access-Control-Allow-Headers` | 使ったヘッダーが `Allow-Headers` にない | 該当ヘッダーを `Allow-Headers` に追加 |
| `Credential is not supported if the CORS header 'Access-Control-Allow-Origin' is '*'` | `credentials: 'include'` なのに `Allow-Origin: *` | 特定のオリジンを返す + `Allow-Credentials: true` |
| `redirected ... disallowed for cross-origin requests that require preflight` | preflight先がリダイレクトされる | リダイレクトされないURLを直接叩く（末尾スラッシュ、http/https） |
| レスポンスは取れるが特定のヘッダーが `undefined` | `Expose-Headers` に含まれていない | `Access-Control-Expose-Headers` に追加 |

---

### 詳細
- **https://developer.mozilla.org/ja/docs/Web/HTTP/CORS**
- SOP(Same-Origin Policy、同一オリジンポリシー)は、あるオリジンのスクリプトが別オリジンのリソース（レスポンス）を読み取ることを制限するブラウザの仕組みで、CORSはそれを**サーバー側が明示的に許可するための仕組み**
  - **Origin = スキーム(http/https) + ホスト + ポート** の組み合わせ。どれか1つでも違えば別オリジン
    - e.g. `http://localhost:8080` と `http://localhost:8000` はポートが違うので別オリジン、`http://example.com` と `https://example.com` もスキームが違うので別オリジン
  - SOPが制限するのは主に「クロスオリジンの**レスポンスをJavaScriptから読むこと**」で、リクエスト自体はサーバーに届く場合がある（後述の simple request）
    - MDNの整理: クロスオリジンの **書き込み**（リンク、リダイレクト、フォーム送信）は通常許可、**埋め込み**（`<img>`や`<script>`など）も通常許可、**読み取り**は通常禁止
- CORSがある理由
  - 信頼できないサイト(URL)のJavaScriptが、ユーザーのブラウザ経由で他サイトのデータを読み取ったりするのを防ぐため
  - 例えばセッションIDのCookieがブラウザに保存されている状態で、フィッシングサイトに騙されて悪意のあるサイトからJavaScriptがブラウザにロードされたとする。もしSOPがなければ、そのJavaScriptがセッションを保持しているサイト(e.g. yahoo)に対してCookieつきでリクエストを送り、レスポンスを読み取ったりできてしまう。そのため、事前に許可されているサイト(URL)にだけ**レスポンスの読み取りを許可**する
  - ※ クロスオリジンの `fetch` は既定で Cookie を送らない（`credentials: 'same-origin'`）。Cookieを送るには `credentials: 'include'` の指定と、サーバー側の `Access-Control-Allow-Credentials: true` が必要（後述）
  - ※ Cookie自体の `SameSite` 属性も別に効く（クロスサイトのリクエストにCookieを送るかを制御する）。`SameSite` 未指定のときの既定値は `Lax` 扱いだが、これは**ブラウザ依存**（MDNのブラウザ互換性データでは Chrome 80以降が既定Lax、Firefoxは設定フラグを有効にした場合のみ、Safariは未対応）。`SameSite=None` を使う場合は `Secure` 属性も必須
  - ※ `SameSite`（「サイト」＝eTLD+1単位）とSOP/CORSの「オリジン」（スキーム+ホスト+ポート）は別の概念。同じサイトでもオリジンが違えばCORSの対象になる（e.g. `app.example.com` と `api.example.com`）
- **CORSはブラウザだけの仕組み**
  - curl、サーバー間通信、Postmanなどブラウザ以外のクライアントにはCORSは効かない。なのでCORSはサーバーの認証・認可の代わりにはならない
  - 後述の simple request はCORSの許可がなくてもサーバーに届いて処理される（副作用が起きる）ので、CSRF対策は別途必要
- SOPによってCORSエラーを出す主体は **ブラウザ(e.g. Chrome)**
  - ブラウザの開発者ツールから以下のようなCORSエラーを確認できる
    ~~~
    Access to fetch at 'http://localhost:8000/' from origin 'http://localhost:8080' has been blocked by CORS policy: Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled.
    ~~~
  - エラー文にある `no-cors` モードにすると、レスポンスが opaque（中身をJavaScriptから読めない）になるだけで、データを取得できるようになるわけではない。CORSエラーの解決策にはならない
- 通常、ブラウザは異なるオリジン(サイト/URL)からのスクリプト(Javascript)によるクロスオリジンのレスポンスの読み取りを制限するけど、サーバーは特定のヘッダーを使用して、特定のオリジンへのレスポンスの共有を許可することができる。
例えば、あるサイトが別のオリジン（例えばAPIサーバー）からのリクエストを許可したい場合、その **サーバーはCORSヘッダー（`Access-Control-Allow-Origin`など）を含むレスポンスを返すことで、ブラウザに対してそのリクエストを許可することを伝える。**
- CORSの対象は主に `fetch` / `XMLHttpRequest`（とWebフォントなど）。`<img>`、`<script>`、`<form>`の送信などによる通常のクロスオリジンリクエストには、基本的にCORSのチェックは掛からない
  - ただし `crossorigin` 属性つきの`<img>`/`<script>`、`<script type="module">`、Webフォントなどは、CORSモードでリクエストされるので `Access-Control-Allow-Origin` が必要

### simple request（プリフライトが発生しないリクエスト）
- 以下の条件を**すべて**満たすリクエストは preflight なしでそのまま送信される（なお、レスポンスをJavaScriptから読むには `Access-Control-Allow-Origin` が必要）
  - メソッドが `GET` / `HEAD` / `POST` のいずれか
  - ブラウザが自動で付けるヘッダー以外に、手動で設定できるヘッダーが **CORS-safelisted request header** のみ
    - `Accept`、`Accept-Language`、`Content-Language`、`Content-Type`、`Range`（単一レンジのみ）
  - `Content-Type` を指定する場合は `application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain` のいずれか
  - `XMLHttpRequest` の場合、`xhr.upload` にイベントリスナーが登録されていない
  - リクエストに `ReadableStream` が使われていない
  - safelistedなヘッダーでも値に追加の制限がある（e.g. 値の長さが128バイト以下、`Accept-Language`/`Content-Language` は英数字・空白・`*,-.;=` のみ、`Content-Type`/`Accept` に特定の記号（`"():<>?@[\]{}` など）を含まない）。違反するとpreflightが発生する
- つまり **`POST` でも `Content-Type: text/plain` や form 形式なら preflight は発生しない**。逆に **`GET` でも `Authorization` やカスタムヘッダー(e.g. `X-PINGOTHER`)を付けると preflight が発生する**
- simple request が preflight 不要なのは、HTMLの`<form>`が昔から任意のオリジンへ同等のリクエストを送れるため（サーバー側が元々CSRF対策をしている前提）

### preflight（プリフライト）
- simple request の条件を満たさないリクエスト（e.g. `PUT` / `DELETE` / `PATCH`、`Content-Type: application/json` の `POST`、`Authorization`ヘッダーやカスタムヘッダー付きのリクエスト）は、最初にブラウザーが`OPTIONS`リクエストメソッドを用いて、あらかじめリクエストの「**preflight**」 (実際のリクエストのメソッドとヘッダーがサーバーに許可されるかの確認) を行い、サーバーの「認可」のもとに実際のリクエスト(e.g. `POST`)を送信する
  - 実務で `POST` がpreflightになる一番多い原因は `Content-Type: application/json`
  - preflightリクエストには以下のヘッダーが付く
    - `Origin`
    - `Access-Control-Request-Method`：実際のリクエストで使うメソッド
    - `Access-Control-Request-Headers`：実際のリクエストで使うヘッダー（simple request の範囲外のもの）
  - 実際のリクエスト(e.g. `POST`)には `Access-Control-Request-*` ヘッダーは付かない
- なのでサーバ側で`POST`メソッドなどに対しては`OPTIONS`メソッドに対してもCORS設定をする必要がある
  - preflightへのレスポンスは **2xx（ok status）** である必要がある（4xx/5xxだと失敗する）
  - **preflightリクエストには認証情報(Cookie / Authorization等)は含まれない**。preflightのOPTIONSに認証を要求するとCORSエラーになるので、認証ミドルウェアより前でOPTIONSを処理する必要がある
  - preflightが成功しても、**実際のレスポンスにも `Access-Control-Allow-Origin` が必要**
  - preflightへのリダイレクト(3xx)は成功扱いにならず失敗する（Fetch仕様では「CORSチェック成功 かつ ok status」が条件。ブラウザによっては `Request requires preflight, which is disallowed to follow cross-origin redirects.` というエラーになる）
    - e.g. APIのURL末尾スラッシュの有無で301リダイレクトされる、httpからhttpsへリダイレクトされる、といったケースでCORSエラーになりがち

### CORSレスポンスヘッダー
| ヘッダー | 内容 |
|---|---|
| `Access-Control-Allow-Origin` | レスポンスの共有を許可するオリジン（`*` または特定の1オリジン） |
| `Access-Control-Allow-Methods` | 許可するメソッド（preflightのレスポンス）。`GET`/`HEAD`/`POST`は指定しなくても常に許可される |
| `Access-Control-Allow-Headers` | 許可するリクエストヘッダー（preflightのレスポンス）。preflightに`Access-Control-Request-Headers`が含まれる場合は必須。safelistedなヘッダーは指定不要 |
| `Access-Control-Max-Age` | preflightの結果をキャッシュする秒数 |
| `Access-Control-Allow-Credentials` | `true`の場合、Cookie等の認証情報つきのリクエストのレスポンスを共有してよい（有効な値は`true`のみ。不要なら`false`ではなくヘッダー自体を付けない） |
| `Access-Control-Expose-Headers` | JavaScriptから読み取れるようにするレスポンスヘッダー。既定ではCORS-safelistedなレスポンスヘッダー（`Cache-Control`、`Content-Language`、`Content-Length`、`Content-Type`、`Expires`、`Last-Modified`、`Pragma`）のみ読める。e.g. `Content-Disposition`や独自の`X-Request-Id`を読みたい場合は列挙が必要 |

- `Access-Control-Allow-Origin: null` は使わない（`file:`や`data:`、sandbox化されたiframeのオリジンは`null`になり、攻撃者も`null`オリジンの文書を作れるため）

- `Access-Control-Max-Age`
  - 既定値は**5秒**
  - ブラウザごとに上限があり、指定値がそれを超えると上限が優先される
    - Chromium: **2時間（7200秒）**（v76以降。それ以前は10分）
    - Firefox: **24時間（86400秒）**
- レスポンス例（preflight）
  ~~~
  HTTP/1.1 204 No Content
  Access-Control-Allow-Origin: https://foo.example
  Access-Control-Allow-Methods: POST, GET, OPTIONS
  Access-Control-Allow-Headers: X-PINGOTHER, Content-Type
  Access-Control-Max-Age: 86400
  ~~~

### 認証情報（credentials）つきのリクエスト
- `fetch(url, { credentials: 'include' })`（XHRなら `withCredentials = true`）でCookie等を送る場合
  - サーバーは `Access-Control-Allow-Credentials: true` を返す必要がある（preflightのレスポンスにも必要）。ないとブラウザがレスポンスを破棄する
  - `Access-Control-Allow-Origin: *` は**使えない**。リクエストの`Origin`と一致する**特定のオリジン**を返す必要がある
  - `Access-Control-Allow-Methods` / `Access-Control-Allow-Headers` / `Access-Control-Expose-Headers` のワイルドカード(`*`)も、ワイルドカードとして扱われず（文字通りの`*`という名前として解釈され）無効になる（メソッドやヘッダーを明示的に列挙する）
  - `Authorization` ヘッダーは、認証情報なしのリクエストでも `Access-Control-Allow-Headers: *` に含まれず、常に明示的に列挙する必要がある
  - 「認証情報」にはCookieのほか、TLSクライアント証明書や認証ヘッダー(Basic認証等)も含まれる
- 関連エラー: `Reason: Credential is not supported if the CORS header 'Access-Control-Allow-Origin' is '*'`

### `Vary: Origin`
- `Access-Control-Allow-Origin` をリクエストの`Origin`に応じて動的に返す場合(e.g. 許可リストの中から一致したものを返す)は、**`Vary: Origin`** を付ける
  - 付けないと、CDNやブラウザのキャッシュが別オリジン向けのレスポンスを使い回して、誤った`Allow-Origin`が返りCORSエラーになることがある

### CORSエラーの主な対処法
- サーバー側で適切なCORSヘッダーを返すようにする（基本）
  - `Access-Control-Allow-Origin` に許可するオリジンだけを指定する。むやみに `*` や、リクエストの`Origin`をそのまま反射する実装にしない（特に認証情報つきのAPI）
- 開発時はフロントエンドの開発サーバーのプロキシ(e.g. Vite/webpackの`proxy`)でフロントと同一オリジンから見せる
- リバースプロキシ(e.g. nginx、CloudFront、API Gateway)でパスを統合して同一オリジンにする
- `no-cors` モードで回避しようとしない（レスポンスが読めないため）
