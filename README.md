# BuyerIntent MCP

[![BuyerIntent MCP server](https://glama.ai/mcp/servers/XingMXTeam/buyer-intent-mcp/badges/score.svg)](https://glama.ai/mcp/servers/XingMXTeam/buyer-intent-mcp)
[![BuyerIntent MCP connector](https://glama.ai/mcp/connectors/io.github.XingMXTeam/buyer-intent-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.XingMXTeam/buyer-intent-mcp)

> **Real-time B2B buyer, competitor-switching, paid bounty, and hiring leads for Claude Code, Cursor, Claude Desktop & autonomous sales agents.**

- **Hosted Streamable HTTP MCP Endpoint**: `https://maoxunxing.com/ai/api/buyer-intent-mcp/`
- **Live Web Console & Search Preview**: [https://maoxunxing.com/ai/buyer-intent/](https://maoxunxing.com/ai/buyer-intent/)
- **Official MCP Registry ID**: `io.github.XingMXTeam/buyer-intent-mcp`
- **Glama Directory**: [Connector](https://glama.ai/mcp/connectors/io.github.XingMXTeam/buyer-intent-mcp) · [Server](https://glama.ai/mcp/servers/XingMXTeam/buyer-intent-mcp)

---

## Why BuyerIntent MCP?

LLMs can search today's web, but they **cannot** query a deduplicated, hourly-accumulated 90-day ledger of verified 1st-person buyers asking for software alternatives, reacting to competitor pricing hikes, posting funded GitHub bounties, or hiring developers — nor know which lead sources actually convert.

BuyerIntent MCP continuously collects, filters out bots/seller pitches/politics, scores commercial buying intent (`0–99`), extracts budgets and named competitors, and compounds a **private Give-to-Get conversion outcome dataset** every time users log real outreach results.

### Verified Data Sources (Updated Hourly)
- **Hacker News** — 1st-person `Ask HN` buying/switching threads, switching/pricing comments, and monthly `Who is hiring?` / `Seeking Freelancer` posts
- **GitHub Issues & Bounties** — Open maintainer-funded bounties, `alternative to` issues, commercial support asks, and developer hiring posts
- **StackExchange SoftwareRecs** — Pure software buying requests (with unanswered first-mover detection)
- **RemoteOK** — Live remote engineering, AI, and SaaS hiring roles with budget ranges

---

## Quick Install (Zero Local Build Required)

### Claude Code
```bash
# Free preview (2 full unredacted leads/query, zero signup):
claude mcp add --transport http buyer-intent https://maoxunxing.com/ai/api/buyer-intent-mcp/

# Pro ($29/mo) or Give-to-Get Contributor key:
claude mcp add --transport http buyer-intent https://maoxunxing.com/ai/api/buyer-intent-mcp/ \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "buyer-intent": {
      "url": "https://maoxunxing.com/ai/api/buyer-intent-mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```
*(Omit `headers` for instant unauthenticated Free Preview.)*

---

## Available MCP Tools (4 Non-Overlapping Tools)

| Tool | Purpose | Key Parameters |
| :--- | :--- | :--- |
| `search_buyer_leads` | Search live 1st-person buying, switching, hiring, and bounty leads | `query`, `intentType`, `category`, `sinceHours`, `minScore`, `limit` |
| `get_competitor_switching_signals` | Find buyers actively looking to leave or replace a specific competitor (e.g. `Datadog`, `Shopify`, `Claude`, `Jira`, `HubSpot`) | `competitor` (required), `sinceHours`, `limit` |
| `get_intent_market_trends` | Query accumulated daily time-series intent volume, top complained-about competitors & conversion flywheel stats | `days` |
| `report_lead_outcome` | **Give-to-Get Flywheel**: log real outcome (`replied`, `booked_call`, `closed_deal`, `irrelevant`) and instantly receive a signed 24h Contributor API key (+5 unlocked leads/query & 14-day history) | `leadId`, `outcome`, `dealValueUsd`, `pitchAngle`, `notes` |

---

## Pricing & Give-to-Get Flywheel

- **Free Preview ($0)**: No API key required. Returns **2 full unredacted leads/query** (with direct buyer handles & thread URLs) + redacted previews for additional matches + 7-day trend summary.
- **Give-to-Get Contributor ($0)**: Call `report_lead_outcome` on any lead you contacted or reviewed to earn an instant **24-hour Contributor key** (`7 full leads/query` + `14-day history`).
- **BuyerIntent MCP Pro ($29/month)**: Up to **50 full unredacted leads/query**, full **90-day historical switching database**, direct URLs & author handles, and **1-click CSV export** via the web console. Subscribe via [Stripe Checkout ($29/mo)](https://buy.stripe.com/28E14n8mN5pRdzc1L26AM0b) or preview live at [https://maoxunxing.com/ai/buyer-intent/](https://maoxunxing.com/ai/buyer-intent/).

---

## License

MIT — see [LICENSE](./LICENSE).
