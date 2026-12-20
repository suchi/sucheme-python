# エージェント向けのファイルを整えるための、このリポジトリに固有の情報

フェイズ0の最初のセッションで、エージェント向けのファイルをキットの雛形(`docs/upgrade/common/ai/`)に合わせて整えるときに使う。調べたのはコミット `0685fcea8f62d3ee0b213b868bd0238d8f51ff2d`(2026-11-24)で、行番号はこのコミットのものである。コマンドは、2026-12-11 に、リポジトリを `git archive` で取り出した作業用の写しで、uv 0.11.32 と CPython 3.13.18 を使って走らせた。

## 1. いまのエージェント向けのファイル

| ファイル | 状態 |
| --- | --- |
| `.github/copilot-instructions.md` | ある。124行、英語。冒頭で「GitHub Copilot、Claude Code、Codex などすべての AI エージェントへの指示」と名乗る(3行目) |
| `AGENTS.md` | ない |
| `CLAUDE.md` | ない |
| `.claude/`(settings、hooks、skills) | ない |
| `.agents/skills/` | ない |
| `.github/dependabot.yml` | ない(Dependabot の PR はマージされている。6章) |

`.github/copilot-instructions.md` の中身:

| 行 | 節 | 主な規則 |
| --- | --- | --- |
| 5-10 | Project Overview | R5RS 準拠の処理系、Python 3.10 以上、MIT |
| 12-18 | Communication Guidelines | 進捗の報告と文書(`*.md`)と PR の本文は日本語。コミットメッセージは英語の命令形。ログ、誤り、UI のラベルは英語 |
| 20-34 | Architecture | `sucheme/` のファイルの一覧(ASCII の木) |
| 36-58 | Key Design Decisions | トランポリンによる末尾呼び出し、`syntax-rules` の「衛生的なマクロ」、数値塔の Python の型への対応、例外による `call/cc` |
| 60-66 | Coding Conventions | 3.10 以上(`match` は控えめに、`isinstance` を好む)、`from __future__ import annotations` と `Any`、`SchemeError` の階層、pytest の fixture と parametrize、魔法の文字列を使わない |
| 68-79 | Testing | `uv run pytest` と、カバレッジ、ファイルの指定 |
| 81-84 | R5RS Compliance | 目標は R5RS の完全準拠。状態は `docs/r5rs-compliance.md` |
| 86-89 | Diagrams | 図は Mermaid |
| 91-95 | Sample Programs | `samples/` の100本以上の例。どれも `uv run sucheme <file>` で走ること |
| 97-102 | Release Process | `sucheme/__init__.py` の版、`CHANGELOG.md`、タグの push で GitHub Actions がリリースを作る |
| 104-108 | Security Considerations | Scheme の `eval` から Python の `eval()` を呼ばない、`load` とファイルの入出力のパスを検査する、Web UI は既定で 127.0.0.1 |
| 110-124 | Original Problem Statement | 最初の依頼の要件の列挙(REPL、Web UI、100本の例、ADR、SOW など) |

## 2. 古い点、雛形や実態と食い違う点

| 根拠(`.github/copilot-instructions.md` の行) | 問題 | 扱い |
| --- | --- | --- |
| 3、全体 | 全エージェントへの指示をこのファイルに書いている。雛形では `AGENTS.md` が正で、このファイルは薄いポインタ | 中身を `AGENTS.md` に移し、このファイルは雛形の `copilot-instructions.md` に置き換える |
| 7、81-84 | 目標が R5RS の完全準拠 | 目標は R7RS-small(`docs/upgrade/common/goal.md`)。この節は捨て、雛形の「プロジェクト概要」に従う。`docs/r5rs-compliance.md` の扱いはフェイズ0の計画で決める |
| 15 | コミットメッセージは英語の命令形だけ | 雛形は Conventional Commits(1行目は英語、本文は人間の決めた言語)。雛形に従う |
| 12-18 | コード内のコメントの言語の規則がない | 雛形の言語ルールの表(最初の1文は英語、続く説明は人間の決めた言語)に従う。いまのコードのコメントはすべて英語なので、既存のコメントを書き換えるかを人間に確かめる |
| 22-34 | 構成を ASCII の木で書いている | 雛形は ASCII アートの図を禁じる。構成は `AGENTS.md` に書かず、`docs/` の設計文書に書く(構成は評価器の作り直しで変わる) |
| 44-47 | 「Hygienic macros via `syntax-rules`」 | 実態と違う。展開はシンボルを改名せず、衛生的でない(`current-state.md` 4.7)。捨てる |
| 38-42、55-58 | トランポリンと例外による `call/cc` を設計の決定として書いている | `docs/adr/0002-tco-trampoline.md` と重複し、フェイズ1で評価器を作り直すと古くなる。`AGENTS.md` に移さない。作り直すときは、ADR-0002 を非推奨にして新しい ADR で置き換える |
| 62 | 「`match` は控えめに、`isinstance` を好む」 | 中間表現と値の種類の網羅性を検査したいなら、`match` の利用を妨げる。評価器の設計の ADR で決め直すまで移さない |
| 63 | 「`Any` を使う」 | 型チェックを入れるなら食い違う。型チェックの導入の判断(`current-state.md` 8章)と合わせて決める |
| 70-79 | `uv run pytest`(ロックファイルを確かめずに同期する) | 検証コマンドの表(3章)の `--frozen` の形に置き換える |
| 93 | 「100+ sample programs」 | `samples/` の `.scm` は109本で、事実ではある。109本すべてが終了コード0で走ることを確かめた。ただし出力は検査されていない |
| 99 | 版の更新は `sucheme/__init__.py` だけ | 実際は `pyproject.toml` の `version` にも同じ値があり、2か所を直す必要がある。リリースの手順はスキル `release` に移し、版の置き場所を1か所にまとめるかをフェイズ0で決める |
| 101-102 | タグの push で自動的にリリースを公開する | 雛形のスキル `release` は「下書きのリリースを、人間が成果物を確かめてから公開する」。`release.yml` は下書きでなく公開のリリースを作る(6章) |
| 107 | 「`load` とファイルの入出力のパスを検査する」 | 規則としては良いが、実装されていない(`current-state.md` 4.9)。雛形の「セキュリティ」の「外部の入力は検証する」に含まれるので、そこに統合する |
| 110-124 | 最初の依頼の要件 | 指示ではなく経緯である。`docs/sow.md` と重なる。`AGENTS.md` には移さない |

`AGENTS.md` に移すべき、リポジトリに固有の良い規則と知識:

- Scheme の `eval` から Python の `eval()`、`exec()` を呼ばない(106行)。雛形の「セキュリティ」の「製品のコードについて」に足す。
- Web UI は既定で 127.0.0.1 に結ぶ(108行)。これも「セキュリティ」に足す。`--host 0.0.0.0` は、ファイルを読み書きできる評価を外に公開することも書く。
- 誤りは `SchemeError` の階層で表す(64行)。評価器を作り直すまでの規則として、`docs/handoff.md` に「いまの構造の規則」として移す。作り直しの後は、新しい ADR が正になる。
- `samples/` の例は `uv run sucheme <file>` で走ること(95行)。検証コマンドとして扱うかは、3章の表で決める。
- 図は Mermaid(88行)。雛形の言語ルールにもある。

## 3. 検証コマンドの表の案

雛形の `AGENTS.md` の「検証コマンド」の表を埋める案である。「確かめた」の欄は、上に書いた作業用の写しで実際に走らせた結果である。

| 用途 | コマンドの案 | 確かめた |
| --- | --- | --- |
| セットアップ | `uv sync --frozen` | 確かめた。22の包みが入る。処理系自身は編集可能な形で入る |
| セットアップ(CI) | `uv sync --locked` | 確かめた。ロックファイルが `pyproject.toml` と合わないと誤りで止まる。CI ではこちらを使い、古いロックファイルを検出する |
| 単体テスト | `uv run --frozen pytest` | 確かめた。242件が合格(カバレッジつきで約15秒)。速く回すときは `uv run --frozen pytest --no-cov`(約4秒) |
| Scheme の振る舞いのテスト | まだない | 期待する出力つきの `.scm` の仕組みをフェイズ0か1で作る。それまでは「フェイズ0で整える」と書く |
| 受け入れテスト | `python3 docs/upgrade/common/acceptance/run_acceptance.py --cmd "$PWD/.venv/bin/sucheme" --json acceptance.json all` | 実行ファイルの形で確かめた(`--no-prelude` で、`--cmd` に `.venv/bin/sucheme` の絶対パスを渡した)。前置きつきの `all` は、`import` に対応するまで0件の合格になる。表に書くコマンドの形(`--no-prelude`、`--baseline`)は雛形の行に従い、ここの案からは `--cmd` の値だけを使う |
| 受け入れテストの実行スクリプトのテスト | `python3 -m unittest discover -s docs/upgrade/common/acceptance` | 雛形のまま |
| 文書の検査のスクリプトのテスト | `python3 -m unittest discover -s docs/upgrade/common/doccheck` | 雛形のまま |
| 文書の検査、Web 版のビルドとテスト | フェイズ1で足す(雛形の表の行) | - |
| 規模を試すテスト | まだない | 100万回の末尾呼び出しと深い再帰のテストをフェイズ1で作る |
| ベンチマーク | `python3 docs/upgrade/common/acceptance/run_acceptance.py --cmd "$PWD/.venv/bin/sucheme" --json bench.json bench` | 確かめた(`--no-prelude` で、7本すべて出力が正しい。合計でおよそ5分かかる) |
| リント | `uv run --frozen ruff check sucheme/` | 確かめた。通る。`ruff check .` にすると `tests/` に14件の指摘がある(未使用の import が9件など)。範囲を広げるなら、先に直す PR を出す |
| フォーマット | まだない | `uv run --frozen ruff format --check .` は、17ファイルのうち14ファイルを書き換えると答えた。入れるなら、整形だけの PR を先に出す |
| 型チェック | まだない | 入れるなら、mypy か pyright を開発の依存に足す判断(ADR)が要る |
| ビルド | `uv build` | 確かめた。sdist と wheel ができる。Python にコンパイルの段はないので、L1 には入れず、リリースの手順でだけ使う案もある |

受け入れテストの `--cmd` についての注意:

- 実行スクリプトは、プログラムを新しい一時ディレクトリで走らせる。`--cmd` には、相対パスでなく絶対パス(`$PWD/.venv/bin/sucheme`)を渡す。`uv run sucheme` を渡すと、一時ディレクトリでプロジェクトを探せない。
- `.venv/bin/sucheme` は、uv が作る起動用のスクリプトで、仮想環境の Python の絶対パスを中に持つ。処理系自身は編集可能な形で入るので、ソースを変えたら作り直さずに反映される。

ロックファイルどおりに入れること、インストールスクリプトを走らせないこと:

- `--frozen` と `--locked` は、どちらもロックファイルを書き換えない(`uv help sync` の説明で確かめた)。`--frozen` はロックファイルを正としてそのまま使い、`--locked` はロックファイルが最新であることを確かめて、違えば止まる。
- Python の wheel を入れるときには、利用者のコードは走らない。コードが走るのは、sdist からビルドするときである。いまのロックファイルでは、処理系自身を除くすべての包みに wheel がある。
- `uv sync --frozen --no-build` は、処理系自身に wheel がないため止まる(確かめた)。sdist のビルドを確実に禁じたいときは、次のどちらかを人間に選んでもらう。
  - 案1: `uv sync --frozen --no-build --no-install-project` で依存だけを wheel から入れ、処理系は `PYTHONPATH` を通して動かす。テストは `uv run --frozen --no-sync python -m pytest` で242件が通り、実行は `PYTHONPATH=<リポジトリ> .venv/bin/python -m sucheme.cli <file>` で動いた(確かめた)。受け入れテストの `--cmd` が長くなる。
  - 案2: `uv sync --frozen` のままにし、処理系自身のビルドに使う setuptools などに待ち期間を効かせる(5章の `exclude-newer`)。依存の sdist がビルドされうる点は、ロックファイルの差分のレビューで見る。
- uv が Python を自動でダウンロードしないよう、`--no-python-downloads`(環境変数 `UV_PYTHON_DOWNLOADS=never`)を付けるかを決める。付けるなら、使う Python を別の手段(CI では SHA で固定した `actions/setup-python` など)で用意する。

## 4. `.claude/settings.json` の `allow` に足す行

雛形の `allow` に、次を足す案である。`uv run` は任意のコマンドを走らせられるので、`Bash(uv run:*)` のような広い形は入れず、検証コマンドの表の形に絞る。

```json
"Bash(uv sync --frozen:*)",
"Bash(uv sync --locked:*)",
"Bash(uv lock --check:*)",
"Bash(uv run --frozen pytest:*)",
"Bash(uv run --frozen ruff check:*)",
"Bash(uv run --frozen ruff format --check:*)",
"Bash(uv tree:*)",
"Bash(uv --version)",
"Bash(.venv/bin/sucheme:*)"
```

`ask` に足す案: `"Bash(uv lock:*)"`、`"Bash(uv add:*)"`、`"Bash(uv remove:*)"`、`"Bash(uv build:*)"`、`"Bash(uv publish:*)"`。依存とロックファイルを変える操作と、外に出す操作である。`ask` と `allow` の両方に当たる `uv lock --check` が、`ask` の側に吸われないかは、置いたあとに試して確かめる。

## 5. `.github/dependabot.yml` と待ち期間

使っているエコシステム:

| エコシステム | `package-ecosystem` の値 | 根拠 |
| --- | --- | --- |
| uv | `"uv"` | `uv.lock`。マージ済みの Dependabot の PR のブランチ名が `dependabot/uv/...` である(マージのコミット `0685fce`、`99c8611`、`e4ec0f7`) |
| GitHub Actions | `"github-actions"` | `.github/workflows/` の2ファイル |

雛形の `dependabot.yml` の `<package-ecosystem>` を `"uv"` にし、両方に `cooldown: default-days: 7` を付ける。`uv` のエコシステムで `cooldown` が効くことは、GitHub の公式の文書で確かめてから入れる(このセッションでは確かめていない)。いまの Dependabot は設定ファイルなしで PR を出しているので、リポジトリの設定(セキュリティの更新)と、設定ファイルによる版の更新の関係も、人間に確かめる。

uv 自身の待ち期間の設定: `exclude-newer`。

- 意味(`uv help sync` の説明で確かめた): 候補を、指定した時点より前にアップロードされた配布物に限る。比べるのは各配布物のファイルのアップロードの時刻であり、版の公開日ではない。値には、RFC 3339 の時刻、日付、「`24 hours`」「`1 week`」「`30 days`」のような期間、ISO 8601 の期間(`P7D`)を書ける。期間は、1日を24時間とする固定の秒数として解決される。`false` で無効にできる。環境変数は `UV_EXCLUDE_NEWER`。包みごとの指定は `exclude-newer-package`。
- 書き方の案(`pyproject.toml`):

```toml
[tool.uv]
exclude-newer = "7 days"
required-version = ">=0.11"
```

- 確かめたこと(作業用の写しで): この設定を足すと `uv lock --check` が「ロックファイルの更新が要る」と止まり、`uv lock` が `uv.lock` に `[options]` の節を足して `exclude-newer-span = "P7D"` を記録した。処理系自身をビルドするときの setuptools の解決にも、この期限が効いた(`uv sync -v` の `Solving with exclude-newer`)。
- `required-version` は、要求を満たさない uv で走らせると誤りで止まる(`>=99` を指定して確かめた)。期間の形の `exclude-newer` を解釈できない古い uv で黙って無視されるのを防ぐために、uv の版の下限を置く。どの版から期間の形を受け付けるかは、docs.astral.sh の公式の文書(このセッションからは届かなかった)か、uv の CHANGELOG で確かめて、下限を決める。
- 手元の作業では `uv lock` の結果の `revision` が 5 から 3 に変わった。ロックファイルの書式の版の違いと推測する。CI と開発者の uv の版をそろえる(`required-version` と、CI の `setup-uv` の `version`)。

## 6. CI(`.github/workflows/`)

雛形のセキュリティの規則に照らした現状:

| ファイルと行 | 現状 | 直す点 |
| --- | --- | --- |
| `ci.yml:22`、`:74`、`release.yml:15` | `actions/checkout@v4`。タグで指定、`persist-credentials` なし | コミットの SHA で固定し(版はコメントに)、`with: persist-credentials: false` を付ける |
| `ci.yml:25`、`:77`、`release.yml:18` | `astral-sh/setup-uv@v5`。uv の版も固定していない | SHA で固定し、`version` の入力で uv の版を固定する。`python-version` の入力で uv が Python をダウンロードしうるので、扱いを決める(3章) |
| `ci.yml:40` | `actions/upload-artifact@v4` | SHA で固定する |
| `ci.yml:48-53` | `codecov/codecov-action@v4`。外部のサービスへ送る。`fail_ci_if_error: false` | 要るかを人間に確かめる。残すなら SHA で固定する |
| `release.yml:36` | `softprops/action-gh-release@v2`。公開のリリースを作る | SHA で固定する。下書き(`draft: true`)にして、人間が成果物を確かめてから公開する(スキル `release`) |
| `ci.yml:9-10`、`:15-16`、`:71-72` | `permissions: contents: read`(ワークフローとジョブ) | 雛形どおり。変えない |
| `release.yml:8-9` | ワークフローの全体に `contents: write` | ワークフローは `contents: read` にし、リリースを作るジョブだけに `contents: write` を付ける |
| `ci.yml:30`、`:82`、`release.yml:23` | `uv sync --dev`、`uv sync`。ロックファイルが古ければ CI の中で解決し直す | `uv sync --locked` にする |
| `ci.yml:33` | `ruff check sucheme/` | 検証コマンドの表と一致させる |
| `ci.yml:37`、`release.yml:26` | `uv run pytest`(同期が走る) | `uv run --frozen pytest` か `--no-sync` |
| `ci.yml:86-88` | `-e` の式と `factorial`(R7RS にない拡張)で確かめる | CLI の約束の項目の確かめ方に置き換えるか、受け入れテストに任せる |
| `ci.yml:96-100` | Web UI の確認が `curl ... \|\| true` で、失敗しても通る | 検証が黙って止まる形。外すか、失敗で赤にする |
| `ci.yml:5` | push の対象に `copilot/**` を含む | 雛形のブランチ名(`feature/`、`fix/`、`docs/`、`chore/`)に合わせる |
| `release.yml:45` | リリースの本文に「R5RS準拠」 | 目標と合わない。リリースノートを `docs/releases/` から取る形にする |

受け入れテストを CI に足すときの注意:

- `uv sync --locked` のあと、`--cmd "$GITHUB_WORKSPACE/.venv/bin/sucheme"` のように絶対パスを渡す。ビルドの成果物はなく、仮想環境の中の起動用のスクリプトが実行ファイルである。
- 実行スクリプトの Python(`python3`)は、処理系の仮想環境の Python と別でよい。実行スクリプトは標準ライブラリだけを使う。
- いまは前置きつきで0件、`--no-prelude` で合格が一部なので、基準に達していないことで CI を赤にしない。ただし `|| true` で終了コードを捨てると、実行スクリプト自体の失敗も隠れる。結果の JSON を成果物に残し、実行スクリプトの `--baseline` で、基準値からの後退だけを判定する(手順と基準値のファイルは `../common/process.md` の「5. 受け入れテストと CI」)。パイプを使うなら `set -o pipefail` を付ける。
- 手元の測定で、`probes` は約33秒、`bench` は約5分かかった。`bench` は L3(手動)にする。
- 深い再帰のプローブは、Python の `RecursionError` のスタックトレースを大量に標準エラーに書く(1本で数百 KB)。ログが長くなるので、結果は JSON で見る。
- 行列の Python の版ごとに走らせるかを決める(再帰の上限の振る舞いは版によって変わりうる。`current-state.md` 7章)。

## 7. フックとスキル

フック(`block-dangerous-git.sh`、`protect-config.sh`、`block-copilot-review.sh`):

- そのまま使える。3つとも POSIX の `sh` と `jq` で書かれていて、言語に依存しない。`jq` が開発者の環境と CI にあることを確かめ、`AGENTS.md` の前提の道具に書く。置いたら実行権限を付け、危険な操作を1つ試して止まることを確かめる(`block-copilot-review.sh` は本物の PR で試さず、`../common/ai/README.md` の3章のとおり JSON を直接流して確かめる)。
- `block-copilot-review.sh` は、GitHub の Copilot へのコードレビューの依頼を止める(`../common/process.md` の「外部のレビュー」)。`settings.json` の雛形どおりに登録する。
- `protect-config.sh` の秘密のファイルの型は、`.venv` には当たらない(`.env` の前後の文字を見ている)。`.gitignore` は `.env` と `.venv` の両方を無視している。
- 足すかを決めるもの: 依存の待ち期間を守る設定(`pyproject.toml` の `[tool.uv]`)は、いまの保護の対象に入らない。`pyproject.toml` は依存の追加のたびに変わるので、ファイルごと保護すると確認が多すぎる。保護はフックでなく、`AGENTS.md` の規則(`exclude-newer` を人間の承認なしに外さない)とレビューで行う案を推奨する。

スキル:

- `slice`、`acceptance`、`adversarial-review`、`adr`、`grill-me`、`session-handoff` は、そのまま置ける。`<実行ファイル>` は `$PWD/.venv/bin/sucheme`(検証コマンドの表を参照する形にする)。
- `slice` のミューテーションの手順: Python には mutmut などの道具があるが、いまの依存にはない。足すなら依存の追加として ADR に書く。足さないなら、手で1か所を書き換えてテストが落ちるかを見る形で運用する。
- `release` の版の更新: いまは `pyproject.toml` と `sucheme/__init__.py` の2か所にある。1か所にまとめるまでは、スキルの中で両方を挙げる(`AGENTS.md` の表を参照する形で)。semver の pre-release の版 `vX.Y.0-pre.N` は、Python の版の規則(PEP 440)では `X.Y.0rcN` に正規化される(packaging 26.0 で `0.2.0-pre.1` が `0.2.0rc1` になることを確かめた)。タグの名前と、パッケージのメタデータの版の書き方を、フェイズ0で決めて `AGENTS.md` に書く。
- 既存の ADR(`docs/adr/0001` から `0003`)と `docs/adr/README.md` がある。スキル `adr` の番号は、既存の最大の番号 + 1 から続ける。
