## モジュール 1.4: 信頼できるレシート（10 分）

Sparkles のバックオフィスでは、すべての注文を毎回、整った JSON 形式で受け取る必要があります。これまでは、モデルにその形式で返すようお願いし、返ってきた内容を解析するしかありませんでした。Foundry 上の Claude は**構造化出力**に対応しています。API に JSON スキーマを渡すと、応答がそのスキーマに準拠することが保証されます。

### スキーマ

`sparkles-agent/receipt.py` を開いてください。スキーマには、レシートの項目として注文 ID、明細（フレーバーと数量）、合計金額（セント単位）、受け取り時刻が定義されています。次の 2 点に注目してください。

- API の呼び出しでは、 `output_config` にスキーマを渡しています。
- 回答が最初のコンテンツブロックに入っているとは限りません。Claude は先に思考ブロックを返すこともあるので、 `first_text()` は `content[0]` を直接参照せず、最初の `text` 型のブロックを選びます。

```python-notype
r = client.messages.create(
    model=os.environ["FOUNDRY_MODEL_DEPLOYMENT"],
    max_tokens=500,
    output_config={"format": {"type": "json_schema", "schema": RECEIPT_SCHEMA}},
    messages=[{"role": "user", "content": "Produce the receipt for ... " + order_text}],
)
return json.loads(first_text(r))
```

まずは単体で試してみましょう。

```
python receipt.py
```

スキーマに準拠したレシートオブジェクトが得られます。何度か実行しても、形式はぶれません。

### エージェントに組み込む

`agent.py` に `receipt` コマンドを追加します。エージェントは直前の応答を覚えておく必要があるため、 `last_reply` への代入は、最初のあいさつの直後とループの中の 2 か所にあります。以下のコードで 👈 1.4 の印がある箇所を編集するか、ファイル全体を以下のコードで置き換えてください。👈 の印は、変更が始まる行の末尾に付いています。

```python-notype
"""Sparkles - The Cupcake ordering agent"""

import asyncio
import json  # 👈 1.4
import os

from dotenv import load_dotenv

from agent_framework import Agent, MCPStreamableHTTPTool
from agent_framework.foundry import AnthropicFoundryClient

from receipt import make_receipt  # 👈 1.4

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

    # 4. Connect to the shop's knowledge base in Foundry IQ (policies)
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
    instructions += (
        "\n\nUse the cupcake-store tool for orders, stock, and order status. "
        "Use the cupcake-knowledge-base tool for store policies: hours, "
        "delivery, shipping, returns, allergens, loyalty, and bulk orders. "
        "Do not invent store information; look it up."
    )

    # 6. The agent, with two tool servers and a personality
    agent = Agent(
        client=chat_client,
        name="cupcake-agent",
        instructions=instructions,
        tools=[mcp_tool, knowledge_tool],
    )

    # 7. A session keeps the conversation history
    session = agent.create_session()
    print(banner)
    print("Type 'exit' to quit, or 'receipt' after ordering.\n")  # 👈 1.4

    response = await agent.run("hello", session=session)
    print(f"\033[1;35mSparkles:\033[0m\n{reply(response)}\n")
    last_reply = reply(response)  # 👈 1.4

    while True:
        user_input = input("\033[1;35mYou:\033[0m\n")
        if user_input.lower() in ("exit", "quit"):
            break
        if not user_input.strip():
            continue

        if user_input.lower() == "receipt":  # 👈 1.4
            receipt = make_receipt(last_reply)
            print("\n\033[1;32mReceipt (schema-valid):\033[0m")
            print(json.dumps(receipt, indent=2), "\n")
            continue

        response = await agent.run(user_input, session=session)
        last_reply = reply(response)  # 👈 1.4
        print(f"\n\033[1;35mSparkles:\033[0m\n{reply(response)}\n")

    await knowledge_tool.close()
    await mcp_tool.close()


if __name__ == "__main__":
    asyncio.run(main())
```

エージェントを実行し、注文を確定してから `receipt` と入力します。

> 顧客 ID を求められたら、 **@lab.Variable(customerID)** を使ってください。

✅ **チェックポイント 5.** 実際の注文から、毎回スキーマに準拠したレシートを取得できました。
