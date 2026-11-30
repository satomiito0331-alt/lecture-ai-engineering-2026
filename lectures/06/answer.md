# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'}) / glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  - 設定ファイル（app/mcp_servers.json）に `command` や `url` を書き足すだけで、エージェント側のコードを変更せずにローカル起動のサーバー（自作・uvx）も外部サーバー（AWS）も同じようにツールとして利用できる仕組みが分かりやすかった。
  - STEP 3 では `fetch_fetch` でURLの内容を取得したあと、モデルが自律的に `glossary_search_glossary({'query': 'MCP'})` も呼び出して「関係する回」まで補足しており、複数サーバーのツールを組み合わせて使えることが確認できた。
  - 接続するMCPサーバーやツールが増えるにつれて、入力トークン数が大きく増加している（STEP 2: 715 tokens → STEP 3: 4,244 tokens → STEP 4: 6,359 tokens）。ツールの説明文も毎回モデルに渡されるため、不要なサーバーをつなぎすぎるとコストやコンテキストの圧迫につながるのではないかと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
