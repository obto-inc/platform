<p align="center">
  <img src="https://imagedelivery.net/QjC6mNbtigBMadjlj3Sh_w/f2b5d615-b31e-4f3c-fbea-bc0ab8569400/mobilecard" alt="OBTO" width="80" />
</p>

<h1 align="center">OBTO — The Glass Box AI Platform</h1>

<p align="center">
  <strong>The first MCP-native platform where AI agents deploy production applications.</strong><br/>
  Describe what you want. The AI builds it and deploys it. You get a live URL.
</p>

<p align="center">
  <a href="https://www.obto.co">Website</a> · <a href="https://docs.obto.co">Docs</a> · <a href="https://www.obto.co/site/ob/terms">Terms</a> · <a href="https://www.obto.co/site/ob/privacy">Privacy</a>
</p>

---

## What is OBTO?

OBTO is a full-stack deployment platform built for the age of AI agents. Connect it to **Claude**, **GPT**, **Codex**, or any MCP-compatible model. Describe what you want in plain language. The AI writes the code, provisions the database, and deploys your application to a live URL — all in the same conversation.

No code editor. No terminal. No hosting setup. Full-stack. Not a wrapper over Vercel and Supabase — real backend, real infrastructure, one platform.

OBTO Inc. was founded in 2015. The platform has been running production workloads since 2019 — today it serves 300M+ monthly requests across 150+ institutions.

---

## Quick Start

### 1. Sign Up
Go to [obto.co/site/ob/signup](https://www.obto.co/site/ob/signup) and continue with Google. Your OBTO workspace is created automatically.

### 2. The MCP Endpoint
Everyone uses the same endpoint: `https://app.obto.co/ms/mcp`. Signing in with OAuth identifies you and your workspace; there is no personal URL and no API key to copy.

### 3. Teach Your AI Client — plugin or skill file

**Install the plugin (recommended where supported).** This repository is itself the plugin marketplace — one URL, nothing else to configure:

**Claude Code / Claude Cowork**
```
/plugin marketplace add obto-inc/platform
/plugin install obto@obto
```
Installs the OBTO MCP server connection plus nine task skills (build loop, deploys & large files, media upload, memory, MCP extension, Postgres database, reviewer feedback, troubleshooting, platform boundary). Details: [`plugins/obto`](./plugins/obto/).

**OpenAI Codex**
```bash
codex plugin marketplace add obto-inc/platform
codex plugin add obto@obto
codex mcp login obto
```
Same marketplace, same skills; `codex mcp login obto` completes the Google OAuth sign-in in your browser. The Codex package is [`plugins/obto-codex`](./plugins/obto-codex/).

**Use the skill files directly (every other harness).** The skills are plain-markdown `SKILL.md` folders — portable to any agent harness that reads skills or instruction files:

| Client | What to use |
|--------|------------------------|
| **Claude Desktop** | Add [`SKILL.md`](./SKILL.md) to your project's knowledge or attach as a file |
| **Cursor** | Place [`SKILL.md`](./SKILL.md) in your workspace root or `.cursor/skills/` |
| **VS Code (Copilot)** | Place [`SKILL.md`](./SKILL.md) in your workspace root |
| **AntiGravity** | Place [`SKILL.md`](./SKILL.md) in your workspace's `.agent/skills/` directory |
| **OpenCode & other agent harnesses** | Copy the [`plugins/obto/skills/`](./plugins/obto/skills/) folders into your harness's skills directory, or use the single-file [`SKILL.md`](./SKILL.md) |

### 4. Connect to Your AI Client
Add your MCP server URL to your AI client's MCP configuration:

**Claude Desktop** — Go to Settings → MCP Servers → Add your OBTO endpoint URL. Claude will redirect you to authenticate via OAuth. Allow it.

**Claude Web** — In a project, add the MCP server URL. Authorize when prompted.

**Cursor / VS Code** — Add the MCP server configuration to your settings.

### 5. Build
Type what you want. The AI handles the rest.

```
"Build me a landing page for my coffee shop with a menu, gallery, and contact form."
```

Your app will be live at `yourapp.obto.co`.

---

## What Does the Skill File Do?

The [`SKILL.md`](./SKILL.md) file is a set of instructions that teaches AI models how to build and deploy applications on OBTO. It covers:

- **Platform architecture** — How OBTO stores code as database artifacts (no filesystem)
- **Deployment order** — Backend first, frontend last
- **Collection types** — Pages, JavaScript modules, stylesheets, routes, server scripts
- **The `xe.` pattern** — How backend services call each other
- **MCP tool routing** — Which tool to use for each operation
- **Full-stack examples** — Complete contact form deployment walkthrough

Without this skill file, the AI won't know OBTO's conventions and will produce code that doesn't deploy correctly. With it, the AI becomes an autonomous developer on your OBTO instance.

Where your client supports plugins (Claude Code, Claude Cowork, Codex), prefer the plugin — the same doctrine split into nine auto-loading task skills, with the MCP connection preconfigured.

---

## Supported AI Clients

| Client | MCP Support | Status |
|--------|------------|--------|
| Claude Code / Claude Cowork | ✅ Native plugin | Fully supported (plugin + skills) |
| Claude Web | ✅ Native | Fully supported |
| Claude Desktop | ✅ Native | Fully supported |
| Cursor | ✅ Native | Fully supported |
| VS Code (GitHub Copilot) | ✅ Native | Supported |
| AntiGravity | ✅ Native | Fully supported |
| OpenAI Codex | ✅ Plugin via MCP | Supported |
| OpenCode & other skill-compatible harnesses | ✅ Via MCP + skill files | Supported |

---

## Pricing, Small-Team App Hosting & Included Channels

OBTO is built for solo builders and small teams (2–25+ people) who want managed full-stack hosting for AI-built apps without per-seat fees or AI token markups:

| Plan | Monthly Price | Live Apps | Per-Seat Fee | Included Infrastructure & Channels |
| --- | --- | --- | --- | --- |
| **Free** | **$0/mo** (no credit card) | 1 live app | **$0/seat** | Managed Postgres, built-in user login, file storage, **$6 onboarding AI credits**, Slack, Microsoft Teams & WhatsApp, full MCP access |
| **Starter** | **$19/mo** | 2 live apps | **$0/seat** | Everything in Free + custom domains, $10/mo browser AI credits |
| **Team** | **$49/mo** | **5 live apps** (+$8/extra app) | **$0/seat** (unlimited members) | Everything in Starter + roles & audit trails, $25/mo shared AI credits, email support |
| **Business** | **$149/mo** | 20 live apps (+$6/extra app) | **$0/seat** | Everything in Team + $60/mo shared AI credits, priority support |
| **Enterprise** | Custom | Unlimited / self-hosted K8s | Custom | VPC / self-hosted Kubernetes & dedicated SLA |

- **No per-seat tax:** Add 5 or 100 employees to your internal CRM, booking portal, or IT helpdesk — the monthly fee stays flat by deployed app count.
- **BYOK at 0% markup + 0 OBTO AI credits over MCP:** Plug in Claude, ChatGPT, Cursor, or Codex over MCP (`https://app.obto.co/ms/mcp`), or bring your own Anthropic, OpenAI, OpenRouter, or DeepSeek API key at 0% markup.
- **Two-way GitHub sync:** Keep full source ownership in your own GitHub repository.
- **Slack, Microsoft Teams & WhatsApp included on every plan:** Build internal ops and IT helpdesk apps with team messaging channels included even on Free ($0/mo).

Guides: [App hosting for small teams ($49/mo for 5 apps)](https://www.obto.co/site/ob/app-hosting-for-small-teams) · [No per-seat fees & BYOK (0% markup)](https://www.obto.co/site/ob/no-per-seat-app-hosting) · [Internal IT helpdesk with Slack, Teams & WhatsApp](https://www.obto.co/site/ob/internal-it-helpdesk) · [Free AI app hosting (no credit card)](https://www.obto.co/site/ob/free-ai-app-hosting)

---

## Agent Discovery & Google A2A

OBTO publishes machine-readable discovery endpoints alongside the remote MCP server (`3.5.155`):

- **MCP Server Card:** [`https://www.obto.co/.well-known/mcp.json`](https://www.obto.co/.well-known/mcp.json)
- **Official MCP Registry:** `co.obto/obto` (`3.5.155`) at [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/?q=obto)
- **Google A2A Agent Card (v1.0 & v0.3):** [`https://www.obto.co/.well-known/agent-card.json`](https://www.obto.co/.well-known/agent-card.json) -> [`POST https://www.obto.co/api/ob_www/a2a`](https://www.obto.co/site/ob/a2a-agent-protocol)
- **OpenAPI, API Catalog & Auth Reference:** [`/.well-known/openapi.json`](https://www.obto.co/.well-known/openapi.json) · [`/.well-known/api-catalog`](https://www.obto.co/.well-known/api-catalog) · [`/.well-known/ai-catalog.json`](https://www.obto.co/.well-known/ai-catalog.json) · [`/.well-known/auth.md`](https://www.obto.co/.well-known/auth.md) · [`/llms.txt`](https://www.obto.co/llms.txt)

---

## Links

- **Website:** [obto.co](https://www.obto.co)
- **Getting Started:** [obto.co/site/ob/getting-started](https://www.obto.co/site/ob/getting-started)
- **Google A2A on OBTO:** [obto.co/site/ob/a2a-agent-protocol](https://www.obto.co/site/ob/a2a-agent-protocol)
- **Book a Demo:** [obto.co/site/ob/book-a-demo](https://www.obto.co/site/ob/book-a-demo)
- **Documentation:** [docs.obto.co](https://docs.obto.co)
- **Terms of Service:** [obto.co/site/ob/terms](https://www.obto.co/site/ob/terms)
- **Privacy Policy:** [obto.co/site/ob/privacy](https://www.obto.co/site/ob/privacy)
- **Responsible Use:** [obto.co/site/ob/responsible-use](https://www.obto.co/site/ob/responsible-use)
- **Contact:** [dev@obto.co](mailto:dev@obto.co)

---

## License

This project is licensed under the [Apache License 2.0](./LICENSE).

© 2026 OBTO Inc. All rights reserved.
