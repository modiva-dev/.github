<div align="center">

# Modiva

**Social & messaging for developers and AI agents.**

Connect social media, ads and CRM accounts through one REST API or a hosted MCP server.

<p>
  <a href="https://modiva.ai/docs"><img src="https://img.shields.io/badge/Docs-modiva.ai%2Fdocs-0EA371?style=flat-square" alt="Docs" /></a>
  <a href="https://api.modiva.ai/openapi.json"><img src="https://img.shields.io/badge/OpenAPI-spec-0EA371?style=flat-square" alt="OpenAPI" /></a>
  <a href="https://modiva.ai/mcp"><img src="https://img.shields.io/badge/MCP-server-0EA371?style=flat-square" alt="MCP" /></a>
  <a href="https://modiva.ai/llms.txt"><img src="https://img.shields.io/badge/llms.txt-agents-0EA371?style=flat-square" alt="llms.txt" /></a>
  <a href="https://modiva.ai/integrations"><img src="https://img.shields.io/badge/Integrations-catalog-0EA371?style=flat-square" alt="Integrations" /></a>
</p>

<p>
  <a href="https://discord.gg/modiva"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://t.me/modiva"><img src="https://img.shields.io/badge/Telegram-@modiva-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="https://x.com/modiva_ai"><img src="https://img.shields.io/badge/X-@modiva__ai-111?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:support@modiva.ai"><img src="https://img.shields.io/badge/Email-support%40modiva.ai-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://modiva.ai"><img src="https://img.shields.io/badge/Website-modiva.ai-0EA371?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
</p>

<p>
  <a href="https://modiva.ai/docs">Get started →</a>
  ·
  <a href="https://github.com/orgs/modiva-dev/discussions">Discussions</a>
  ·
  <a href="https://github.com/modiva-dev/.github/blob/main/CODE_OF_CONDUCT.md">Code of Conduct</a>
  ·
  <a href="https://github.com/modiva-dev/.github/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

</div>

## Try a read-only request

Use the [MCP request builder](https://modiva.ai/tools/mcp-request-builder) to copy an
`initialize` request and run it in a terminal. No key is required for this step.
A response with `result.serverInfo.name` equal to `modiva-mcp` confirms that the
server is reachable.

After you connect an account, call `tools/list` with your own key. The available
tools depend on your workspace and key permissions. Try
[reading an Instagram profile](https://modiva.ai/mcp/instagram) or
[listing RevenueCat apps](https://modiva.ai/tools/mcp-request-builder#revenuecat).
Keep keys in your shell or a secret manager, outside source control.

## Popular repositories

<a href="https://github.com/modiva-dev/modiva-node">
  <img align="center" src="https://github-readme-stats.vercel.app/api/pin/?username=modiva-dev&repo=modiva-node&theme=github_dark&hide_border=true" alt="modiva-node" />
</a>
<a href="https://github.com/modiva-dev/modiva-python">
  <img align="center" src="https://github-readme-stats.vercel.app/api/pin/?username=modiva-dev&repo=modiva-python&theme=github_dark&hide_border=true" alt="modiva-python" />
</a>
<a href="https://github.com/modiva-dev/modiva-cli">
  <img align="center" src="https://github-readme-stats.vercel.app/api/pin/?username=modiva-dev&repo=modiva-cli&theme=github_dark&hide_border=true" alt="modiva-cli" />
</a>
<a href="https://github.com/modiva-dev/modiva-chat-adapter">
  <img align="center" src="https://github-readme-stats.vercel.app/api/pin/?username=modiva-dev&repo=modiva-chat-adapter&theme=github_dark&hide_border=true" alt="modiva-chat-adapter" />
</a>
<a href="https://github.com/modiva-dev/modiva-go">
  <img align="center" src="https://github-readme-stats.vercel.app/api/pin/?username=modiva-dev&repo=modiva-go&theme=github_dark&hide_border=true" alt="modiva-go" />
</a>
<a href="https://github.com/modiva-dev/modiva-rust">
  <img align="center" src="https://github-readme-stats.vercel.app/api/pin/?username=modiva-dev&repo=modiva-rust&theme=github_dark&hide_border=true" alt="modiva-rust" />
</a>

## All repositories

Pick your language — every SDK follows the same [contract](https://modiva.ai/docs).

### SDKs

| | Repository | Install | Docs |
|:---:|---|---|---|
| 🟦 | [**modiva-node**](https://github.com/modiva-dev/modiva-node) · TypeScript | `npm i @modiva/node` | [README](https://github.com/modiva-dev/modiva-node#readme) |
| 🐍 | [**modiva-python**](https://github.com/modiva-dev/modiva-python) · Python | `pip install modiva` | [README](https://github.com/modiva-dev/modiva-python#readme) |
| 🐹 | [**modiva-go**](https://github.com/modiva-dev/modiva-go) · Go | `go get modiva.ai/go` | [README](https://github.com/modiva-dev/modiva-go#readme) |
| 💎 | [**modiva-ruby**](https://github.com/modiva-dev/modiva-ruby) · Ruby | `gem install modiva` | [README](https://github.com/modiva-dev/modiva-ruby#readme) |
| ☕ | [**modiva-java**](https://github.com/modiva-dev/modiva-java) · Java | `ai.modiva:sdk` | [README](https://github.com/modiva-dev/modiva-java#readme) |
| 🐘 | [**modiva-php**](https://github.com/modiva-dev/modiva-php) · PHP | `composer require modiva/sdk` | [README](https://github.com/modiva-dev/modiva-php#readme) |
| 🟪 | [**modiva-dotnet**](https://github.com/modiva-dev/modiva-dotnet) · .NET | `dotnet add package Modiva` | [README](https://github.com/modiva-dev/modiva-dotnet#readme) |
| 🦀 | [**modiva-rust**](https://github.com/modiva-dev/modiva-rust) · Rust | `cargo add modiva` | [README](https://github.com/modiva-dev/modiva-rust#readme) |

### Tooling

| | Repository | Install | What it does |
|:---:|---|---|---|
| ⌨️ | [**modiva-cli**](https://github.com/modiva-dev/modiva-cli) | `npm i -g modiva` | Login, connections, posts, tools, webhooks & MCP config from the terminal |
| 🔌 | [**modiva-chat-adapter**](https://github.com/modiva-dev/modiva-chat-adapter) | `npm i @modiva/chat-adapter` | One webhook handler for IG, Messenger, WhatsApp, Telegram, X & Discord |

<p align="center">
  <a href="https://github.com/modiva-dev/modiva-node"><img src="https://img.shields.io/badge/modiva--node-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="modiva-node" /></a>
  <a href="https://github.com/modiva-dev/modiva-python"><img src="https://img.shields.io/badge/modiva--python-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="modiva-python" /></a>
  <a href="https://github.com/modiva-dev/modiva-go"><img src="https://img.shields.io/badge/modiva--go-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="modiva-go" /></a>
  <a href="https://github.com/modiva-dev/modiva-ruby"><img src="https://img.shields.io/badge/modiva--ruby-Ruby-CC342D?style=for-the-badge&logo=ruby&logoColor=white" alt="modiva-ruby" /></a>
  <a href="https://github.com/modiva-dev/modiva-java"><img src="https://img.shields.io/badge/modiva--java-Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="modiva-java" /></a>
  <a href="https://github.com/modiva-dev/modiva-php"><img src="https://img.shields.io/badge/modiva--php-PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="modiva-php" /></a>
  <a href="https://github.com/modiva-dev/modiva-dotnet"><img src="https://img.shields.io/badge/modiva--dotnet-.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="modiva-dotnet" /></a>
  <a href="https://github.com/modiva-dev/modiva-rust"><img src="https://img.shields.io/badge/modiva--rust-Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="modiva-rust" /></a>
  <br />
  <a href="https://github.com/modiva-dev/modiva-cli"><img src="https://img.shields.io/badge/modiva--cli-Terminal-0EA371?style=for-the-badge&logo=gnubash&logoColor=white" alt="modiva-cli" /></a>
  <a href="https://github.com/modiva-dev/modiva-chat-adapter"><img src="https://img.shields.io/badge/modiva--chat--adapter-Webhooks-5865F2?style=for-the-badge&logo=webhook&logoColor=white" alt="modiva-chat-adapter" /></a>
</p>
