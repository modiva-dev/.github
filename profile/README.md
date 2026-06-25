<div align="center">

# Modiva

**Social & messaging API for developers and AI agents.**

One unified API and MCP server over **94 social & ads integrations** — auth, retries,
pagination, idempotency and the full tool surface, handled for you in every language.

[![Docs](https://img.shields.io/badge/docs-modiva.ai-0EA371)](https://modiva.ai/docs)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-0EA371)](https://api.modiva.ai/openapi.json)
[![MCP](https://img.shields.io/badge/MCP-mcp.modiva.ai-0EA371)](https://modiva.ai/docs#mcp)
[![Discord](https://img.shields.io/discord/0?label=Discord&logo=discord&color=5865F2)](https://discord.gg/modiva)
[![Telegram](https://img.shields.io/badge/Telegram-@modiva-26A5E4?logo=telegram)](https://t.me/modiva)
[![License](https://img.shields.io/badge/license-MIT-blue)](https://github.com/modiva-dev)

</div>

---

## What is Modiva?

Modiva gives you a single typed client for posting, reading comments and messages,
pulling analytics, and running any provider tool across 94 networks — without learning
94 different APIs. The same surface is exposed three ways:

- **REST API** — `https://api.modiva.ai/v1`
- **MCP server** — `https://mcp.modiva.ai/v1`, drop-in for Claude, Cursor and any MCP client
- **Hand-written SDKs** — idiomatic clients in 8 languages, all built to one [SDK contract](https://modiva.ai/docs)

## SDKs & tooling

| Language / Tool | Package | Install | Repo |
|-----------------|---------|---------|------|
| **Node / TypeScript** | `@modiva/node` | `npm install @modiva/node` | [modiva-dev/node](https://github.com/modiva-dev/node) |
| **Python** | `modiva` | `pip install modiva` | [modiva-dev/python](https://github.com/modiva-dev/python) |
| **Go** | `modiva.ai/go` | `go get modiva.ai/go` | [modiva-dev/go](https://github.com/modiva-dev/go) |
| **Ruby** | `modiva` | `gem install modiva` | [modiva-dev/ruby](https://github.com/modiva-dev/ruby) |
| **Java** | `ai.modiva:sdk` | `implementation "ai.modiva:sdk:0.1.0"` | [modiva-dev/java](https://github.com/modiva-dev/java) |
| **PHP** | `modiva/sdk` | `composer require modiva/sdk` | [modiva-dev/php](https://github.com/modiva-dev/php) |
| **.NET** | `Modiva` | `dotnet add package Modiva` | [modiva-dev/dotnet](https://github.com/modiva-dev/dotnet) |
| **Rust** | `modiva` | `cargo add modiva` | [modiva-dev/rust](https://github.com/modiva-dev/rust) |
| **Chat adapter** | `@modiva/chat-adapter` | `npm install @modiva/chat-adapter` | [modiva-dev/chat-adapter](https://github.com/modiva-dev/chat-adapter) |
| **CLI** | `modiva` | `npm install -g modiva` | [modiva-dev/cli](https://github.com/modiva-dev/cli) |

Every SDK follows the same [SDK contract](https://modiva.ai/docs): env-var config
(`MODIVA_API_KEY`, `MODIVA_BASE_URL`), Bearer auth, a shared error taxonomy, automatic
retries with backoff, auto-pagination, idempotency keys on writes, and webhook
signature verification.

## Quickstart

```ts
import { Modiva } from "@modiva/node";

const modiva = new Modiva(); // reads MODIVA_API_KEY

const accounts = await modiva.connections.list();

await modiva.social.posts.create({
  connectionId: accounts[0].id,
  text: "Hello from Modiva 👋",
});
```

```python
import modiva

client = modiva.Modiva()  # reads MODIVA_API_KEY
client.social.posts.create(connection_id="conn_123", text="Hello from Modiva 👋")
```

## Build with AI agents

Modiva is MCP-native. Point any MCP client at the server and your agent can connect
accounts, publish, and pull analytics across all 94 integrations:

```bash
npx -y mcp-remote https://mcp.modiva.ai/v1
```

## Resources

- 📚 **Docs** — https://modiva.ai/docs
- 🔌 **MCP server** — https://mcp.modiva.ai/v1
- 📄 **OpenAPI spec** — https://api.modiva.ai/openapi.json
- 🤖 **llms.txt** (for coding agents) — https://modiva.ai/llms.txt
- 🧩 **Integrations catalog** — https://modiva.ai/integrations

## Community

- 💬 **Discord** — https://discord.gg/modiva
- 📣 **Telegram** — https://t.me/modiva
- 🐛 **GitHub Discussions** — open an issue on any repo, or ask in [Discussions](https://github.com/orgs/modiva-dev/discussions)

We follow the [Contributor Covenant](./CODE_OF_CONDUCT.md). See [CONTRIBUTING](./CONTRIBUTING.md)
before opening a pull request.

<div align="center">
<sub>Built by the Modiva team · <a href="https://modiva.ai">modiva.ai</a> · MIT licensed</sub>
</div>
