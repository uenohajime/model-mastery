## モジュール 1.3: Foundry IQ で知識を持たせる（15 分）

### 答えられない質問を見つける

エージェントを実行し、次の 2 つの質問をします。

1. `What flavors do you have today?` （今日はどんなフレーバーがありますか？） 店舗のツールを呼び出して回答します。
2. `Do you bake with tree nuts?` （お菓子作りに木の実類を使っていますか？） 回答できないことを伝えてきます。

同じエージェント、同じセッションでも、一方には答えられ、もう一方には答えられません。ツールはありますが、店舗の方針には対応していないからです。店舗の方針は文書にまとめられています。このモジュールでは、**Foundry IQ** を通じてエージェントがその文書を参照できるようにします。

> **Foundry IQ とは？** Azure AI Search を基盤とする、Microsoft Foundry のマネージドな知識レイヤーです。講師が Sparkles の店舗情報（営業時間、配達、返品、アレルゲン、ポイント制度、大口注文のルール）をナレッジベースに登録しています。Foundry IQ のナレッジベースはそれぞれ **MCP エンドポイント** を公開します。エージェントから見れば、モジュール 1.2 で接続したものと同じ種類のツールサーバーがもう 1 つあるだけです。

### ナレッジベースを追加する

`.env` には、ナレッジベース用の次の 3 行がすでにあります。

```
AZURE_SEARCH_ENDPOINT="https://<service>.search.windows.net"
AZURE_SEARCH_QUERY_KEY="<query key>"
KNOWLEDGE_BASE_NAME="cupcake-store-kb"
```

2 つ目の MCP ツールを追加し、ナレッジベースの MCP エンドポイントを指定して、Azure AI Search のクエリキーをヘッダーに渡します。以下のコードを参考に、 `agent.py` の 👈 1.3 の印がある箇所を編集するか、ファイル全体を以下のコードで置き換えてください。👈 の印は、変更が始まる行の末尾に付いています。

```python-notype
"""Sparkles - The Cupcake ordering agent"""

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

    # 3. Connect to the Cupcake Store MCP server (orders, stock)
    mcp_tool = MCPStreamableHTTPTool(
        name="cupcake-store",
        url=os.environ["CUPCAKE_MCP_URL"],
    )
    await mcp_tool.connect()

    # 4. Connect to the shop's knowledge base in Foundry IQ (policies)  👈 1.3
    search_endpoint = os.environ["AZURE_SEARCH_ENDPOINT"].rstrip("/")
    search_key = os.environ["AZURE_SEARCH_QUERY_KEY"]
    kb_name = os.environ.get("KNOWLEDGE_BASE_NAME", "cupcake-store-kb")
    knowledge_tool = MCPStreamableHTTPTool(
        name="cupcake-knowledge-base",
        url=f"{search_endpoint}/knowledgebases/{kb_name}/mcp?api-version=2026-08-01-preview",
        header_provider=lambda _: {"api-key": search_key},
        load_prompts=False,
    )
    await knowledge_tool.connect()

    # 5. Persona and welcome banner come from the MCP server
    instructions = await mcp_tool.get_prompt("agent_instructions")
    banner = await mcp_tool.get_prompt("welcome_banner")
    instructions += (  # 👈 1.3
        "\n\nUse the cupcake-store tool for orders, stock, and order status. "
        "Use the cupcake-knowledge-base tool for store policies: hours, "
        "delivery, shipping, returns, allergens, loyalty, and bulk orders. "
        "Do not invent store information; look it up."
    )

    # 6. The agent, now with two tool servers and a personality
    agent = Agent(
        client=chat_client,
        name="cupcake-agent",
        instructions=instructions,
        tools=[mcp_tool, knowledge_tool],  # 👈 1.3
    )

    # 7. A session keeps the conversation history
    session = agent.create_session()
    print(banner)
    print("Type 'exit' to quit.\n")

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

    await knowledge_tool.close()  # 👈 1.3
    await mcp_tool.close()


if __name__ == "__main__":
    asyncio.run(main())
```

### ツールを選ぶ様子を確認する

`python agent.py` を実行し、次の順で質問します。

1. `Do you bake with tree nuts?` （お菓子作りに木の実類を使っていますか？）
2. `What flavors do you have today?` （今日はどんなフレーバーがありますか？）
3. `My order arrived squashed. What can I do?` （届いた商品がつぶれていました。どうすればいいですか？）
4. `I need 30 cupcakes for a party on Saturday. Anything I should know?` （土曜日のパーティーにカップケーキが 30 個必要です。何か注意点はありますか？）

質問 1 は、先ほど答えられなかった質問です。質問 1、3、4 にはナレッジベースを、質問 2 には店舗のツールを使います。この振り分けはコードに書かれていません。Claude が 2 つのツールの説明を読み、質問ごとに使い分けます。質問 4 では、大口注文のルール（72 時間前までの連絡、代金の 50% の前払い）が示されるはずです。モジュール 1.6 で使うので覚えておきましょう。

回答を情報源と照らし合わせるには、VS Code で `foundry-iq/docs/cupcake-store-info.md` を開きます。これはナレッジベースの元になった文書です。

### ツールが増えたときに役立つツール検索

エージェントは、2 つのツールサーバーを使い分けられるようになりました。実際の店舗ではツールが数十種類に増えることもあります。リクエストのたびにすべてのツールを渡すと、コンテキストを消費し、モデルが誤ったツールを選ぶ可能性も高まります。**ツール検索**を使えば、ツールを最初からすべて渡さず、Claude が必要なものを探せます。

`exit` と入力してエージェントを停止します。 **`toolsearch.py` を開き** 、 **`CATALOG`** を確認してください。12 個のツールがあり、それぞれに名前と 1 行の説明が付いています。

- **`defer_loading`** を設定すると、最初は 12 個とも Claude のコンテキストに含まれず、質問のたびにすべてのツールを読む必要がなくなります。
- Claude は検索ツールだけを持った状態で開始し、質問に必要なツールだけを読み込みます。

```
python toolsearch.py "How many loyalty points does Priya have?"
```

このコマンドは「Priya はポイントをいくつ持っていますか？」と質問します。出力は 3 行で、Claude が何を検索したか、検索でどのツールが返されたか、そのうちどれを呼び出したかが表示されます。 `Is the shop open on Sunday?` （日曜日も営業していますか？）など、別の質問を試して、異なるツールが選ばれることを確認してください。

✅ **チェックポイント 4.** エージェントが店舗の文書を参照して方針に関する質問に答え、指示されなくても適切なサーバーを選び、12 個すべてをコンテキストに入れなくても必要なツールを見つけられました。

> 実務でも同じ構成を使えます。店舗の文書を、自社の製品ドキュメント、サポートの手順書、契約書などに置き換えるだけです。
