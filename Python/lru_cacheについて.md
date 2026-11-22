# lru_cacheについて
- `functools.lru_cache`は、**関数の戻り値を引数ごとにメモリ上にキャッシュ（メモ化）するデコレータ**
  - 同じ引数で2回目以降に呼ばれたとき、関数本体を実行せずに**前回の戻り値をそのまま返す**
  - 標準ライブラリ（`functools`）に入っているため、追加インストールは不要
- LRUは **Least Recently Used（最近最も使われていないもの）** の略で、キャッシュが上限（`maxsize`）に達したときに**一番長い間使われていないエントリから捨てる**というキャッシュの追い出しルールのこと
- 関連: [Decoratorsについて](Decoratorsについて.md)（デコレータ自体の仕組み）

## 1. 何が嬉しいのか
- 同じ引数で何度も呼ばれる**重い処理（計算・ファイル読み込み・設定読み込みなど）を1回だけ実行**して、2回目以降は使い回せる
- 関数に`@lru_cache`を付けるだけで使えて、キャッシュ用のdictを自前で管理しなくてよい
- 主な用途
  - **再帰関数の高速化**（フィボナッチ数など、同じ引数で何度も再計算される処理）
  - **設定やクライアントなどを1回だけ生成して使い回す**（シングルトン的な使い方。→[シングルトン(Singleton)について](シングルトン(Singleton)について.md)、[設定管理（pydantic-settings）について](FastAPI/設定管理（pydantic-settings）について.md)）
  - 純粋関数（同じ入力なら常に同じ出力）の結果キャッシュ

## 2. 基本的な使い方
### 例1: 再帰関数の高速化
```python
from functools import lru_cache

@lru_cache
def fib(n: int) -> int:
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(100))  # 354224848179261915075
```
- キャッシュなしだと`fib(100)`は指数関数的に再計算が増えて現実的な時間では終わらない
- `@lru_cache`付きだと、各`n`について1回ずつしか計算されないので一瞬で終わる

### 例2: 動作を確認する
```python
from functools import lru_cache

@lru_cache(maxsize=2)
def double(x):
    print(f"calc {x}")
    return x * 2

double(1)   # calc 1  （miss: 実行される）
double(2)   # calc 2  （miss）
double(1)   # 出力なし （hit: キャッシュから返る）
double(3)   # calc 3  （miss: 上限2を超えるので、最も使われていない 2 が追い出される）
double(2)   # calc 2  （2は追い出されているので再計算）

print(double.cache_info())
# CacheInfo(hits=1, misses=4, maxsize=2, currsize=2)
```

## 3. デコレータの書き方と`maxsize`
```python
@lru_cache                 # maxsize=128（デフォルト）
@lru_cache(maxsize=256)    # 上限を指定
@lru_cache(maxsize=None)   # 上限なし（追い出しなし）
@lru_cache(maxsize=0)      # キャッシュしない（統計だけ取りたい場合など）
```
| 指定 | 挙動 |
| --- | --- |
| `maxsize=128`（デフォルト） | 最大128エントリ。超えたら最も使われていないものから捨てる |
| `maxsize=N` | 最大Nエントリ |
| `maxsize=None` | 上限なし。LRUの追い出しが無くなり、**エントリが増え続ける** |
| `maxsize=0` | 何もキャッシュしない |

- `@lru_cache`（括弧なし）で使えるのはPython 3.8以降。それ以前は`@lru_cache()`と括弧が必要
- `maxsize`は**2の累乗にするとLRUの動作が最も効率的になる**（公式ドキュメントの記載）
- 引数の組み合わせが有限・少数だと分かっている（設定取得のような引数なしの関数など）場合は`maxsize=None`でよい。引数が無限に増えうる場合は上限を付けないとメモリを食い続ける

## 4. 管理用メソッド（デコレートした関数に生える）
| メソッド / 属性 | 内容 |
| --- | --- |
| `f.cache_info()` | `CacheInfo(hits, misses, maxsize, currsize)`を返す。ヒット率の確認に使う |
| `f.cache_clear()` | キャッシュを全削除し、統計もリセットする |
| `f.cache_parameters()` | `{'maxsize': ..., 'typed': ...}`を返す（Python 3.9以降） |
| `f.__wrapped__` | デコレート前の元の関数。キャッシュを**バイパスして直接呼びたい**ときに使う |

```python
f.cache_clear()
print(f.cache_info())
# CacheInfo(hits=0, misses=0, maxsize=2, currsize=0)

f.__wrapped__(1)   # キャッシュを使わず元の関数を直接実行
```

## 5. 仕組み
- 内部的には、**引数から作ったキー → 戻り値**の辞書を持っている。呼び出しごとにキーを作って辞書を引き、あれば返し、無ければ関数を実行して格納する
- キャッシュが`maxsize`を超えたとき、最も長く使われていないエントリを捨てる（直近に使われたものほど残る）
- 辞書のキーになるので、次の制約が生まれる（→ 6章）

## 6. 制約・注意点
### 6-1. 引数はすべてハッシュ可能（hashable）である必要がある
- `list`、`dict`、`set`などは渡せず、`TypeError`になる
  ```python
  @lru_cache
  def h(x):
      return x

  h([1, 2])   # TypeError: unhashable type: 'list'
  ```
- 対処: 呼び出し側で`tuple`や`frozenset`に変換して渡す

### 6-2. 呼び出し方が違うと別のキャッシュとして扱われる
- 同じ意味でも、**位置引数とキーワード引数の違い、引数の順序、デフォルト値の明示有無**でキャッシュが別になる
  ```python
  @lru_cache
  def g(a, b=0):
      return a + b

  g(1, 2)
  g(1, b=2)
  g(a=1, b=2)
  print(g.cache_info())
  # CacheInfo(hits=0, misses=3, maxsize=128, currsize=3)  ← 3回とも別エントリ

  g(1)
  g(1, 0)    # デフォルト値と同じ値でも別エントリ
  ```
- ヒット率を上げたいなら、呼び出し側で引数の渡し方を統一する

### 6-3. `typed`オプション
- `typed=True`にすると、**値が等しくても型が違う引数は別エントリ**として扱う（`f(3)`と`f(3.0)`を区別する）
  ```python
  @lru_cache(typed=True)
  def t(x):
      return x
  ```
- `typed=False`（デフォルト）では`f(3)`と`f(3.0)`が同一扱いになることもあるが、**どちらになるかは保証されない**（公式ドキュメントでも「別の呼び出しとして扱われることがある」とされている）。型の区別が結果に影響する関数では`typed=True`を明示する

### 6-4. 戻り値のオブジェクトは**同じものが共有される**（ミュータブルに注意）
- キャッシュから返されるのはコピーではなく**同一オブジェクト**なので、呼び出し側が書き換えるとキャッシュの中身も変わる
  ```python
  @lru_cache
  def get_list():
      return []

  get_list().append(1)
  print(get_list())   # [1]  ← キャッシュ内のリストが書き換わっている
  ```
- 対処: `tuple`や`frozenset`、`dataclass(frozen=True)`などイミュータブルな値を返す。→[list・dictの参照渡しと安全なコピー方法](list・dictの参照渡しと安全なコピー方法.md)

### 6-5. 例外はキャッシュされない
- 関数が例外を送出した場合、その呼び出しは**キャッシュされず**、次に同じ引数で呼ぶと再度関数が実行される
- 失敗を含めてキャッシュしたい場合は、自前で結果（成功/失敗）を戻り値として返す設計にする

### 6-6. 有効期限（TTL）が無い
- `lru_cache`は**時間では失効しない**。上限に達して追い出されるか、`cache_clear()`を呼ぶまで残り続ける
- 「5分ごとに再取得したい」のような用途には向かない。TTLが必要なら`cachetools`の`TTLCache`などを使うか、`cache_clear()`を定期的に呼ぶ
- DBやAPIの結果をキャッシュすると、**元データが更新されても古い値を返し続ける**点に注意

### 6-7. プロセス単位のキャッシュ
- キャッシュは**そのPythonプロセスのメモリ内**にだけ存在する
- `gunicorn`/`uvicorn --workers N`のように複数プロセスで動かす場合、**プロセスごとに別のキャッシュ**になる。プロセス間で共有したい場合はRedis等の外部キャッシュを使う（→[Elasticache Redisについて](../AWS/Elasticache%20Redisについて.md)）

### 6-8. スレッドセーフだが、同時実行での重複計算は防げない
- キャッシュの内部データ構造自体は**スレッドセーフ**（壊れることはない）
- ただし、**キャッシュに入る前に複数スレッドが同じ引数で同時に呼ぶと、関数本体が複数回実行されうる**。「必ず1回だけ実行したい」場合（重い初期化など）は、ロックを併用する必要がある
  ```python
  # 3スレッドが同時に slow(1) を呼ぶと、関数本体が3回実行された（検証済み）
  ```

### 6-9. `async def`の関数には使えない（付けると壊れる）
- `@lru_cache`を`async def`に付けると、キャッシュされるのは**コルーチンオブジェクト**であり、結果ではない
- コルーチンは**1回しか`await`できない**ため、2回目の呼び出しで次のエラーになる
  ```python
  @lru_cache
  async def a(x):
      return x

  await a(1)
  await a(1)   # RuntimeError: cannot reuse already awaited coroutine
  ```
- 非同期関数をキャッシュしたい場合は`async-lru`などの専用ライブラリを使う（→[非同期処理(async, await)について](非同期処理(async,%20await)について.md)）

## 7. メソッドに付けるときの注意（メモリリーク）
- インスタンスメソッドに`@lru_cache`を付けると、`self`もキャッシュのキーに含まれる
- その結果、**キャッシュがインスタンスへの参照を保持し続けて、インスタンスが解放（GC）されない**
  ```python
  import gc, weakref

  class A:
      @lru_cache
      def m(self, x):
          return x

  a = A()
  a.m(1)
  r = weakref.ref(a)
  del a
  gc.collect()
  print(r() is not None)   # True  ← 削除したはずのインスタンスが生き残っている
  ```
- 加えて、キャッシュは**クラスで1つ**（インスタンスごとではない）で、`self`の`__hash__`/`__eq__`に依存する
- 対処
  - 引数なしで結果を1回だけ計算するプロパティなら**`functools.cached_property`**を使う（キャッシュがインスタンスに紐づくので、インスタンスと一緒に解放される）
  - `lru_cache`は**メソッドではなくモジュールレベルの関数**に付ける
  - `@staticmethod`と併用する場合は`@staticmethod`を外側に、`@lru_cache`を内側に書く
    ```python
    class B:
        @staticmethod
        @lru_cache
        def s(x):
            return x
    ```

## 8. `functools.cache`との違い
- Python 3.9で追加された`@cache`は、**`@lru_cache(maxsize=None)`と同じ**（上限なしのキャッシュ）
  ```python
  from functools import cache

  @cache
  def c(x):
      return x
  ```
- 追い出し処理が無い分、わずかに軽くて書き方も簡潔
- **上限が無いのでメモリが増え続ける**可能性がある。引数のバリエーションが有限と分かっているときだけ使う

| | `@lru_cache` | `@cache` |
| --- | --- | --- |
| 上限 | `maxsize`で指定（デフォルト128） | なし |
| 追い出し | LRUで古いものから | なし |
| 追加バージョン | Python 3.2 | Python 3.9 |
| 向いているケース | 引数のバリエーションが多い・不明 | 引数が少数・有限と分かっている |

## 9. 実用例: FastAPIの設定を1回だけ読み込む
```python
from functools import lru_cache
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    database_url: str


@lru_cache
def get_settings() -> Settings:
    return Settings()   # 環境変数の読み込み・バリデーションは初回の1回だけ
```
- 引数なしの関数に付けると、**1回目の呼び出し結果を以後ずっと返す**ので、シングルトン的に使える
- リクエストのたびに`.env`を読み直す無駄を避けられる
- 詳しくは[設定管理（pydantic-settings）について](FastAPI/設定管理（pydantic-settings）について.md)を参照

### テストでの注意
- キャッシュはプロセス内に残るため、**テスト間で前のテストの値が残る**ことがある
- teardown（`pytest`のfixture）で`get_settings.cache_clear()`を呼んでリセットする
  ```python
  import pytest

  @pytest.fixture(autouse=True)
  def clear_settings_cache():
      yield
      get_settings.cache_clear()
  ```

## まとめ
- `lru_cache`は**関数の戻り値を引数をキーにしてメモリに保存し、同じ引数なら再計算せず返す**デコレータ。上限を超えたら**最も使われていないエントリ**から捨てる
- 向いているのは、**同じ引数で何度も呼ばれる純粋関数**（再帰の高速化、設定・クライアントの使い回し）
- 使う前に確認すること
  - 引数が**ハッシュ可能**か
  - 戻り値が**ミュータブルでない**か（共有される）
  - **データが古くなっても問題ないか**（TTLなし）
  - **メソッド**に付けていないか（メモリリーク）
  - **`async def`**に付けていないか（コルーチンの再利用エラー）
- `cache_info()`でヒット率を確認でき、`cache_clear()`でテスト時などにリセットできる
