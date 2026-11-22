# FastAPIの設定管理（pydantic-settings）について

環境変数や`.env`ファイルから設定値（DB接続文字列、APIキー、デバッグフラグなど）を読み込むには、**`pydantic-settings`** の `BaseSettings` を使うのが定番。[APIRouterについて](APIRouterについて.md)の推奨ディレクトリ構成に出てくる `core/config.py` がまさにこの用途。

> 出典: [FastAPI公式 - Settings and Environment Variables](https://fastapi.tiangolo.com/advanced/settings/)

---

## 1. なぜ必要か

設定値をコードにベタ書きすると、環境（ローカル/ステージング/本番）ごとに差し替えるたびにコード変更が必要になる。環境変数から読み込む形にしておけば、**コードは変えずデプロイ環境の設定だけ変える**ことができる。`pydantic-settings`を使うメリットは、これを**型付き・バリデーション付き**で行える点。

```bash
pip install pydantic-settings
```

> [!NOTE]
> Pydantic v1では`BaseSettings`は`pydantic`本体に含まれていたが、**Pydantic v2からは`pydantic-settings`という別パッケージに分離**された。`from pydantic import BaseSettings`は動かなくなるので注意（`from pydantic_settings import BaseSettings`が正しい）。

---

## 2. 基本形

```python
# core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "My API"
    debug: bool = False
    database_url: str # デフォルト値なし → 必須（環境変数に無いと起動時エラー）
    secret_key: str # デフォルト値なし → 必須（database_urlと同様）
    allowed_hosts: list[str] = ["localhost"]

    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")


settings = Settings()
```

- フィールド名（`database_url`）は**大文字小文字を区別せず**環境変数名（`DATABASE_URL`）にマッチする（デフォルトの挙動）
- デフォルト値の無いフィールドは**必須**。環境変数にも`.env`にも無ければ、アプリ起動時に`ValidationError`で落ちる（ **→設定漏れを早期に検知できる** ）
- `list[str]`のような複合型も、環境変数側は`ALLOWED_HOSTS='["a.com", "b.com"]'`のようにJSON文字列で渡せば自動でパースされる

```bash
# .env
DATABASE_URL=postgresql://user:pass@localhost/db
SECRET_KEY=super-secret
DEBUG=true
```

### `model_config`とは

`model_config`は、**Pydantic v2のモデルクラスの振る舞いを設定するための特別なクラス属性**（名前は固定）。フィールドとは別に、「このモデルをどう動かすか」をクラス側に書いておく場所。

- Pydantic v1では内部クラス`class Config:`に書いていたが、**v2では`model_config = ...`に変わった**
- フィールドではないので、型アノテーション（`: str`など）は付けず、単に`=`で代入する
- `BaseSettings`では、`.env`の場所や環境変数名の扱いなど**設定の読み込み方**を指定するのに使う

書き方は2通りある。

```python
# ① SettingsConfigDict を使う（TypedDictなので、IDEでキーの補完・型チェックが効く。推奨）
model_config = SettingsConfigDict(env_file=".env")

# ② 普通のdictで書く（動作は同じ。6章の例）
model_config = {"env_nested_delimiter": "__"}
```

`BaseSettings`でよく使うキー:

| キー | 意味 |
|---|---|
| `env_file` | 読み込む`.env`ファイルのパス（5章のように環境ごとに切り替えも可） |
| `env_file_encoding` | `.env`ファイルの文字コード |
| `env_prefix` | 環境変数名の接頭辞（例: `env_prefix="APP_"`なら`APP_DATABASE_URL`にマッチ） |
| `env_nested_delimiter` | ネストした設定の区切り文字（6章参照。例: `__`） |
| `case_sensitive` | 環境変数名の大文字小文字を区別するか（デフォルトは`False`） |
| `extra` | 未定義のキー（`.env`内の余分な変数など）の扱い。`ignore` / `forbid` / `allow`。**`BaseSettings`のデフォルトは`forbid`**（下記参照） |

> [!NOTE]
> 通常の`BaseModel`でも`model_config = ConfigDict(...)`として同様に使える。`SettingsConfigDict`は`ConfigDict`を継承したもので、環境変数まわりのキーが追加されている。

> [!WARNING]
> **`extra`のデフォルトは`forbid`**。`.env`ファイルに`Settings`で定義していないキーがあると`ValidationError`になる（複数アプリで`.env`を共有している場合などに詰まりがち）。
> - 対象は`.env`の中身のみ。OSの環境変数にある無関係な変数（`PATH`など）は`forbid`でも無視される
> - Pydantic v1と同じ挙動にしたい場合は`extra="ignore"`にする。ただし、**変数名のタイプミスがエラーにならず、デフォルト値のまま動いてしまう**点には注意

---

## 3. `Depends`経由で使う（キャッシュ付き）

`settings`をモジュールグローバルとして直接importして使うこともできるが、公式は**依存性注入 + `lru_cache`**を推奨している。テスト時に差し替えやすくなるため（→[テスト（TestClient）について](テスト（TestClient）について.md)の`dependency_overrides`）。

```python
# core/config.py
from functools import lru_cache
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    app_name: str = "My API"
    database_url: str


@lru_cache
def get_settings() -> Settings:
    return Settings()   # 一度だけインスタンス化し、以後はキャッシュを返す
```

```python
# main.py
from typing import Annotated
from fastapi import Depends, FastAPI
from core.config import Settings, get_settings

app = FastAPI()

SettingsDep = Annotated[Settings, Depends(get_settings)]


@app.get("/info")
async def info(settings: SettingsDep):
    return {"app_name": settings.app_name}
```

- `@lru_cache`により、`Settings()`（環境変数読み込み・バリデーション）は**リクエストごとではなく初回の1回だけ**実行される
- テストでは`app.dependency_overrides[get_settings] = lambda: Settings(database_url="sqlite:///test.db")`のように差し替えられる

---

## 4. `lifespan`との役割分担

[lifespanについて](lifespanについて.md)の起動処理は「重いリソースの初期化」、`Settings`は「設定値そのものの読み込み」という役割分担になる。多くの場合、`lifespan`内で`get_settings()`を呼んで、その値を使ってDB接続プール等を作る。

```python
from contextlib import asynccontextmanager
from core.config import get_settings


@asynccontextmanager
async def lifespan(app: FastAPI):
    settings = get_settings()
    app.state.db_pool = create_pool(settings.database_url)   # 設定値を使ってリソースを準備
    yield
    await app.state.db_pool.close()


app = FastAPI(lifespan=lifespan)
```

---

## 5. 環境ごとに`.env`を切り替える

```python
import os
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "My API"
    database_url: str

    model_config = SettingsConfigDict(
        env_file=f".env.{os.getenv('ENVIRONMENT', 'development')}",
        env_file_encoding="utf-8",
    )
```

```
.env.development
.env.staging
.env.production
```

- `ENVIRONMENT=production`のようにOS環境変数で切り替え先を指定し、対応する`.env.*`ファイルを読み込ませる
- **本番では`.env`ファイル自体を使わず、K8sのSecret/ConfigMapやAWS Secrets Managerから環境変数として直接注入する**構成も多い。`pydantic-settings`は「環境変数があればそれを優先し、無ければ`.env`を見る」という優先順位なので、両方の運用に対応できる

### `.env`の場所を指定する（別ディレクトリの`.env`を読む）

`env_file`に相対パスを書くと、**Pythonファイルの場所ではなくカレントディレクトリ（CWD＝プログラムを起動した場所）基準**で探される。`uvicorn`を実行する場所が変わると`.env`が見つからなくなり、しかも**ファイルが無くてもエラーにならず黙って無視される**。

プロジェクトルートなど別ディレクトリの`.env`を確実に読むには、`__file__`を基準に`Path`でパスを組み立てる。

```python
# core/config.py
from pathlib import Path
from pydantic_settings import BaseSettings, SettingsConfigDict

BASE_DIR = Path(__file__).resolve().parent.parent   # core/ の1つ上 = プロジェクトルート


class Settings(BaseSettings):
    database_url: str

    model_config = SettingsConfigDict(
        env_file=BASE_DIR / ".env",
        env_file_encoding="utf-8",
    )
```

```
project/            ← BASE_DIR（.envはここ）
├── .env
├── main.py
└── core/
    └── config.py   ← __file__
```

- `parent`の数は、`config.py`の位置からルートまでの深さに合わせて調整する（`core/config.py`なら`.parent.parent`、`app/core/config.py`なら`.parent.parent.parent`。`parents[n]`でも書ける）
- 複数ファイルはタプルで渡せる。`env_file=(BASE_DIR / ".env", BASE_DIR / ".env.local")`のように書くと、**後ろのファイルが前のファイルを上書き**する。存在しないファイルは無視される
- 絶対パスのベタ書き（`"/app/.env"`）も動くが環境依存になるので避ける。`~`は自動展開されないため、ホームディレクトリは`Path.home() / ".env"`で指定する

### 値の優先順位（デフォルト）

1. 実際に設定されている**OS環境変数**
2. `.env`ファイルの値
3. `Settings`クラスに書いたデフォルト値

> [!NOTE]
> 厳密には、`Settings(database_url="...")`のように**インスタンス化時に直接渡した引数（init引数）が最優先**で、その次が環境変数。さらに`.env`とデフォルト値の間には`secrets_dir`のファイルも入る（`init引数 > 環境変数 > .env > secretsディレクトリ > デフォルト値`）。

---

## 6. ネストした設定（グループ化）

```python
from pydantic import BaseModel
from pydantic_settings import BaseSettings


class DatabaseSettings(BaseModel):
    host: str = "localhost"
    port: int = 5432
    name: str = "app"


class Settings(BaseSettings):
    app_name: str = "My API"
    database: DatabaseSettings = DatabaseSettings()

    model_config = {"env_nested_delimiter": "__"}   # DATABASE__HOST=... のように渡す
```

```bash
DATABASE__HOST=db.internal
DATABASE__PORT=5432
```

---

## 7. Secretな値の扱い

パスワードやAPIキーなど、ログに誤って出力したくない値には`pydantic.SecretStr`を使う。

```python
from pydantic import SecretStr

class Settings(BaseSettings):
    secret_key: SecretStr

# 使うときは .get_secret_value() で取り出す
settings.secret_key.get_secret_value()

# print(settings) や repr() では "**********" と表示され、値が漏れない
```

---

## ポイントまとめ

- 環境変数/`.env`からの設定読み込みは`pydantic-settings`の`BaseSettings`が定番（Pydantic v2では別パッケージ、インポート元に注意）
- 読み込み方（`.env`のパス・prefix・ネスト区切りなど）は`model_config`（`SettingsConfigDict`）で指定する。Pydantic v1の`class Config`に相当
- デフォルト値の無いフィールドは必須になり、**設定漏れを起動時に検知**できるのが利点
- `@lru_cache`を付けた`get_settings()`を`Depends`経由で使うと、リクエストごとの再読込を避けつつテスト時の差し替え（[テスト（TestClient）について](テスト（TestClient）について.md)）もしやすい
- `.env`は開発用途、本番は環境変数を直接注入（K8s Secret等）という組み合わせがよくある。優先順位は「OS環境変数 > `.env` > デフォルト値」
- パスワード等は`SecretStr`で扱い、ログ出力時の値漏洩を防ぐ
- 起動時に読み込んだ設定値は、[lifespanについて](lifespanについて.md)のリソース初期化にそのまま渡すのが典型的な流れ
