## モジュール 1.2: ツールと個性を持たせる（15 分）

会話するだけのエージェントには、注文を受け付けられません。在庫を確認し、注文を受け付けるには**ツール**が、Sparkles らしく話すにはペルソナが必要です。どちらも Cupcake Store の **MCP サーバー** から取得します。

> **MCP とは？** Model Context Protocol は、エージェントを外部システムに接続するためのオープン標準です。MCP サーバーは、ツール（関数）、プロンプト（再利用できる指示）、リソースを HTTP 経由で公開します。エージェントに必要なのは URL だけで、残りはフレームワークが自動で検出します。

### ステップ A: ツールを追加する

`agent.py` を変更します。 `MCPStreamableHTTPTool` をインポートし、サーバーを指定して接続したら、 `tools=` で `Agent` に渡します。以下のコードで 👈 1.2A の印がある箇所を編集するか、ファイル全体を以下のコードで置き換えてください。👈 の印は、変更が始まる行の末尾に付いています。

```python-notype
"""Sparkles - The Cupcake ordering agent"""

import asyncio
import os

from dotenv import load_dotenv

from agent_framework import Agent, MCPStreamableHTTPTool  # 👈 1.2A
from agent_framework.foundry import AnthropicFoundryClient

# 1. Load settings from .env
load_dotenv()


def reply(response) -> str:
    """Sparkles' words, with a blank line between what it says before a tool
    call and its answer after (response.text runs them together)."""
    return "\n\n".join(m.text for m in response.messages if m.text)


async def main() -> None:
    # 2. The chat model: Claude on Microsoft Foundry
    chat_client = AnthropicFoundryClient(
        model=os.environ["FOUNDRY_MODEL_DEPLOYMENT"],
        api_key=os.environ["FOUNDRY_API_KEY"],
        base_url=os.environ["FOUNDRY_ENDPOINT"],
    )

    # 3. Connect to the Cupcake Store MCP server  👈 1.2A
    mcp_tool = MCPStreamableHTTPTool(
        name="cupcake-store",
        url=os.environ["CUPCAKE_MCP_URL"],
    )
    await mcp_tool.connect()

    # 4. The agent, now with tools
    agent = Agent(
        client=chat_client,
        name="cupcake-agent",
        tools=mcp_tool,  # 👈 1.2A
    )

    # 5. A session keeps the conversation history
    session = agent.create_session()
    print("Sparkles agent ready. Type 'exit' to quit.\n")

    while True:
        user_input = input("\033[1;35mYou:\033[0m\n")
        if user_input.lower() in ("exit", "quit"):
            break
        if not user_input.strip():
            continue
        response = await agent.run(user_input, session=session)
        print(f"\n\033[1;35mSparkles:\033[0m\n{reply(response)}\n")

    await mcp_tool.close()  # 👈 1.2A


if __name__ == "__main__":
    asyncio.run(main())
```

ファイルを保存してから実行します。

```
python agent.py
```

`What flavors do you have today?` （今日はどんなフレーバーがありますか？）と尋ねてください。エージェントは自分で店舗のツールを呼び出すと判断し、最新の在庫情報に基づいて回答します。

**まだカップケーキを注文しないでください。** このステップでは、ツールが動作することだけを確認します。話し方にも注目してください。店舗のツールは使えますが、まだ一般的なアシスタントのような応答です。確認できたら `exit` と入力します。

### ステップ B: 個性を持たせる

店舗にはエージェントの振る舞いについて方針があり、開発者がそれぞれ最新のペルソナをコードに貼り付ける運用は望んでいません。そのため、ペルソナはリポジトリではなく **サーバー** に置きます。

MCP サーバーは、サーバーの管理者が整備した再利用可能なテキストを**プロンプト**として公開できます。ペルソナが変わっても、サーバー側を更新すれば、コードはそのまま動きます。Cupcake Store は次の 2 つを公開しています。

- **agent_instructions**: ペルソナ
- **welcome_banner**: 起動時に表示するあいさつ

両方を取得し、指示を `Agent` に渡して、チャットの開始前にバナーを表示します。以下のコードを参考に、 `agent.py` の 👈 1.2B の印がある箇所を編集するか、ファイル全体を以下のコードで置き換えてください。👈 の印は、変更が始まる行の末尾に付いています。

```python-notype
"""Sparkles - The Cupcake ordering agent (completed through Module 1.2)"""

import asyncio
import os

from dotenv import load_dotenv

from agent_framework import Agent, MCPStreamableHTTPTool
from agent_framework.foundry import AnthropicFoundryClient

# 1. Load settings from .env
load_dotenv()


def reply(response) -> str:
    """Sparkles' words, with a blank line between what it says before a tool
    call and its answer after (response.text runs them together)."""
    return "\n\n".join(m.text for m in response.messages if m.text)


async def main() -> None:
    # 2. The chat model: Claude on Microsoft Foundry
    chat_client = AnthropicFoundryClient(
        model=os.environ["FOUNDRY_MODEL_DEPLOYMENT"],
        api_key=os.environ["FOUNDRY_API_KEY"],
        base_url=os.environ["FOUNDRY_ENDPOINT"],
    )

    # 3. Connect to the Cupcake Store MCP server
    mcp_tool = MCPStreamableHTTPTool(
        name="cupcake-store",
        url=os.environ["CUPCAKE_MCP_URL"],
    )
    await mcp_tool.connect()

    # 4. Persona and welcome banner come from the MCP server  👈 1.2B
    instructions = await mcp_tool.get_prompt("agent_instructions")
    banner = await mcp_tool.get_prompt("welcome_banner")

    # 5. The agent, now with tools and a personality
    agent = Agent(
        client=chat_client,
        name="cupcake-agent",
        instructions=instructions,  # 👈 1.2B
        tools=mcp_tool,
    )

    # 6. A session keeps the conversation history
    session = agent.create_session()
    print(banner)  # 👈 1.2B
    print("Type 'exit' to quit.\n")

    # Let Sparkles greet the customer first  👈 1.2B
    response = await agent.run("hello", session=session)
    print(f"\033[1;35mSparkles:\033[0m\n{reply(response)}\n")

    while True:
        user_input = input("\033[1;35mYou:\033[0m\n")
        if user_input.lower() in ("exit", "quit"):
            break
        if not user_input.strip():
            continue
        response = await agent.run(user_input, session=session)
        print(f"\n\033[1;35mSparkles:\033[0m\n{reply(response)}\n")

    await mcp_tool.close()


if __name__ == "__main__":
    asyncio.run(main())
```

### 実行してカップケーキを注文する

```
python agent.py
```

今度は、Sparkles が店ならではの話し方で先にあいさつします。モデルもツールも同じで、コードも 4 行を除けばステップ A と同じです。個性はリポジトリではなくサーバーから取得しています。

カップケーキを注文してみましょう。エージェントの質問に答えてフレーバーを選び、注文を確定します。

> **顧客 ID をコピー** して下の欄に入力してください。初回の注文時に Sparkles が `ABCD2345` のような 8 文字の ID を発行します。この ID は後で使います。

    @lab.TextBox(customerID)

注文ダッシュボードで注文状況を確認します。ダッシュボードのアドレスは、 `CUPCAKE_MCP_URL` の `/mcp/` を `/dashboard` に置き換えたものです（ワークショップでは会場の画面にも表示されます）。注文のステータスが **ready** になれば準備完了です。ワークショップではカップケーキを受け取りに行きましょう。

![注文ダッシュボード](../images/05-dashboard.png)

✅ **チェックポイント 3.** 自分のエージェントで注文を最後まで完了し、本物のカップケーキを受け取れました。
