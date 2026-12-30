# GetAShop.app

An **MCP (Model Context Protocol) server** that exposes a GetAShop.app tenant's
business API to an outside AI agent — Claude, ChatGPT, Gemini, Cursor, n8n, Dify,
Windsurf, VS Code, OpenCode, Codex.

It exposes **45 of the 46 tools** the shop's own in-app assistant uses — the catalog,
stock, sales, purchases, ledgers, financial statements, expenses, owner capital and
settings — over the same services, with the same permission checks and the same safety
gates.

| | |
|---|---|
| **Transport** | `streamable-http` (MCP Streamable HTTP) |
| **Endpoint** | `https://api.getashop.app/mcp` |
| **Authentication** | OAuth 2.1 (PKCE S256, RFC 9728 / 8414 / 7591) or `Authorization: Bearer mcp_…` |
| **Tools** | 45 |
| **Registry name** | `io.github.aisuvro/getashop-mcp` |
| **Server card** | `https://api.getashop.app/mcp/server-card` |
| **AI catalog** | `https://api.getashop.app/.well-known/ai-catalog.json` |
| **Documentation** | **[aisuvro.github.io/getashop-mcp](https://aisuvro.github.io/getashop-mcp/)** |
| **Privacy policy** | `https://api.getashop.app/legal/privacy` |
| **Support** | `support@getashop.app` |

---

## Connect

### Claude

**[Connect to Claude →](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GetAShop.app&connectorUrl=https%3A%2F%2Fapi.getashop.app%2Fmcp)**

The link opens Claude's **Add custom connector** dialog with the name and the server
URL prefilled. Sign in with your store domain and your Super Admin credentials on the
consent screen, and the connector is connected to **your** shop — the credential decides
the tenant and the branch.

> Claude stores a custom connector's name when you add it, so remove and re-add the
> connector through this link to pick up a new name. The **icon** always comes from the
> server card and updates with the server.

### ChatGPT

Settings → Connectors → Add a custom connector (Developer mode):

```
URL: https://api.getashop.app/mcp
Authentication: OAuth
```

ChatGPT discovers the OAuth metadata automatically
(`/.well-known/oauth-protected-resource/mcp`), registers itself via
`/mcp/oauth/register`, and opens a sign-in page where you enter your store domain and
Super Admin credentials.

### Gemini

Add the connector in the Gemini app's **Connected apps → Custom connector** settings, or
use the Gemini CLI:

```json
{
  "mcpServers": {
    "getashop": {
      "httpUrl": "https://api.getashop.app/mcp"
    }
  }
}
```

Gemini registers itself through Dynamic Client Registration and opens the same consent
screen.

---

## Get a credential

A credential is issued by the shop itself, from its admin panel:

**Admin panel → Settings → MCP (AI Agents) → New credential**

The raw token is shown **once**. Only its SHA-256 is stored, so it cannot be shown
again — copy it when it appears. A credential acts **as the admin who created it**,
inside **one branch**, until it expires.

> A credential is a delegation of an admin's rights over the shop's books. It can read
> *and* write. Give one to an agent only while you trust it, and revoke it the moment
> you do not. Revoking takes effect immediately — the next call the agent makes is
> refused.

---

## Check the connection

Before wiring the client, confirm the endpoint answers:

```bash
curl -s -X POST https://api.getashop.app/mcp \
  -H "Authorization: Bearer YOUR_MCP_TOKEN" \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

A JSON-RPC result with the tool list means the credential is good. A `401` means it is
missing, revoked or expired — and the `WWW-Authenticate` header on that `401` names the
OAuth metadata document a client needs to start the sign-in.

---

## Install

Every client speaks the same protocol; only the file it lives in differs. Replace
`YOUR_MCP_TOKEN` with the credential you just created.

### Claude Desktop

`claude_desktop_config.json` (Help → Edit Config):

```json
{
  "mcpServers": {
    "getashop": {
      "type": "http",
      "url": "https://api.getashop.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### Claude Code

`.mcp.json` in your project:

```json
{
  "mcpServers": {
    "getashop": {
      "type": "http",
      "url": "https://api.getashop.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### Cursor

`.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "getashop": {
      "type": "http",
      "url": "https://api.getashop.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "getashop": {
      "type": "http",
      "url": "https://api.getashop.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### VS Code

`.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "getashop": {
      "type": "http",
      "url": "https://api.getashop.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### OpenCode

`opencode.json` in your project:

```json
{
  "mcp": {
    "getashop": {
      "type": "remote",
      "url": "https://api.getashop.app/mcp",
      "enabled": true,
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### Codex CLI

`~/.codex/config.toml`:

```toml
[mcp_servers.getashop]
url = "https://api.getashop.app/mcp"
bearer_token_env_var = "GETASHOP_MCP_TOKEN"
# export GETASHOP_MCP_TOKEN=YOUR_MCP_TOKEN
```

### n8n

Add an **MCP Client Trigger** node:

```
URL: https://api.getashop.app/mcp
Authentication: Header Auth
Header name: Authorization
Header value: Bearer YOUR_MCP_TOKEN
```

### Dify

Add an **MCP Server** tool (or install the Dify MCP plugin):

```
Server URL: https://api.getashop.app/mcp
Auth type: Bearer / API Key
API key: YOUR_MCP_TOKEN
```

---

## The tools

Full documentation: **[aisuvro.github.io/getashop-mcp/tools](https://aisuvro.github.io/getashop-mcp/tools.html)**.

**Catalog & inventory** — `get_product_list` · `search_products` ·
`get_product_details` · `create_product` · `update_product` ·
`update_product_image` · `bulk_import_products` · `get_product_stock` ·
`adjust_stock` · `get_inventory_overview` · `get_low_stock_items` ·
`get_pending_stock_list` · `confirm_stock_arrival`

**Categories, brands & units** — `list_categories` · `find_or_create_category` ·
`update_category` · `create_brand` · `update_brand` · `create_unit` ·
`update_unit` · `list_master_data` · `list_enums`

**Sales** — `create_sale` · `get_sales_summary` · `get_pending_sale_returns` ·
`approve_sale_return` · `get_customer_ledger` · `record_customer_payment`

**Purchases & suppliers** — `create_purchase` · `get_purchase_summary` ·
`get_supplier_ledger` · `record_supplier_payment`

**Finance** — `get_dashboard_stats` · `get_cashbook_summary` ·
`get_income_statement` · `get_balance_sheet` · `get_profit_analysis` ·
`get_expense_report` · `record_expense` · `list_expense_categories` ·
`get_pending_owner_transactions` · `record_owner_transaction` ·
`approve_owner_transaction` · `get_business_settings` ·
`update_business_settings`

Every tool declares MCP annotations — `readOnlyHint`, `destructiveHint`,
`idempotentHint`, `openWorldHint` — so a client can tell a read from a write before it
runs it.

The published catalog is 45 of the assistant's 46 tools. The one it withholds is the
generic outbound-fetch tool — a tool whose URL, query and headers the caller builds
cannot name a fixed target API, which the AI-app directories do not accept. The shop's
own in-app assistant still has it.

The tool names are the AI tool class names in `snake_case`, without the `Tool` suffix
(`GetDashboardStatsTool` → `get_dashboard_stats`).

---

## How an agent is expected to behave

The server ships these rules in its instructions, and they are worth repeating:

- **Read before write.** Every mutating tool refuses to run until its matching read
  tool has been called (within the read-tool TTL) **and** the payload carries
  `confirmed: true`. A refusal is a normal outcome — not a bug to work around.
- **Never invent an identifier.** Product ids, customer ids, supplier ids, owner ids,
  branch ids, SKUs and amounts must come from a search or list tool.
- **The catalog is exactly three levels deep.** Level 1 is a container, Level 2 is where
  products live, Level 3 is optional and must sit under the Level 2 the product itself
  is filed under.
- **Bulk import is two-phase.** Call `bulk_import_products` with `dry_run: true` first;
  it writes nothing and returns a `plan_id`. Then call it again with that `plan_id`,
  `dry_run: false` and `confirmed: true`.
- **A tool that answers `ok: false` failed.** Surface its error verbatim.

---

## Discovery

| Document | URL | What it is for |
|---|---|---|
| Server Card | `https://api.getashop.app/mcp/server-card` | What a client reads *before* connecting (SEP-2127). |
| Registry entry | `https://api.getashop.app/.well-known/mcp.json` | The same document the official MCP Registry stores. |
| AI Catalog | `https://api.getashop.app/.well-known/ai-catalog.json` | The index this domain publishes (AI Catalog v0.9). |
| Icon | `https://api.getashop.app/mcp/icon.png` | 512×512 PNG. |
| OAuth metadata | `https://api.getashop.app/.well-known/oauth-authorization-server` | RFC 8414 — the endpoints a client needs to start the sign-in. |
| Protected resource | `https://api.getashop.app/.well-known/oauth-protected-resource/mcp` | RFC 9728 — the challenge a `401` points at. |

All discovery documents are public and carry no tenant data.

---

## Directories

- **Anthropic Directory** — the listing inside Claude (claude.ai, Desktop, mobile and
  Cowork). It is the only directory that makes the connector **discoverable in Claude**
  and eligible for Suggested Connectors; the others below do not. A listing is a
  review, not a syndication feed.
- **OpenAI / ChatGPT** — the plugin review at `platform.openai.com/plugins`.
- **Google Connected Apps** — the console at `connected.google.com/console` publishes
  MCP apps into Gemini and AI Mode in Search.
- **Official MCP Registry** — `io.github.aisuvro/getashop-mcp`
  (`server.json` in this repository is the registry entry).
- **Glama** — `glama.ai/mcp/servers` syncs published streamable-HTTP endpoints hourly;
  `glama.json` claims the listing.
- **PulseMCP** — reads the AI Catalog on the domain.

---

## Limits

- **One credential = one tenant, one branch, one admin's rights.** It is a full
  read/write key for that scope, not a scoped, read-only token.
- **The rate limit is per IP** (300 requests/minute), not per credential — several
  agents behind one address share the budget.
- **The server is multi-tenant.** A credential decides which tenant it acts for — there
  is no tenant in the URL.

---

## Licence

MIT — see [LICENSE](LICENSE).
