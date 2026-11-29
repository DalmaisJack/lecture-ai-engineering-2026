# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - 普段使っている Claude Code を選び、MCP サーバーの設定方法を公式ドキュメントで調べた（調べた日：2026-11-24）
  - 比べた相手は、演習の STEP 4 まで書き足した形の `app/mcp_servers.json`（`lectures/06/problem.md` に載っている、glossary・fetch・aws の3つ）。課題の4つの観点で比べた
  - 演習の3つのサーバーを、Claude Code ならどう書くかに置き換えた
  - AI ツールも使って公式ドキュメントを読み、各項目の根拠になる記載を確認した。Claude Code の設定は変えておらず、コマンドも実行していない
  - 参照した公式ドキュメント
    - MCP の全体リファレンス：https://code.claude.com/docs/en/mcp
    - 最初のサーバーをつなぐ手順：https://code.claude.com/docs/en/mcp-quickstart
    - MCP ツールの名前の付き方（Agent SDK）：https://code.claude.com/docs/en/agent-sdk/mcp
- 結果：

**4つの観点の比較**

| 調べること | 演習の `app/mcp_servers.json` | Claude Code |
|---|---|---|
| 設定を書く場所 | リポジトリの `app/mcp_servers.json` を直接書き換える | 基本は `claude mcp add` で登録する（JSON を渡すなら `claude mcp add-json`）。保存先はスコープで変わり、local と user はホームの `~/.claude.json`（Windows では `%USERPROFILE%\.claude.json`）、project はプロジェクト直下の `.mcp.json` |
| コマンドで起動する書き方 | `"command"` と `"args"`（自作サーバーは `uv`、公開サーバーは `uvx`） | `claude mcp add --transport stdio 名前 -- コマンド 引数…`。`--` より後ろが、そのままサーバーを起動するコマンドになる。JSON では演習と同じ `command`・`args` に加えて `env` も書ける。`type` を省くと stdio とみなされる |
| URL で接続する書き方 | `"url"` だけを書く | `claude mcp add --transport http 名前 URL`。JSON では `"type": "http"` と `"url"` の両方が必要。認証が要るときは `--header` でヘッダーを付ける。SSE は非推奨 |
| 有効になる範囲 | このリポジトリでエージェント（`app/mcp_agent.py`）を動かしたときだけ。ファイルがリポジトリに入るので、fork した人も同じ設定になる | `--scope` で3段階から選ぶ。local（既定）：このプロジェクトだけ・自分だけ。project：このプロジェクトだけ・`.mcp.json` を Git で共有。user：自分の全プロジェクト・自分だけ |

**演習の3つのサーバーを Claude Code で書くと**

| 演習のサーバー | `claude mcp add` で登録する場合 | `.mcp.json` に書く場合 |
|---|---|---|
| glossary（`uv` で起動） | `claude mcp add --transport stdio glossary -- uv run python -m app.mcp_server` | 演習と同じ |
| fetch（`uvx` で起動） | `claude mcp add --transport stdio fetch -- uvx mcp-server-fetch==2026.11.11 --no-readability-js` | 演習と同じ |
| aws（URL で接続） | `claude mcp add --transport http aws https://knowledge-mcp.global.api.aws` | `"aws": {"type": "http", "url": "https://knowledge-mcp.global.api.aws"}`（`type` を足す） |

**そのほかの違い**

| 観点 | 演習 | Claude Code |
|---|---|---|
| ツールの名前 | `サーバー名_ツール名`（例：`glossary_search_glossary`） | `mcp__サーバー名__ツール名`。この形なら `mcp__glossary__search_glossary` になる |
| 状態の確かめ方 | `--list-tools` でツールの一覧を表示する | `claude mcp list`・`claude mcp get 名前` と、セッション内の `/mcp` |
| 秘密の値 | 使っていない | `.mcp.json` に `${VAR}` や `${VAR:-既定値}` と書くと、環境変数の値が入る |
| 安全の確認 | 足す前に、提供元とリスクを自分で確かめる（演習の補足） | project スコープ（`.mcp.json`）のサーバーは、対話で使うとき、初めて使う前に承認を求められる |
| 同じ名前が複数あるとき | 設定ファイルは1つだけ | local → project → user → プラグイン → claude.ai のコネクタの順に優先し、1か所の定義をまるごと使う（項目は混ぜない） |

- 気づき・疑問：
  - 気づき：骨組み（`mcpServers` の中にサーバー名、その中に `command`/`args` か `url`）は同じで、MCP はクライアントが違っても設定の形がほぼ共通だった。Claude Code のドキュメントにも、別のクライアント向けに書かれた `mcpServers` の設定を取り込む手順が載っている
  - 気づき：一番の違いは URL の行。演習のエージェントは `command` と `url` のどちらがあるかで決めるが、Claude Code は `type` がない行を stdio とみなす。演習の aws の行をそのまま写すと、設定エラーとして読み飛ばされる
  - 気づき：演習の `app/mcp_servers.json` も Claude Code の `.mcp.json` も、Git でほかの人と共有されるファイル。トークンを直接書かずに済む仕組み（`${VAR}`）が Claude Code には用意されている。自分だけの設定はホームの `~/.claude.json` に入り、リポジトリには入らない
  - 気づき：ドキュメントには「v2.1.265 以降は、HTTP でつながらないとき SSE に自動で切り替える」のような版ごとの注記が多い。調べた日付を残す意味が分かった
  - 疑問：演習の設定ファイルを `claude --mcp-config app/mcp_servers.json` でそのまま読ませたら、aws だけが読み飛ばされるのか（ドキュメントからの推測で、試していない）
  - 疑問：Claude Code は既定で「ツール検索」が有効とある。演習のエージェントは見えているツールをまとめてモデルに渡すが、Claude Code ではツールの説明がモデルに渡るタイミングが違うのか
  - 疑問：`uv run python -m app.mcp_server` はリポジトリ直下で起動する前提。Claude Code は起動したサーバーに `CLAUDE_PROJECT_DIR`（プロジェクトのルート）を渡すとあるが、起動時の作業ディレクトリはどこになるのか
