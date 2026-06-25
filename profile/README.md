<div align="center">

# Modiva

**Social & messaging for developers and AI agents.**

[![Docs](https://img.shields.io/badge/docs-modiva.ai-0EA371)](https://modiva.ai/docs)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-0EA371)](https://api.modiva.ai/openapi.json)
[![MCP](https://img.shields.io/badge/MCP-mcp.modiva.ai-0EA371)](https://mcp.modiva.ai/v1)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord)](https://discord.gg/modiva)
[![Telegram](https://img.shields.io/badge/Telegram-@modiva-26A5E4?logo=telegram)](https://t.me/modiva)

</div>

One unified API and MCP server over **94 social & ads integrations** — auth, retries,
pagination, idempotency, and the full tool surface in every language.

```ts
import { Modiva } from "@modiva/node";

const modiva = new Modiva();
await modiva.social.posts.create({
  connectionId: "conn_123",
  text: "Hello from Modiva 👋",
});
```

**[Get started →](https://modiva.ai/docs)** · **[OpenAPI spec](https://api.modiva.ai/openapi.json)** · **[MCP server](https://mcp.modiva.ai/v1)** · **[llms.txt](https://modiva.ai/llms.txt)**
