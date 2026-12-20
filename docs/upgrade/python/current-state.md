# sucheme-python の出発点の状態

この文書は、目標水準(`../common/goal.md`)に対して、この実装のどこが足りず、どこが使えるかを、引き上げを始める時点の事実として書く。計画のセッションは、コードを開き直さずに、ここから計画を立てられる。フェイズが進んだら、この文書ではなく、コードと受け入れテストの結果を正とする。

- 調べたコミット: `0685fcea8f62d3ee0b213b868bd0238d8f51ff2d`(2026-11-24 14:40 +0900、`main` の先頭。Dependabot の PR #10 のマージ)
- 調べた日: 2026-12-11
- コードの引用の行番号は、このコミットのものである。パスはリポジトリのルートからの相対パスで書く。
- 「確かめた」と書いたものは、ビルドした実行ファイルで小さな Scheme のプログラムを走らせて確かめた。そう書いていないものは、コードを読んだ結果である。推測は推測と書く。

## 1. 版、ツールチェーン、依存

| 項目 | 状態 |
| --- | --- |
| 版 | `0.1.0`。`pyproject.toml` の `version` と `sucheme/__init__.py` の `__version__` の2か所に同じ値がある。git のタグとリリースはない |
| 対象の Python | `requires-python = ">=3.10"`。CI は 3.10、3.11、3.12 の行列。`.python-version` はない |
| 測った環境 | CPython 3.13.18(uv がシステムの `/usr/local/bin/python3` を選んだ)、uv 0.11.32 |
| パッケージ管理 | uv。ロックファイル `uv.lock`(`version = 1`、`revision = 5`、`[options]` の節なし。待ち期間の設定はない) |
| ビルドの仕組み | setuptools(`[build-system] requires = ["setuptools>=68", "wheel"]`)。ビルドの依存はロックファイルの外にあり、編集可能な形で入れるたびに解決される(下の「依存」) |
| リントとフォーマット | ruff(`[tool.ruff.lint] select = ["E", "F", "W", "I"]`)。フォーマッタは使っていない |
| 型チェック | 設定なし。型ヒントはあるが、値の型の多くは `Any` |
| テスト | pytest と pytest-cov。`addopts` で毎回カバレッジを取る |

### 依存

処理系の本体(`sucheme/` のうち `repl.py` と `web/` を除く部分)は、標準ライブラリ(`fractions`、`math`、`cmath`、`re`、`argparse`)だけを使う。外の依存は、表示の層のためにある。

| 依存 | 種類 | ロックの版 | 用途 |
| --- | --- | --- | --- |
| `flask>=3.0` | 実行時 | 3.1.3 | Web UI(`sucheme-web`、`sucheme/web/app.py`)。werkzeug、jinja2、markupsafe、click、blinker、itsdangerous を連れてくる |
| `prompt_toolkit>=3.0` | 実行時 | 3.0.52 | REPL の行の編集、履歴、補完(`sucheme/repl.py`)。wcwidth を連れてくる。入らないときは readline に落ちる |
| `pytest>=9.0.3` | 開発(`[dependency-groups] dev`) | 9.2.0 | テスト |
| `pytest-cov>=5.0` | 開発 | 7.0.0 | カバレッジ |
| `ruff>=0.4` | 開発 | 0.15.2 | リント |

ロックファイルは、処理系自身を含めて22の包みを持つ。処理系自身(`sucheme`)以外は、すべて PyPI の wheel を持つ。

確かめたこと:

- `uv sync --frozen` で入れたとき、処理系自身を編集可能な形でビルドするために、ロックファイルにない setuptools、wheel、packaging がその場で解決される(`-v` の出力で、setuptools 84.2.1 が選ばれたことを見た)。この解決には、いまは待ち期間が効かない。`[tool.uv] exclude-newer` を設定すると、この解決にも効くことを `-v` の出力(`Solving with exclude-newer`)で確かめた。設定の仕方は `ai-setup.md` に書く。
- `uv sync --frozen --no-build` は、処理系自身に wheel がないため誤りで止まる(`Distribution sucheme==0.1.0 @ editable+. can't be installed because it is marked as --no-build`)。

## 2. 出発点の測定(ベースライン)

キットの受け入れテスト(`../common/acceptance/run_acceptance.py`)を、`--no-prelude` を付けて走らせた結果である。2026-12-11 に測り、`probes` はこの文書を書く際に走らせ直して同じ結果を得た。

前置き(import 宣言)を付けた通常の形では、合格は0件である。この実装は `import` を知らず、`Unbound variable: 'import'` で止まるためである。以下の数は、すべて `--no-prelude` の値であり、基準を満たしたことにはならない。

| 基準 | 合格 | 全体 | 備考 |
| --- | --- | --- | --- |
| probes(`kind: check`) | 53 | 94 | プローブのファイルは106。うち12は `kind: observe` |
| identifiers | 486 | 557 | 欠けているのは71 |
| r7rs(節) | 4 | 18 | 合格したテストは509件 |

### 失敗したプローブ(分類ごと)

「誤り」は終了コード1で止まったもの、「不一致」は最後まで走ったが出力が違うものである。

| 分類 | 合格 / 判定あり | 落ちたプローブと、最初の誤り |
| --- | --- | --- |
| continuation | 4 / 6 | `reentry`、`dynamic-wind-reentry`: 継続に再入すると、ホストの例外 `sucheme.types.ContinuationException` が Python のスタックトレースとともに漏れる |
| core | 16 / 18 | `printing`: `display` がリストの中の文字列と文字を `write` の形で書く(`(a "b" #\c)`)。`shadow-syntax-keyword`: `if` という名前の仮引数が特殊形式として扱われ、`(2 5)` を出す |
| macro | 6 / 12 | 不一致: `hygiene-swap`(`(1 2)`)、`hygiene-introduced-binding`(`#f`)、`referential-transparency`(`shadowed`)。誤り: `custom-ellipsis`(`Too few arguments`)、`ellipsis-escape`(`Ellipsis with no pattern variables`)、`vector-pattern`(`No matching syntax-rules pattern`) |
| numeric | 7 / 12 | `complex`: `(sqrt -1)` で `ValueError: math domain error`。`exactness`: `(inexact->exact (floor 2.5))` が `2/1`。`floor-truncate`、`nan-inf`、`r7rs-integer-ops`: `exact-integer?`、`nan?`、`exact-integer-sqrt` が未束縛 |
| r7rs | 7 / 21 | 未束縛: `case-lambda`、`cond-expand`、`define-values`、`error-object?`、`environment`、`vector-copy!`、`import`。ホストの例外: `delay-force`(`RecursionError`)、`list-procedures`(`assoc` の3引数で `TypeError`)、`parameterize`(`NotImplementedError`)。不一致: `guard-raise`、`guard-reraise`、`raise-continuable`。`write-cyclic`: 印字が止まらず、メモリの上限で殺された |
| robustness | 3 / 7 | `deep-recursion-10k`、`-100k`、`-1m`、`equal-long-list`: すべて `RecursionError` |
| string | 4 / 10 | 未束縛: `bytevector-u8-ref`、`digit-value`、`string-map`、`read-string`。`char-names`: `#\alarm` で `LexerError`。`read-char`: `peek-char` が常に eof を返す |
| tco | 6 / 8 | `apply`、`cond-and-or-case`: `RecursionError` |

`kind: observe` の12件のうち、`ops` の6件はどれも `sucheme: <file>: <説明>` の形で終了コード1を返す。`error:` の前置きも、行と桁もない(`cli-contract.md` の形と違う)。読み取りの誤りは `('Unterminated list', 5, 1)` のように、Python のタプルの形で出る。`numeric/sqrt-exactness` は `ValueError` で止まる。

### 欠けている識別子(ライブラリごと)

| ライブラリ | 合格 / 全体 | 欠けているもの |
| --- | --- | --- |
| base | 187 / 238 | bytevector の一式(`bytevector`、`bytevector-u8-ref`、`make-bytevector`、`utf8->string` など)、バイナリポート(`read-u8`、`write-u8`、`open-input-bytevector` など)、`define-values`、`let-values`、`let*-values`、`cond-expand`、`features`、`include`、`include-ci`、`syntax-error`、`error-object?` とその仲間、`file-error?`、`read-error?`、`exact-integer?`、`exact-integer-sqrt`、`rationalize`、`string-map`、`string-for-each`、`string-copy!`、`string->vector`、`vector->string`、`vector-copy!`、`make-list`、`read-string`、`write-string`、`flush-output-port`、`input-port-open?`、`output-port-open?`、`textual-port?`、`binary-port?` |
| case-lambda | 0 / 1 | `case-lambda` |
| char | 21 / 22 | `digit-value` |
| complex | 6 / 6 | なし(識別子はあるが、中身は下の「数値塔」) |
| cxr | 24 / 24 | なし |
| eval | 1 / 2 | `environment` |
| file | 6 / 10 | `delete-file`、`file-exists?`、`open-binary-input-file`、`open-binary-output-file` |
| inexact | 9 / 12 | `finite?`、`infinite?`、`nan?` |
| lazy | 4 / 5 | `delay-force` は特殊形式としてあるが、`(force (delay-force (delay 1)))` が 1 でなく約束(promise)そのものを返す(`_Promise.force` が、遅延でない約束を辿らない。`sucheme/evaluator.py:546-560`) |
| load、read、repl | 各 1 / 1 | なし |
| process-context | 2 / 5 | `emergency-exit`、`get-environment-variable`、`get-environment-variables` |
| r5rs | 221 / 222 | `rationalize` |
| time | 0 / 3 | `current-second`、`current-jiffy`、`jiffies-per-second` |
| write | 2 / 4 | `write-shared`、`write-simple` |

### 準拠テスト(r7rs)の節ごとの状態

| 節 | 判定 | 合格 / 落ち / 誤り | 最初の誤り、または主な原因 |
| --- | --- | --- | --- |
| 4.1 Primitive expression types | pass | 27 / 0 / 0 | |
| 4.2 Derived expression types | incomplete | 17 / 0 / 2 | `case` の `=>` が誤り。最後は `let*-values` が未束縛で止まる |
| 4.3 Macros | incomplete | 1 / 1 / 1 | `let-syntax` の参照の透明性で不一致。`letrec-syntax` の `my-or` の例が誤りになり、最後は `Ellipsis with no pattern variables` で止まる |
| 5 Program structure | fail | 9 / 0 / 6 | `define-values` が未束縛 |
| 6.1 Equivalence Predicates | pass | 25 / 0 / 0 | |
| 6.2 Numbers | incomplete | 85 / 2 / 19 | `exact-integer?`、`finite?`、`nan?` などが未束縛。`(real? -2.5+0.0i)` が偽。`-3/2-i` を数として読めず、未束縛の変数として止まる |
| 6.3 Booleans | pass | 18 / 0 / 0 | |
| 6.4 Lists | fail | 59 / 0 / 6 | `make-list` が未束縛。`member` と `assoc` の3引数が `TypeError`。`list-copy` が真正でないリストで誤り |
| 6.5 Symbols | pass | 17 / 0 / 0 | |
| 6.6 Characters | fail | 71 / 1 / 7 | `digit-value` が未束縛。`(char-whitespace? #\ )` が不一致 |
| 6.7 Strings | fail | 121 / 0 / 9 | `string-fill!` の範囲の引数と `string-copy!` がない |
| 6.8 Vectors | fail | 25 / 0 / 18 | `string->vector`、`vector->string`、`vector-copy!`、`vector-fill!` の範囲の引数がない |
| 6.9 Bytevectors | incomplete | 0 / 0 / 0 | リーダが `#u8` を読めず `LexerError`(ホストの例外)で止まる |
| 6.10 Control Features | fail | 27 / 0 / 7 | `string-map`、`string-for-each`、`exact-integer-sqrt` がない。`dynamic-wind` と継続の再入の例が誤り |
| 6.11 Exceptions | incomplete | 6 / 3 / 8 | `raise-continuable` の値がハンドラから戻らない。誤りのオブジェクトの手続きがない。最後は `("should be a number")` で止まる |
| 6.12 Environments and evaluation | fail | 1 / 0 / 3 | `environment` が未束縛 |
| 6.13 Input and output | incomplete | 0 / 0 / 0 | `#u8` で `LexerError` |
| 6.14 System interface | incomplete | 0 / 0 / 1 | `get-environment-variables` が未束縛 |

### ベンチマーク

`bench` を `--no-prelude`、既定の5回の繰り返しで1回だけ測った(中央値、秒)。出力の正しさの判定も含む。基準値として、フェイズ0で CI の環境で測り直して記録する。

| プログラム | 出力 | 中央値(秒) | 5回の幅(秒) |
| --- | --- | --- | --- |
| `startup`(1を表示) | 正しい | 0.064 | 0.062〜0.069 |
| `tak`(tak 18 12 6) | 正しい | 1.136 | 1.012〜1.235 |
| `fib`(fib 25) | 正しい | 4.215 | 3.948〜4.603 |
| `string`(10万字の生成と走査) | 正しい | 5.446 | 4.942〜5.874 |
| `list`(1万要素の map・filter・合計を20回) | 正しい | 11.797 | 11.349〜13.111 |
| `sieve`(20万までの篩) | 正しい | 12.963 | 12.400〜13.316 |
| `loop`(100万回の末尾再帰) | 正しい | 20.772 | 18.015〜27.021 |

測定中に、同じ機械で別の検証のプロセスも走っていたため、値には揺れがある(特に `loop`)。実行スクリプトは `--no-prelude` の結果を常に `NOT MET` と表示するが、7本すべての出力が正しかった。

## 3. 構造

| パス | 行数 | 役割 |
| --- | --- | --- |
| `sucheme/types.py` | 591 | 値の型(`Symbol`、`Boolean`、`Char`、`Pair`、`Vector`、`SchemeString`、手続き、`Port`)、`TailCall` と `TailApply`、`ContinuationException`、`Values`、印字(`scheme_repr`、`scheme_display`)、誤りの例外の階層 |
| `sucheme/lexer.py` | 418 | 字句解析。ソースの全体を字句の列にする。数の解析(`_parse_number`)もここ |
| `sucheme/parser.py` | 193 | 再帰下降の構文解析。字句の位置は、データに写さずに捨てる |
| `sucheme/environment.py` | 94 | 名前(文字列)から値への辞書の連鎖 |
| `sucheme/evaluator.py` | 1060 | 木を辿る評価器とトランポリン、特殊形式、`syntax-rules`、`call/cc`、`dynamic-wind` |
| `sucheme/primitives.py` | 2309 | 組み込みの手続き(1つの関数 `_build_primitives` の中に、入れ子の関数として並ぶ) |
| `sucheme/interpreter.py` | 451 | `Interpreter` クラス。Scheme で書いた標準の定義(`_STDLIB_SCM`)の読み込み、`eval`、`load`、`apply` の差し替え |
| `sucheme/cli.py` | 192 | argparse による CLI |
| `sucheme/repl.py` | 276 | REPL(prompt_toolkit か readline) |
| `sucheme/web/app.py` | 379 | Flask の Web UI |
| `tests/` | 1332 | pytest のテスト4ファイルと `__init__.py` |
| `samples/` | 109 ファイル | 例のプログラム(`basic/`、`intermediate/`、`advanced/`)。109本すべてが終了コード0で走ることを確かめた |

処理の流れ: ソースの文字列 → `tokenize`(全体を字句の列に)→ `Parser.parse_all`(データの列に)→ 最上位の式ごとに `eval_expr` → 結果。展開器はなく、マクロは評価の途中で、呼び出されるたびに展開される。印字は Python の `print()` で `sys.stdout` に直接書く。

```mermaid
flowchart LR
    SRC[ソースの文字列] --> LEX[lexer.tokenize]
    LEX --> PAR[parser.Parser]
    PAR --> EV[evaluator.eval_expr]
    EV -->|特殊形式を名前で判定| SF[_eval_if など]
    EV -->|マクロなら展開して評価し直す| MAC[SyntaxRules.transform]
    EV --> PRIM[primitives の手続き]
    PRIM -->|手続きを呼ぶとき| EV
    PRIM --> OUT[print で sys.stdout へ]
```

処理系の全体で共有する状態が、モジュールの大域にある。`Interpreter` を2つ作っても、これらは共有される。

- `sucheme/evaluator.py:49` の `sys.setrecursionlimit(10000)`(モジュールを読み込んだ時点で、プロセス全体の値を変える)
- `sucheme/evaluator.py:52` の継続の通し番号と、`:62` の `_wind_stack`
- `sucheme/types.py:96` のシンボルの表(強い参照の辞書)と、`Char` の `_cache`
- 出力先としての `sys.stdout`(`with-output-to-port` は `sys.stdout` を差し替える。`sucheme/interpreter.py:352-361`)

## 4. 目標水準の項目ごとの状態

### 4.1 評価器と末尾呼び出し

いまの実現: ホストの再帰で木を辿る評価器に、トランポリンを足したもの(`docs/adr/0002-tco-trampoline.md`)。

```python
# sucheme/evaluator.py:65-79
def eval_expr(expr: Any, env: Environment) -> Any:
    """Evaluate an expression with TCO via trampoline."""
    while True:
        result = _eval_one(expr, env)
        if isinstance(result, TailCall):
            expr = result.expr
            env = result.env
        elif isinstance(result, TailApply):
            proc = result.proc
            args = result.args
            if isinstance(proc, LambdaProcedure):
                env = proc.env.extend(proc.params, args)
                # Evaluate body in sequence, tail-call last
                for body_expr in proc.body[:-1]:
                    eval_expr(body_expr, env)
```

末尾でない部分式(引数、`if` の条件、列の途中)は、すべて `eval_expr` の再帰で評価する。特殊形式は、`_eval_one` の中で、先頭のシンボルの名前を文字列で比べて決める(`sucheme/evaluator.py:119-211`)。マクロの探索より先に判定するので、`if`、`define`、`quote` などを局所変数の名前に使えない。

末尾呼び出しの状態(確かめた。10万回か100万回の反復):

| 位置 | 状態 |
| --- | --- |
| `if`、`cond`(`=>` を含む)、`when`、`unless`、`case`、`do`、名前付き `let`、`let` の本体、`call-with-values` の消費側 | 空間を増やさない |
| `and`、`or` の最後の式 | 末尾でない。`_eval_and` と `_eval_or` が最後の式も `eval_expr` で評価する(`sucheme/evaluator.py:299-324`)。10万回で `RecursionError` |
| `apply` | 末尾でない。`apply` の手続き(実際に効くのは `sucheme/interpreter.py:397-411` の差し替え)が `_apply_proc` を通して評価器を入れ子に起動する |
| `call/cc` の第1引数 | 末尾でない。`_apply` を `try` の中で呼ぶ(`sucheme/evaluator.py:1025-1032`)。10万回で `RecursionError` |
| `eval` | 末尾でない。`Interpreter.eval_expr` を入れ子に呼ぶ。10万回で `RecursionError` |
| `delay-force` | 連鎖を辿るループはあるが、`force` の中で `eval_expr` を入れ子に起動するので、10万段で `RecursionError`(`r7rs/delay-force`) |

深い再帰: `sys.setrecursionlimit(10000)` のもとで、`(define (count n) (if (= n 0) 0 (+ 1 (count (- n 1)))))` が通る最大の深さは 4988 段だった(二分探索で確かめた)。Scheme の1段に、Python の2段ほどを使う。上限を超えると、`RecursionError` が Python のスタックトレースとともに出て、終了コード1で終わる。

`call-with-values` と `values` は、特殊形式(`sucheme/evaluator.py:196-208`)と手続き(`sucheme/primitives.py:1779-1790`)の両方がある。名前で呼んだときは特殊形式、`apply` などで値として渡したときは手続き、と経路が分かれる。

歩数で区切る評価、中断、再開はない。

使える部品: 特殊形式ごとの関数(`_eval_let`、`_eval_do`、`_eval_define_record_type` など)は、構文の検査と束縛の作り方の参考になる。評価器そのものは、継続と深い再帰の要求を満たせない(5章と7章)。

### 4.2 継続と `dynamic-wind`

`call/cc` は、Python の例外で脱出するだけの継続である。

```python
# sucheme/evaluator.py:1015-1032
        def continuation(*args: Any) -> Any:
            ...
            raise ContinuationException(cont_id, [val])

        cont = ContinuationProcedure(continuation)
        try:
            return _apply(proc, [cont])
        except ContinuationException as e:
            if e.cont_id == cont_id:
                ...
            raise
```

- 再入できない。`call/cc` から戻ったあとで継続を呼ぶと、捕まえる `try` がもうないので、`ContinuationException` が CLI まで漏れ、Python のスタックトレースを出して終了コード1で終わる(確かめた)。
- `ContinuationException` は `Exception` の子である(`sucheme/types.py:522`)。`with-exception-handler` は `except Exception` で捕まえる(`sucheme/primitives.py:1600`)ので、`with-exception-handler` の内側から外の継続で脱出すると、脱出の代わりにハンドラが呼ばれる。`(call/cc (lambda (k) (with-exception-handler (lambda (e) 'handler) (lambda () (k 'escaped)))))` は `handler` を返した(確かめた。正しくは `escaped`)。
- `dynamic-wind`(`sucheme/evaluator.py:1041-1058`)は、Python の `try` で `after` を呼ぶ。脱出では `after` が呼ばれるが、再入では `before` が呼ばれない(再入そのものができない)。`_wind_stack` は積むだけで、どこからも読まれない。
- `exit` は `SystemExit` を投げる(`sucheme/primitives.py:1635-1637`)。`SystemExit` は `Exception` の子でないため、`dynamic-wind` の `except` を素通りし、`after` が呼ばれない。`(dynamic-wind (lambda () (display "in ")) (lambda () (exit 3)) (lambda () (display "out")))` は `in ` だけを書いて終了コード3で終わった(確かめた)。

使える部品: なし。継続は評価器の形と一体で作り直す(7章)。

### 4.3 例外

`raise` は、投げた値を文字列にして Python の例外に包む。値そのものは失われる。

```python
# sucheme/primitives.py:1595-1609
    def with_exception_handler(handler: Any, thunk: Any) -> Any:
        try:
            return _apply_proc(thunk, [])
        except SchemeError as e:
            return _apply_proc(handler, [SchemeString(str(e))])
        except Exception as e:
            return _apply_proc(handler, [SchemeString(str(e))])

    @prim("raise")
    def scheme_raise(obj: Any) -> Any:
        raise SchemeRuntimeError(scheme_display(obj))

    @prim("raise-continuable")
    def raise_continuable(obj: Any) -> Any:
        raise SchemeRuntimeError(scheme_display(obj))
```

基準に足りないこと(どれも確かめた):

- ハンドラは、`raise` を呼んだ動的環境でなく、`with-exception-handler` の外で呼ばれ、その戻り値が `with-exception-handler` の値になる。`(with-exception-handler (lambda (e) 0) (lambda () (+ 1 (raise 'x))))` は誤りにならず、ハンドラは文字列 `"x"` を受け取る。R7RS 6.11 では、`raise` のハンドラが戻ったら二次の例外になり、`raise-continuable` ならハンドラの値が `raise-continuable` の値になる(`r7rs/raise-continuable` は 43 でなく 42 を出す)。
- `guard` は Scheme で書いたマクロ(`sucheme/interpreter.py:171-186`)で、`e` には文字列が入る。`(guard (e ((symbol? e) ...)) (raise 'boom))` は節に当たらず、捕まえられない誤り `boom` で止まる。
- 誤りのオブジェクト(`error-object?`、`error-object-message`、`error-object-irritants`)、`file-error?`、`read-error?` がない。`error` は、メッセージと irritants を1つの文字列につないだ `SchemeRuntimeError` を投げる(`sucheme/primitives.py:1612-1617`)。
- 組み込みの手続きの中で、ホストの例外がそのまま漏れる。確かめたもの: `(sqrt -4)` と `(log 0)` で `ValueError`、`(char-upcase #\ß)` で `AssertionError`(`sucheme/types.py:231` の `assert len(c) == 1`)、`(exit #t)` で `TypeError`、`(assoc 2.0 alist =)` で `TypeError`、`(make-parameter 10 (lambda (x) (* x 2)))` で `NotImplementedError`、深い再帰で `RecursionError`、`(integer->char 55296)` を書くと `UnicodeEncodeError`。CLI は `SchemeError` だけを捕まえる(`sucheme/cli.py:167`)ので、これらは Python のスタックトレースになる。一方、`with-exception-handler` の `except Exception` は、これらをすべて文字列にしてハンドラに渡す。
- 読み取りの誤り `LexerError` は `SchemeError` の子でない(`sucheme/lexer.py:50`)ので、CLI で Python のスタックトレースになる(r7rs の 6.9、6.13 節の止まり方)。

使える部品: `SchemeError` の階層(`sucheme/types.py:16-41`)は、誤りの種類の閉じた集合の出発点になる。

### 4.4 値の表現

- 数は Python の `int`、`fractions.Fraction`、`float`、`complex` をそのまま使う。真偽は自前の `Boolean` の2つの値で、Python の `bool` は使わない。空リストは `NIL`、未規定の値は `VOID`。
- 手続きは `PrimitiveProcedure`(Python の関数を包む)、`LambdaProcedure`、`ContinuationProcedure`、`MacroProcedure` の4つ。基底の `Procedure.__call__` は `NotImplementedError` を投げる(`sucheme/types.py:412-413`)。`LambdaProcedure` は Python から呼べないので、Python の側で Scheme の手続きを呼ぶ箇所(`make-parameter` の変換手続きなど)が壊れる。
- 評価器は、Python の呼び出しができるものなら何でも手続きとして呼ぶ(`sucheme/evaluator.py:86-87`)。`command-line` は Python の `lambda` のまま束縛されている(`sucheme/cli.py:123`)。値の種類は閉じた集合になっていない。
- `define-record-type` は、定義のたびに Python のクラスを作る(`sucheme/evaluator.py:645-656`)。
- eof オブジェクトは、シンボル `eof-object` である(`sucheme/primitives.py:1470-1472`)。`(eof-object? 'eof-object)` が真になる。
- 多値は `Values` の値として流れる。`(write (floor/ 7 2))` は `3 1` と書く(多値が1つの値として扱われている)。
- リテラルの定数を変更できる。`(define l '(1 2)) (set-car! l 9)` と、文字列のリテラルへの `string-set!` が、どちらも誤りにならない(確かめた)。
- 印字: `display` は、リストやベクタの中の文字列と文字を `write` の形で書く(`scheme_display` が外側の型しか見ない。`sucheme/types.py:583-591`)。`write` に循環の検出はなく、`car` の向きは再帰で辿る(`sucheme/types.py:291-301`)。

### 4.5 数値塔

使える部品: Python の `int` は上限がなく、`Fraction` は正確な有理数である。整数の演算は黙って桁あふれしない(`(expt 2 100)` を確かめた)。正確な数と不正確な数の混ざった `=` は、Python の比較が正確な値で行うので、`(= 9007199254740993 9007199254740992.0)` は `#f` になる(確かめた)。`(- 0.0)` は `-0.0`、`(expt 0.0 0)` は `1.0`。

基準に足りないこと(どれも確かめた):

- `exact` と `inexact->exact` が、最も近い有理数でなく `limit_denominator(10**15)` で丸めた値を返し、正規化もしない(`sucheme/types.py:210`)。`(exact 0.1)` が `1/10`、`(exact 2.0)` が `2/1`。リーダの `#e` も同じ(`sucheme/lexer.py:401`)。
- `floor/`、`floor-quotient`、`truncate/` などが、`float` に変換して割る(`sucheme/primitives.py:499-527`)。`(floor/ (expt 10 20) 3)` が `33333333333333331968 4096` になる。
- 不正確な0で割ると誤りにする(`(/ 1.0 0.0)` が `/: division by zero`)。IEEE 754 に従っていない。
- `(number->string -255 16)` が `"xff"`(`hex(x)[2:]` で符号を切り落とす。`sucheme/primitives.py:584`)。基数10以外の有理数と浮動小数点数は、基数を無視する。
- `(eqv? 0.0 -0.0)` が `#t`、`(equal? 2 2.0)` が `#t`(`_equal` が数を `==` で比べる。`sucheme/primitives.py:111-112`)。
- 数の読み取りが、Python の `int(rest, radix)` をそのまま使う(`sucheme/lexer.py:376`)。`1_000` が数 1000 として読まれ、`(string->number "1_0")` が 10 になる。`inf.0` と `nan.0` も符号なしで数として読む(`sucheme/lexer.py:345-350`)。複素数の読み取りは浮動小数点の部分だけで、`-3/2-i` を読めない。
- `(sqrt -4)` と `(log 0)` が `ValueError`。`exact-integer?`、`exact-integer-sqrt`、`nan?`、`finite?`、`infinite?`、`rationalize` がない。
- 4300桁を超える整数を印字できない。`(display (expt 10 5000))` が `ValueError: Exceeds the limit (4300 digits) for integer string conversion` で止まる(下の7章の「注意すべき特性」)。
- 複素数は Python の `complex`(両方の部分が倍精度)で、正確な複素数はない。`(real? -2.5+0.0i)` が偽になる。

### 4.6 文字列と Unicode

使える部品: Python の `str` はコードポイントの列で、添字は定数時間である。`(string-length "𝔸a")` は 2、`(char->integer (string-ref "𝔸" 0))` は 120120(確かめた。`𝔸` は U+1D538)。`str.upper()`、`str.lower()`、`str.casefold()` は Unicode の完全な写像を持つ(`(string-upcase "straße")` が `"STRASSE"`)。

基準に足りないこと:

- `SchemeString` は変更できない `str` を包むだけで、`string-set!` は文字列の全体を作り直す(`sucheme/primitives.py:1000-1002`)。長さ n の文字列の全体を `string-set!` で書き換えるループは n の2乗の時間になる。1万字で1.0秒、2万字で2.9秒、4万字で11.7秒だった(同じ形の `string-ref` のループは 0.3、0.5、0.9 秒)。
- `char-upcase` などが Python の文字列の写像をそのまま使い、結果が2文字になると `Char` の `assert` で落ちる(`ß`)。文字の単純な写像になっていない。`char-foldcase` は `lower()` である。
- `string-ci=?` が畳み込みで比べない(`(string-ci=? "Straße" "STRASSE")` が `#f`)。`digit-value` がない。
- 文字の名前: `alarm` がない(`sucheme/lexer.py:57-70`)。`(write #\x7)` は名前を使わずに生の文字を書く。プリンタは `\x0b`(垂直タブ)を `#\altmode` と書き(`sucheme/types.py:250`)、リーダは `altmode` を `\x1b` と読むので、往復しない。
- `integer->char`、`#\x`、文字列の `\x;` がサロゲートの範囲を断らない。書き出すときに `UnicodeEncodeError` になる。
- `|...|` の識別子、`#!fold-case`、`#!no-fold-case` を読めない。`string->symbol` で作った空白を含むシンボルを、縦棒なしで書く。

### 4.7 マクロと衛生性

`syntax-rules` の展開は、テンプレートのシンボルをそのまま挿入する。改名も印もない。

```python
# sucheme/evaluator.py:931-940
def _expand_template(template: Any, bindings: dict, env: Environment) -> Any:
    """Expand a syntax-rules template with bindings."""
    if isinstance(template, Symbol):
        if template.name in bindings:
            val = bindings[template.name]
            ...
            return val
        return template
```

- 衛生的でない。`swap!` の一時変数が利用者の `tmp` を捕まえる。標準の `parameterize`(`sucheme/interpreter.py:158-169`)が導入する `old`、`params`、`vals` が、本体から見える。`(define params 5)` のあとの `(parameterize ((p 2)) params)` は、5 でなく、パラメータのリストを返した(確かめた)。
- リテラルの照合は名前の一致だけで決める(`sucheme/evaluator.py:802-804`)。
- 特殊形式が名前で予約されているので、Scheme で書いた標準のマクロのうち、`and`、`or`、`cond`、`when`、`unless`、`let`、`let*`、`letrec`、`letrec*`、`do`、`delay`、`delay-force`、`receive` の定義(`sucheme/interpreter.py:50-192`)は、評価器の特殊形式に隠されて使われない。実際に効くマクロは `case`、`guard`、`parameterize`、`fluid-let` である。
- `case` のマクロは、鍵の式を節ごとに評価し直す。`(case (begin (display "k") 1) ((2) 'a) ((3) 'b) (else 'c))` は `kkc` を書いた(確かめた)。`=>` の節もない。
- ベクタのパターン、独自の省略記号、`(... ...)` による退避がない。
- 展開の結果を保存せず、呼び出しのたびに展開する(`sucheme/evaluator.py:213-227`)。ループの中のマクロは、反復のたびに展開される。
- マクロの照合、テンプレートの展開、パターン変数の収集は、どれもホストの再帰である。

使える部品: 省略記号の後ろに固定のパターンが続く照合(`_pattern_list_len`、`sucheme/evaluator.py:897-907`)は動く(`macro/tail-pattern` は合格)。改名による衛生の展開器は、新しく作る。

### 4.8 ライブラリと import

`import`、`define-library`、`cond-expand`、`features`、`include` がない。大域の環境は処理系に1つで、組み込みの手続きと標準の定義は、すべて同じ辞書に入る(354の束縛。うちマクロ17)。R7RS にない拡張(`filter`、`reduce`、`format`、ハッシュ表、`string-split`、`factorial`、`pi` など)も同じ環境にあり、利用者の定義と衝突しうる。`scheme-report-environment` は大域の環境の写しを返す(`sucheme/interpreter.py:369-379`)。`environment` はない。

### 4.9 ポートと入出力

- `Port` は Python のファイルのオブジェクトを包む(`sucheme/types.py:474-493`)。`current-output-port` は呼ぶたびに `sys.stdout` を包む新しい `Port` を返し(`sucheme/primitives.py:1522-1523`)、パラメータではない。
- `display` などは、ポートがないとき `print()` で書く。表示の層への出力の差し替えは、`sys.stdout` の差し替えか、Web UI のように手続きの束縛を上書きして行っている(`sucheme/web/app.py:252-314`)。
- `read` は1行を読んで解析する(`sucheme/primitives.py:1417-1429`)。複数行にまたがるデータを読めない。`peek-char` は常に eof を返す(`:1448-1450`)。`char-ready?` は常に真。
- バイナリポートと bytevector がない。リーダが `#u8(` を読めない。
- 標準出力の明示の書き出し(flush)がない。標準エラーへ書く前の書き出しの順序は、Python の終了時の書き出しの順に任されている。
- 利用者のファイルを開けないとき、`FileNotFoundError` が CLI の `except FileNotFoundError` に捕まり、プログラムのファイルを開けなかったかのように `sucheme: cannot open file 'prog.scm'` と書く(`sucheme/cli.py:162-164`。`(open-input-file "nope.txt")` で確かめた)。`file-error?` はない。
- ファイルのパスの検査はない(`open(s, ...)` に、そのまま渡す)。

### 4.10 誤りの位置

字句(`Token`)は行と桁を持つが、`Parser` はデータを作るときに捨てる。実行時の誤りに位置を付ける手段がない。誤りの書き方は `sucheme: <file>: <説明>` で、`error:` の前置きも行と桁もない(`sucheme/cli.py:167-168`)。

### 4.11 資源の上限と深い再帰

- 深い再帰の上限は、プロセス全体の `sys.setrecursionlimit(10000)` で決まり、実際には約5000段である。超えると `RecursionError` のスタックトレースで終わる(終了コード1)。
- リーダ(`Parser._parse_expr`)、プリンタ(`_pair_repr` の `car` の向き)、`equal?`(`car` と `cdr` の両方)、`list-copy`(Scheme の非末尾の再帰。`sucheme/interpreter.py:215-218`)、`list-head`、マクロの照合と展開が、ホストの再帰である。確かめたもの: 長さ10万のリストの `equal?`、長さ10万のリストの `list-copy`、深さ2万の入れ子のリストの `write` が、どれも `RecursionError`。
- 歩数の上限、ヒープの上限はない。循環するリストの `write` は止まらず、受け入れテストのメモリの上限(2 GiB)で殺された。

### 4.12 循環するデータ

`write` も `equal?` も循環を検出しない。循環する2つのリストの `equal?` は `RecursionError`、`write` はメモリを使い果たす(確かめた)。`write-shared`、`write-simple` はない。

### 4.13 表示に依存しない入口(セッションに当たるもの)

いちばん近いのは `Interpreter`(`sucheme/interpreter.py:316-451`)である。`eval_string` は結果の値のリストを返すが、次の点でセッションの要件に足りない。

- プログラムの出力は `print()` で `sys.stdout` に書かれ、戻り値に入らない。
- 誤りは Python の例外として投げられ、位置を持たない。
- 継続行の判定は REPL の側の括弧の数え上げ(`sucheme/repl.py:64-88`)である。`;` を見ると、それより後ろを(次の行も含めて)数えない。文字 `#\(` を開き括弧として数える。どちらも、入力が閉じても継続行を待ち続ける。`(define x ; c` と ` 1)` の2行、`(display #\()` の1行で、以後の入力がすべて継続行になることを確かめた。
- 歩数での区切り、中断、入力待ちがない。
- REPL と Web UI は、`Interpreter` を通さずに `eval_expr` を直接呼ぶか(`sucheme/repl.py:225-243`)、手続きの束縛を上書きして出力を集める(`sucheme/web/app.py`)。入口が3つに分かれている。
- 大域の状態(3章)のため、同じプロセスの中で独立したセッションを2つ持てない。

使える部品: `Interpreter` という名前の入口と、`eval_string` が結果の値を返す形は、セッションの最初の形の出発点になる。

### 4.14 CLI の約束

`sucheme/cli.py` は argparse で作られている。`cli-contract.md` の項目ごとの状態(確かめた):

| 項目 | いまの振る舞い | 約束 |
| --- | --- | --- |
| `sucheme <file>` の正常終了 | 終了コード0 | 同じ |
| 捕まえられない誤り | `sucheme: <file>: <説明>` を標準エラーに、終了コード1。ホストの例外ならスタックトレース | `error: <file>:<line>:<column>: <説明>`、終了コード1、スタックトレースなし |
| `exit` | `(exit 3)` は3。`(exit #t)`、`(exit #f)` は `TypeError` で1。`after` を呼ばない | `#t` は0、`#f` は1、`after` を呼ぶ |
| `emergency-exit` | ない | `after` を呼ばずに止める |
| ファイルを開けない | `sucheme: cannot open file 'x.scm'`、終了コード1 | `cannot read <file>: <理由>`、66 |
| 標準出力に書けない | 扱いなし | 74 |
| 引数なし | REPL。端末でないときも、あいさつ、プロンプト `sucheme> `、入力の写し、`Bye!` を標準出力に書く。prompt_toolkit が標準エラーに `Warning: Input is not a terminal` を出す。誤りは標準エラーに `Error: ` で始めて書く | プロンプトは `> `、誤りは `error: `、あいさつなし |
| `--version` | `sucheme 0.1.0`、0。`-v` も同じ | 同じ(`-v` は約束の外) |
| `--help`、`-h` | 使い方を書いて0 | 同じ |
| 知らないオプション | argparse の誤りで終了コード2 | その名前を書いて64 |
| `(command-line)` | `()`。プログラムの名前を含まない | `("prog.scm" "a" "b")` |
| 約束の外のオプション | `-e`、`-l`、`-i`、`--no-stdlib`、`--debug`、`-q`、`--r5rs`、`--batch` がある | 残すかは計画で決める |

### 4.15 テスト

pytest のテストが242件ある(`tests/test_evaluator.py` 140、`test_r5rs.py` 43、`test_lexer.py` 32、`test_parser.py` 27)。すべて合格し、カバレッジは58%だった(確かめた)。どれも Python の単体テストで、`Interpreter` に Scheme の文字列を渡して戻り値を Python の値で比べる形である。Scheme の振る舞いのテスト(期待する出力つきの `.scm`)はない。`samples/` は CI で3本だけ走らせ、出力は見ない。規模のテスト(100万回の末尾呼び出し、深い再帰)はない。テストは、いまの不具合のいくつかを正しいものとして固定している可能性がある(例: 例外の値が文字列であること)。作り直しの前に、どのテストが目標水準と食い違うかを洗い出す。

### 4.16 Web の実行環境(`web-runtime.md`)

| 項目 | いまの状態 | 根拠 |
| --- | --- | --- |
| 手段 | ブラウザの中で評価する形は無い。いまの Web UI は Flask のサーバで評価する。この形は目標の基準を満たさない | `sucheme/web/app.py:15`、`322-323` |
| 依存 | `flask` と `prompt_toolkit` が実行時の依存。処理系の本体は標準ライブラリだけで動く(1章) | `pyproject.toml:26-27` |
| 深さ | ホストの再帰に頼る評価器で、再帰の上限を上げている。目標の評価器(ホストのスタックに頼らない)では問題にならない | `sucheme/evaluator.py:49` |

手段は、CPython を WASM にした外部の実行環境(Pyodide。npm の `pyodide`)の上で、処理系の本体をそのまま動かす形になる。Pyodide は Web 版だけの依存にし、Web 用のディレクトリの `package.json` とロックファイルに置く。`pyproject.toml` と `uv.lock` には入れない。Flask と prompt_toolkit は Web 版には要らないので、Web 版は処理系の本体のソースだけを Pyodide の中に読み込む(パッケージの依存の解決を通さない)。計画で、次を確かめる。

- Pyodide が含む CPython の版が、`requires-python = ">=3.10"`(`pyproject.toml:11`)と、処理系の本体が使う標準ライブラリに合うか。
- Pyodide を Worker の中で動かす方法と、評価の契約の操作(開始、進める、中断、入力)を、Pyodide のホストの API の上にどう作るか。公式の文書で確かめる。
- 配布物の圧縮後の大きさと、最初の読み込みの時間。

### 4.17 利用者向けの文書(`manual.md`)

| 部 | いまの状態 |
| --- | --- |
| チュートリアル | `docs/tutorial/README.md`(373 行)の1ページ。例に期待する出力が無く、検査されていない |
| ユーザーガイド | 無い。`README.md` と `docs/onboarding.md` に使い方がある |
| リファレンス | 無い。準拠の状況は `docs/r5rs-compliance.md` にある(R5RS か R7RS の項目の一覧で、ライブラリごとの索引ではない) |
| プログラム集 | `samples/` に 109 本の `.scm`。期待する出力のファイルは無い。CI は 3 本を走らせるが、出力を比べない(`.github/workflows/ci.yml:90-94`) |

使える部品: いまのチュートリアルとプログラムは、新しい文書の下書きになる。ただし、例の期待する出力は、目標の水準の処理系の出力で書き直し、検査のスクリプト(`doccheck/`)で確かめてから入れる。いまの文書の扱い(移す、残す、消す)は、フェイズ0の計画で決める。

## 5. 堅牢さと正しさの具体的な欠陥

4章に書いたもののうち、計画で優先度を決めるときに効くものを、帰結の重さの順にまとめる。

| 欠陥 | 確かめた入力と結果 | 場所 |
| --- | --- | --- |
| 深い再帰が約5000段で落ちる | `count` の5000段で `RecursionError` | `sucheme/evaluator.py:49` |
| ホストの例外が利用者に漏れる | `sqrt`、`log`、`char-upcase`、`exit`、`assoc`、`make-parameter` など(4.3) | 各手続き、`sucheme/cli.py:167` |
| 継続の脱出が `with-exception-handler` に横取りされる | 4.2 の例で `handler` | `sucheme/types.py:522`、`sucheme/primitives.py:1600` |
| 誤った数の結果 | `floor/` の大きな整数、`(exact 0.1)`、`(number->string -255 16)`、`(eqv? 0.0 -0.0)`、`(equal? 2 2.0)` | 4.5 |
| 4300桁を超える整数の印字で止まる | `(display (expt 10 5000))` | Python の整数の文字列化の上限 |
| `string-set!` が文字列の長さに比例する | 4万字の書き換えで11.7秒 | `sucheme/primitives.py:1000-1002` |
| マクロの展開が呼び出しのたびに走る | コードから(測っていない) | `sucheme/evaluator.py:213-227` |
| `case` が鍵を何度も評価する | `kkc` | `sucheme/interpreter.py:87-98` |
| 非衛生のマクロが標準の構文に使われている | `parameterize` が `params` を捕まえる | `sucheme/interpreter.py:158-169` |
| 利用者のファイルの誤りを、プログラムのファイルの誤りと書く | `(open-input-file "nope.txt")` | `sucheme/cli.py:162-164` |
| 標準の定義の読み込みの誤りを握りつぶす | 誤りは警告を1行書くだけで、残りの定義を飛ばす | `sucheme/interpreter.py:415-423` |
| シンボルの表が強い参照の辞書で、縮まない | コードから | `sucheme/types.py:96` |

## 6. 開発の基盤の状態

| 項目 | 状態 |
| --- | --- |
| テスト | 242件、pytest。`uv run pytest` で走る(カバレッジつきで約15秒、`--no-cov` で約4秒) |
| CI | `.github/workflows/ci.yml` に `test`(3.10、3.11、3.12 の行列で `ruff check sucheme/` と pytest、3.12 でカバレッジを成果物と Codecov に送る)と `smoke-test`(`-e` の式2つ、`--version`、サンプル3本、Web UI の起動)。受け入れテストはない |
| リリース | `.github/workflows/release.yml`。`v*` のタグの push で、テスト、`uv build`、GitHub Release の作成。タグはまだない |
| リント | `ruff check sucheme/` は通る。`ruff check .` はテストの側で14件の指摘がある(確かめた)。CI は `sucheme/` だけを見る |
| フォーマット | 設定なし |
| 型チェック | なし |
| 版 | 0.1.0(2か所に重複) |
| ドキュメント | `README.md`(98行)、`CHANGELOG.md`(56行)、`docs/onboarding.md`、`docs/sow.md`、`docs/r5rs-compliance.md`、`docs/tutorial/README.md`、ADR 3件(`docs/adr/0001-use-python.md`、`0002-tco-trampoline.md`、`0003-architecture.md`)。すべて日本語 |
| 記述と実態の食い違い | `README.md` と `CHANGELOG.md` は「R5RS 完全準拠」「衛生的マクロ(`syntax-rules` 完全サポート)」と書くが、4.7 のとおり衛生的でない。`docs/r5rs-compliance.md` も、実装の状態を確かめ直す必要がある |
| 依存の更新 | Dependabot の PR(`dependabot/uv/...`)がマージされているが、`.github/dependabot.yml` はない(GitHub の設定で有効にされていると推測する)。cooldown はない |

CI の個別の問題(アクションのタグでの指定、`persist-credentials`、ロックファイルの扱いなど)は `ai-setup.md` の6章に書く。

## 7. 進め方への示唆

### (a) R7RS を直接の目標にして土台から積む

推奨: `phases.md` の前提どおり、R7RS を直接の目標にし、フェイズ1で評価器を作り直してから機能を積む。

理由:

- 落ちている項目の多くが、評価器の形に原因がある。再入できる継続、深い再帰(100万段)、`apply`・`call/cc`・`eval` の末尾呼び出し、`raise-continuable` が `raise` の地点に戻ること、`dynamic-wind` の再入、歩数での区切り、誤りの位置は、ホストの再帰と Python の例外による脱出の上では満たせない。いまの評価器の上で R5RS の範囲の精度を上げても、その仕事の大半は作り直しで捨てることになる。
- 衛生的なマクロ、ライブラリと import、リテラルの変更の禁止も、いまの構造(特殊形式の名前での予約、展開器がない、1つの大域の環境)には載らない。
- 逆に、数値の手続きの多く、文字列と文字の手続き、リストの手続きは、Python の標準の型の上に書かれていて、新しい評価器の組み込みの手続きとして移せる。作り直すのは中心(評価器、展開器、リーダ、プリンタ、値の型)であり、周辺の手続きは移植と修正で足りる。

### (b) 評価器を作り直すか、いまの構造を生かすか

決めるのはフェイズ1の計画である。選択肢:

| 案 | 中身 | pros | cons |
| --- | --- | --- | --- |
| A. 継続を明示的なデータにする機械に作り直す(推奨) | `architecture.md` 1章の推奨。読み取り → 展開 → 中間表現 → レジスタ機械の1歩を進める関数のループ。継続はヒープ上の不変のフレームの連結リスト | 継続の再入、深い再帰、全末尾位置、歩数での区切り、中断が同じ仕組みから出る。Python の再帰の上限に左右されない | 全面的な書き直し。1歩ごとの Python の関数呼び出しと割り当ての費用で、いまより遅くなる見込みが高い(測ってから判断する)。テストの多くを書き直す |
| B. いまの評価器に、再帰の上限の引き上げとスタックの大きいスレッドを足す | `sys.setrecursionlimit` を大きくし、`threading.stack_size` で大きなスタックのスレッドで評価する | 変更が小さい | 継続の再入、歩数での区切りを満たせない。下の「注意すべき特性」のとおり、C の再帰を通る経路では上限が別に効き、版によって振る舞いが変わる。メモリの使い方も大きい |
| C. 評価器を Python のジェネレータで書き、自前のスタックで駆動する | 評価の関数を `yield` で部分式を要求する形にし、ループが明示のスタックで回す | 深い再帰は満たせる。木を辿る形を残せる | ジェネレータは複製できないので、再入できる継続を作れない(`architecture.md` の「ホストの言語の機能で継続を作る」の注意)。結局 A の継続の表現が要る |

A を選んだ場合の速さの手当ての候補(どれも、ベンチマークで測ってから入れる): 展開と変数の解決を前処理で済ませ、1歩の分岐を減らす中間表現にする。値の型に `__slots__` を付ける。機械の状態をローカル変数に持って、属性の参照を減らす。

### (c) 生かすべき言語の強みと、注意すべき特性

このセッションからは docs.python.org に届かなかったため、Python の仕様は公式の文書で確かめられていない。以下は、手元の CPython 3.13.18 の docstring と、実際に走らせた結果で確かめたことであり、計画の段階で公式の文書(`sys`、`fractions`、`unicodedata`、`math` の各ページ、浮動小数点の章)で確かめ直す。

生かす強み:

- 多倍長整数: `int` は上限がない。数値塔の正確な整数は、自前で書かずに `int` を使う。固定長と多倍長の区別と正規化は要らない。
- 有理数: `fractions.Fraction` は正確な有理数で、`Fraction(0.1)` は浮動小数点の値を正確に有理数にする(`limit_denominator` を使わずに `Fraction(x)` を使えば、`exact` の誤りが直る。確かめた)。分母が1の正規化は自前で1か所にまとめる。
- 正確と不正確の混ざった比較: `int` と `float`、`Fraction` と `float` の比較は、正確な値で行われる(4.5 で確かめた)。
- 浮動小数点の印字: `repr(float)` は往復できる短い桁列を出す(`0.1`、`1e+21` を確かめた)。桁列だけを借り、小数点と指数の書き方を自前で決める(`architecture.md` 9章)。
- 文字列: `str` はコードポイントの列で、添字は定数時間、基本多言語面の外の文字も1文字である(確かめた)。変更できる文字列の表現は、計画で選ぶ(例: 変更されるまで `str` を持ち、最初の変更で文字のリストに切り替える。ADR に書く)。
- Unicode の表: `unicodedata` は、文字の属性(一般カテゴリ)と10進の数字の値を持つ。`str.upper()`、`lower()`、`casefold()` は完全な写像である。文字の単純な写像は、結果が1文字にならないときの扱いを決める必要がある(`ß` の例)。`unicodedata` が持つ Unicode の版は Python の版で決まる。
- パターンマッチと型: `match` 文(3.10 以降)と、`dataclass(slots=True)`、型ヒントで、値の種類と中間表現の節点を閉じた集合として書ける。網羅性の検査には、型チェッカ(mypy か pyright)の導入が要る。導入するなら依存の追加として ADR に書く。
- ごみの回収: CPython は参照の数え上げに加えて、循環するごみを回収する仕組み(`gc` モジュール)を持つ。`letrec` で作る自己参照のクロージャも回収される見込みである(長く走るループでの常駐メモリは、フェイズ7で測って確かめる)。

注意すべき特性:

- 再帰の上限: `sys.setrecursionlimit` の docstring は「C のスタックのあふれを防ぐための上限」と書く。手元の 3.13.18 では、上限を `10**8` に上げると、`count` の100万段が通った(31秒、最大常駐 1153 MB)。ところが、同じ深さを `apply` を通して再帰すると、20万段で `RecursionError` になった。Python から Python への呼び出しと、C の関数(呼び出しのスロットなど)を通る呼び出しで、効く上限が別であると推測する。版によって変わりうる。ホストの再帰に頼る設計は、上限を上げても経路によって落ちるので、選ばない。
- 整数の文字列化の上限: CPython は、10進などの2の冪でない基数で、4300桁を超える整数と文字列の変換を誤りにする(`sys.get_int_max_str_digits()` が 4300 を返すことと、`(display (expt 10 5000))` の `ValueError` を確かめた)。`sys.set_int_max_str_digits` で変えられる。上限を外すと、巨大な整数の変換に長い時間がかかりうるので、外すか、数の大きさを見積もって断るかを、`architecture.md` 9章(極端に大きな指数)と合わせて ADR で決める。リーダの `int(s)` も同じ上限を受ける。
- 数の解析: `int()` と `float()` は、`_` の区切り、前後の空白、`inf`、`nan` などを受け付ける(`int("1_000")` が 1000 になることを確かめた)。R7RS 7.1.1 の文法で字句を先に検査してから変換する。
- `math` の関数は、定義域の外で `ValueError` を投げる(`math.sqrt(-4)`、`math.log(0)`)。不正確な0での除算は `ZeroDivisionError` を投げる(IEEE 754 の無限大を返さない)。どれも Scheme の誤りか IEEE 754 の値に写す層を置く。
- 速さ: 1歩ごとの関数呼び出しと属性の参照の費用が大きい。機械の1歩を軽くする工夫と、ベンチマークによる確認を、評価器の設計に含める。
- `SystemExit` と `KeyboardInterrupt` は `Exception` の子でない(`BaseException` の子)。`exit` と中断を機械の外の例外で作ると、`after` を素通りする(4.2 で確かめた)。
- 標準出力: `print()` は `sys.stdout` のバッファに書く。パイプにつないだときの書き出しの時期は、`cli-contract.md` の順序の約束に合わせて明示に制御する。
- 対象の版: CI は 3.10 から 3.12 だが、手元は 3.13 である。どの版を対象にするか(`match`、型の構文、`sys.set_int_max_str_digits` の有無など)を、各版の保守期間を python.org の公式の情報で確かめてから決める。このセッションでは確かめていない。

## 8. フェイズ0で整えるべきこと(運用と CI)

- エージェント向けのファイル: `ai-setup.md` を参照する。
- 受け入れテストを CI に入れる。基準値を `--no-prelude` で取り、その基準値からの後退で判定する。基準に達していないことで CI を赤にしない。手順は `../common/process.md` の「5. 受け入れテストと CI」。
- 基準値の記録: 受け入れテストの3つの基準と、ベンチマークの中央値を、CI の環境で測って記録する(2章の値は手元の測定である)。
- CI の依存の入れ方を、ロックファイルどおりにする(`uv sync --frozen` か `--locked`)。いまは `uv sync --dev` で、ロックファイルが古ければ CI の中で解決し直す。
- 待ち期間: Dependabot の `cooldown` と、uv の `exclude-newer`(ビルドの依存の解決にも効く)を入れる。
- アクションの SHA での固定、`permissions` の最小化、`persist-credentials: false`。`release.yml` の `contents: write` をジョブに限る。
- Python の版の方針を決める(`.python-version` の要否、CI の行列、`requires-python`)。uv の版も固定する(`[tool.uv] required-version` と、CI の `setup-uv` の `version`)。
- 版の重複(`pyproject.toml` と `sucheme/__init__.py`)を1か所にまとめるかを決める。
- リントの範囲を `tests/` にも広げるか、フォーマッタ(`ruff format`)と型チェッカを入れるかを決める(入れるものは検証コマンドの表に足す)。
- 事実と違う記述(「R5RS 完全準拠」「衛生的マクロ」)を、README、CHANGELOG、`docs/r5rs-compliance.md` から直すか、目標水準への引き上げの開始を README に書く。
- Web UI(flask)と REPL の行編集(prompt_toolkit)の扱いを決める。Flask の Web UI は、目標水準の「5. Web の実行環境」(ブラウザの中で評価する)を満たさない(4.16)。どちらも処理系の本体には要らない依存で、Web UI は `--host 0.0.0.0` を付けると、ファイルを読み書きできる Scheme の評価を外に公開する。表示の層をセッションの上に載せ直すまでの間、CI の `smoke-test` の Web UI の確認(`curl ... || true` で常に通る)をどうするかも決める。
