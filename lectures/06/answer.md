# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
- 気づき・疑問：MCP サーバーのツールは「サーバー名_ツール名」の形式になり、設定したサーバーごとの内容がモデルのツール一覧にそのまま渡されることが分かった。STEP 2では第1回目の応答でツールを呼び、2回目の応答で検索結果を使って回答しており、`[usage]` はモデル応答 2 回だった。STEP 3ではページ取得後に表示されるだけでなく、途中で `glossary_search_glossary` を追加で呼んで MCP の用語を確認しており、モデル応答は 3 回だった。STEP 4では AWS のドキュメント検索ツールを2回呼び、外部サーバー上の情報を使って回答していた。外部サーバーでは、質問やツール引数が提供者側に送られるため、接続前に提供元とリスクを確認する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Codex の MCP サーバー設定方法を公式ドキュメントで調べ、演習で使った `app/mcp_servers.json` と比較した。
- 結果：
  - 設定場所・形式： 演習ではプロジェクト内の `app/mcp_servers.json` に JSON 形式で書く。Codex ではユーザー共通の `~/.codex/config.toml` またはプロジェクト直下の `.codex/config.toml` に TOML 形式で書く。
  - コマンドで起動： どちらもコマンドと引数を指定する。演習では JSON の `command` と `args`、Codex では `[mcp_servers.サーバー名]` セクション内の `command` と `args` を使う。Codex の例：
    ```toml
    [mcp_servers.local_demo]
    command = "python"
    args = ["server.py"]
    ```
  - URL で接続：演習ではサーバー設定に URL を指定する。Codex では `[mcp_servers.サーバー名]` の下に `url = "https://example.com/mcp"` と書き、Streamable HTTP で接続する。
  - 適用範囲： 演習の `app/mcp_servers.json` はこのプロジェクトのエージェントが使う。Codex の `~/.codex/config.toml` はユーザーの全プロジェクトに適用され、`.codex/config.toml` はそのプロジェクトだけに適用される。ただし、プロジェクト設定は Codex でプロジェクトを「信頼済み」にした場合に読み込まれる。
- 気づき・疑問：同じ MCP サーバーでも、設定ファイルの場所や形式、設定が有効になる範囲はクライアントによって異なる。Codex のプロジェクト設定には信頼済みかどうかも関係するため、設定を追加する際は接続先だけでなく、設定の適用範囲と読み込み条件も確認したい。
- 参照：OpenAI「[Model Context Protocol](https://developers.openai.com/codex/mcp)」（2026年11月30日確認）
