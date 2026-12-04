## モジュール 1.1：最初のエージェントを動かす（10 分）

Python でエージェントを構築します。ここで使うフレームワークでは、チャットモデル、会話セッション、ツールを 1 つの `Agent` オブジェクトにまとめて扱います。

### 設定を確認する

デスクトップのショートカットから VS Code を開きます。プロジェクトがワークスペースに読み込まれた状態で起動するはずです。

`anthropic` フォルダーの `.env` ファイルを開きます。必要な値は 3 つで、すべてプレイグラウンドの **Details** タブから取得できます。

```
FOUNDRY_ENDPOINT="https://<your-resource>.services.ai.azure.com/anthropic"
FOUNDRY_API_KEY="<key>"
FOUNDRY_MODEL_DEPLOYMENT="claude-sonnet-5-5"
```

講師が入力済みの場合は変更しないでください。未入力の場合は、 **Endpoint** 、 **Key** 、デプロイの **Name** をコピーします。

注意点が 1 つあります。ポータルではエンドポイントの末尾に `/v1/messages` が表示されますが、ここに設定する値は `/anthropic` までです。API 呼び出し時にクライアントが `/v1/messages` を追加するため、そのまま設定すると `/anthropic/v1/messages/v1/messages` が呼び出され、404 エラーになります。

![デプロイの詳細：Endpoint と Key](../images/04-details-endpoint-key.png)

> キーはパスワードと同じように扱ってください。 `.env` は `.gitignore` に登録されているのでコミットされません。

### 初期状態のエージェントを読む

`sparkles-agent/agent.py` を開きます。ここではチャットクライアント、エージェント、セッションを順に作成します。

```python-notype
# 2. The chat model: Claude on Microsoft Foundry
chat_client = AnthropicFoundryClient(
    model=os.environ["FOUNDRY_MODEL_DEPLOYMENT"],
    api_key=os.environ["FOUNDRY_API_KEY"],
    base_url=os.environ["FOUNDRY_ENDPOINT"],
)

# 3. The agent
agent = Agent(client=chat_client, name="cupcake-agent")

# 4. A session keeps the conversation history
session = agent.create_session()
```

その後、ループで入力を読み取り、 `agent.run(...)` を呼び出して応答を表示します。

### 実行する

VS Code の **Terminal > New Terminal** を選び、ターミナルを開きます。必要なパッケージがインストール済みの Python 仮想環境が自動的に有効になるはずです。次のコマンドを実行します。

```
cd sparkles-agent
python agent.py
```

`Hello!` と入力すると、親しみやすい返事が返るはずです。終了するには `exit` と入力します。

✅ **チェックポイント 2.** ターミナルで自分のエージェントと会話できました。

うまくいかない場合： `401` はキーかエンドポイントが間違っていることを示します。 `DeploymentNotFound` はデプロイ名がポータルの表示と完全には一致していないことを示します。
