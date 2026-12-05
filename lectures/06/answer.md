# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`
  - `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})`
- 気づき・疑問：MCPサーバーのツールは、サーバー名を含む名前でモデルに渡されることを確認した。また、AWSの検索では、最初の検索結果が十分でない場合、モデルが検索語を変更して再度ツールを呼び出すことが分かった。STEP 2は再実行時にモデルの503エラーが続いたため、同一の開始環境で以前正常に実行できた結果を記載した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：`app/mcp_server.py`に、指定した回の講義要点を基に四択クイズを作るための`make_quiz`ツールを追加し、MCPツールとして公開した。存在しない回が指定された場合は、例外を発生させず、クイズを作成できない理由と利用可能な回を分かりやすいメッセージとして返すようにした。
- 結果：ツール一覧に`glossary_make_quiz`が追加された。第2回を指定すると講義要点が`[tool return]`でモデルに渡り、その内容から四択クイズが生成された。第99回を指定すると、`[tool call] glossary_make_quiz({'lecture': 99})`に対し、作成できない理由と利用可能な回が`[tool return]`で返され、モデルがその内容を利用者向けに説明した。また、`uv run pytest -q`を実行し、21件のテストがすべて成功した。
- 気づき・疑問：エラーに相当する内容でも、例外を発生させず文字列を`return`すると通常の`[tool return]`としてモデルに渡り、モデルが内容を解釈して自然な案内に変換できることが分かった。一方、呼出し自体の失敗を示す必要がある場合は例外として扱うなど、返却方法を使い分ける必要があると考えた。
