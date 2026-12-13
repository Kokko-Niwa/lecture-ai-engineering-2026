# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  - ツールが1個から7個に増えると、入力トークンが715から5,000台に増えた。ツールの説明文は毎回すべてモデルに送られるので、ツールを足すほど毎回の呼び出しが重くなったのだと思う。
  - fetch_fetch の説明文には「もともとネットにアクセスできず断るよう言われていたが、今はこのツールでアクセスできる」という、モデルに向けた文章が書かれていた。他人が作ったサーバーの説明文は、そのままモデルへの指示として入ってしまうため、足す前に提供元とリスクを確認する理由がよく分かった。
  - fetch は、ページを取得する前に robots.txt を確認していた（ログに GET .../robots.txt が出た）。
  - STEP 3 では、URL の要約だけを頼んだのに、モデルが自分の判断で用語集でも「MCP」を調べていた（モデル応答3回）。どのツールを使うかは、モデルが説明文を読んで決めている。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行書き足した。エージェント側（app/mcp_servers.json、app/mcp_agent.py）は変えていない。
- 結果：
  - `--list-tools` で、ツールが7個から8個になり、glossary_get_lecture_summary が増えた
  - 「第2回では何を学びますか？」の [tool call]：glossary_get_lecture_summary({'lecture': 2})
  - `uv run pytest -q`：21 passed
- 気づき・疑問：
  - 1行足す前に同じ質問をしたときは、search_glossary で「第2回」を検索して、用語集の LoRA・QLoRA から答えていた。足したあとは get_lecture_summary が呼ばれ、回の要点そのものを読んで答えるようになった。使える道具によって、同じ質問でも答えの元になる情報が変わることがわかった。
  - エージェントは起動するたびにサーバーへツールの一覧を問い合わせるので、サーバー側を変えるだけで、エージェント側を変えなくても新しいツールが使えた。