<div align="center">

<a href="https://nexional.com/?ref=github-org-readme">
  <img src="https://raw.githubusercontent.com/nexional-dev/.github/main/profile/banner.webp" alt="Nexional: AI agents that answer, sell and automate" width="100%">
</a>

### AI agents, automation and omnichannel messaging for businesses.

One inbox for WhatsApp, Instagram, Messenger, Telegram, email, webchat and voice.<br>
CRM, bookings, quotes, marketing and workflows in one place, with AI agents working on top.<br>
**REST API**, **MCP server** and **signed webhooks** on every plan, Free included.

[Website](https://nexional.com/?ref=github-org-readme) •
[Dashboard](https://app.nexional.com) •
[OpenAPI](https://api.nexional.com/v1/openapi.json) •
[Contact](mailto:hola@nexional.com)

</div>

```bash
# 1. Which contacts can this key see?
curl https://api.nexional.com/v1/contacts?limit=5 \
  -H "Authorization: Bearer $NEXIONAL_API_KEY"

# 2. Reply in an inbox conversation (on the same channel it came in through).
curl -X POST https://api.nexional.com/v1/conversations/CONVERSATION_ID/messages \
  -H "Authorization: Bearer $NEXIONAL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "text": "Hi! Your appointment for tomorrow at 10:00 is confirmed." }'
```

Base URL `https://api.nexional.com/v1`, key in `Authorization: Bearer` or `X-API-Key`. The business is always taken from the key, never from the request.

[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-275fba)](https://api.nexional.com/v1/openapi.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-3abedc)](#mcp-for-your-agents)
[![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1%20%2B%20PKCE-275fba)](#mcp-for-your-agents)
[![nexional.com](https://img.shields.io/badge/web-nexional.com-555)](https://nexional.com/?ref=github-org-readme)

## SDKs

| Language | Install | Repository |
|---|---|---|
| **TypeScript / JavaScript** | `npm install @nexional/sdk` | [nexional-dev/nexional-node](https://github.com/nexional-dev/nexional-node) |
| **Python** | `pip install nexional` | [nexional-dev/nexional-python](https://github.com/nexional-dev/nexional-python) |

```ts
import Nexional from "@nexional/sdk";

const nexional = new Nexional(); // reads NEXIONAL_API_KEY
for await (const contact of nexional.listContacts({ tag: "vip" })) {
  console.log(contact.name);
}
```

Both are generated from the public OpenAPI. They come with full types, automatic retries and pagination, idempotency keys on every create, typed errors and webhook signature verification.

## What you can do with the API

| Area | Endpoints | What it does |
|---|---|---|
| **Contacts** | `GET/POST /contacts` · `GET/PATCH /contacts/{id}` | Create and edit with optimistic concurrency; filter by tag, status and lead interest |
| **Inbox** | `/conversations` · `/conversations/{id}/messages` | Conversations from every channel in one format; replies respect the 24-hour window |
| **Bookings** | `/reservations` · `/reservations/availability` · `/reservations/{id}/cancel` | Real availability, create, reschedule and cancel appointments, services and resources |
| **CRM** | `/crm/opportunities` · `/crm/pipelines` · `/crm/opportunities/{id}/move` | Opportunities, pipelines and stages |
| **Quotes** | `/quotes` · `/quotes/templates` | Quotes calculated from templates, sent only when you ask |
| **Marketing** | `/marketing/posts` · `/marketing/metrics` | Posts for Instagram, Facebook, LinkedIn, Threads and TikTok: draft, submit for approval and schedule approved ones |
| **Workflows** | `/workflows` · `/workflows/{id}/runs` | Run manual workflows and follow their runs |
| **More** | `/leads` · `/incidents` · `/kb/documents` · `/connections` · `/stats/modules` | Qualified leads, incidents, knowledge base, channel status and metrics |

> [!TIP]
> `nxk_test_...` keys are free, use no quota and read from a **demo business** with fictional data. Writes are validated and answered as if they were real, but nothing is saved or sent: try everything without worrying.

## MCP for your agents

Nexional runs an [MCP](https://modelcontextprotocol.io) server at `https://mcp.nexional.com/mcp` (Streamable HTTP), with OAuth 2.1 (discovery, dynamic registration and PKCE) or an API key. Connect it to Claude, Cursor or any MCP client and your agent can read your business's inbox, CRM or bookings.

Reads are direct. Actions (post drafts, workflows…) arrive as **proposals** that a person approves in the Dashboard: your agent suggests, your team decides.

## Webhooks

Get events on your server as they happen, signed with HMAC-SHA256 in the `Nexional-Signature` header and retried automatically:

`contact.created` · `contact.updated` · `message.received` · `reservation.created` · `reservation.updated` · `reservation.confirmed` · `reservation.cancelled` · `reservation.no_show` · `incident.created` · `incident.closed` · `lead.qualified` · `marketing.post.published` · `marketing.post.failed`

## Scopes

Each key carries only the permissions it needs, and never more than the person who created it. If that person loses access, the key stops working.

<details>
<summary><strong>See all scopes</strong></summary>

<br>

| Read | Write |
|---|---|
| `contacts:read` · `inbox:read` · `crm:read` · `reservations:read` · `quotes:read` · `marketing:read` · `leads:read` · `incidents:read` · `kb:read` · `integrations:read` · `connections:read` · `stats:read` · `phone:read` · `web:read` | `contacts:write` · `inbox:write` · `crm:write` · `reservations:write` · `quotes:write` · `marketing:write` · `marketing:publish` · `workflows:run` · `workflows:write` |

</details>

## Get started

1. [Create your account](https://app.nexional.com) and go to **Empresa → Desarrolladores** (Business → Developers).
2. Create a test key (`nxk_test_...`) and run `export NEXIONAL_API_KEY=nxk_test_...`
3. Paste any of the snippets above, or install an SDK.

When you're ready, switch to an `nxk_live_...` key and you'll be working with your business's real data.

Errors have a stable shape, `{"detail": {"code", "message", "request_id"}}` · per-minute limit with `429` + `Retry-After` · monthly requests depend on your plan.

<div align="center">

<br>

[<kbd> <br> Start for free ➜ <br> </kbd>](https://app.nexional.com)
&nbsp;&nbsp;
[<kbd> <br> Discover Nexional ➜ <br> </kbd>](https://nexional.com/?ref=github-org-readme)

<br>

<sub>Made in Spain 🇪🇸 · <a href="mailto:hola@nexional.com">hola@nexional.com</a></sub>

</div>
