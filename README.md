# MuniMCP — US Municipal Building Permits MCP & REST API

[![MuniMCP MCP connector](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits/badges/score.svg)](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits)

Hosted Streamable-HTTP Model Context Protocol (MCP) server and REST gateway providing unified, normalized access to US municipal building permits, contractor records, and council/zoning agendas across **200 US municipalities (all 50 states + DC)** spanning **Tyler EnerGov (76)**, **ArcGIS FeatureServer/MapServer (68)**, **Socrata Open Data (36)**, **Accela Citizen Access (11)**, **CKAN DataStore (5)**, **OpenDataSoft (3)**, and **Carto SQL (1)**.

- **Website & Live Browser Search:** https://munimcp.com
- **All 200 Covered Jurisdictions:** https://munimcp.com/jurisdictions
- **50-State & DC Hubs:** https://munimcp.com/states
- **Portal Platform API Guides:** https://munimcp.com/platforms
- **Commercial Use Cases:** https://munimcp.com/use-cases
- **Streamable-HTTP MCP Endpoint:** `https://munimcp.com/v1/mcp/municipal_permits_v1`
- **Live Canary Fleet Health:** https://munimcp.com/v1/health/fleet
- **LLM Directory Manifest:** https://munimcp.com/llms.txt
- **Support:** `support@munimcp.com`

## Quick Start (Zero-Config Free Preview)

Unauthenticated callers receive **10 preview calls/day per IP** (up to 3 rows per call; dark-portal `contractor_license` and `source_url` fields are redacted in preview mode). Starter and Pro keys unlock full unredacted records, statewide fan-out, and higher monthly quotas.

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "munimcp": {
      "url": "https://munimcp.com/v1/mcp/municipal_permits_v1"
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

With an optional Bearer API key:

```json
{
  "mcpServers": {
    "munimcp": {
      "url": "https://munimcp.com/v1/mcp/municipal_permits_v1",
      "headers": {
        "Authorization": "Bearer pmcp_live_YOUR_API_KEY"
      }
    }
  }
}
```

## MCP Tool Reference

All query tools emit normalized `PermitRecord` objects (`jurisdiction_id`, `city`, `state`, `chassis`, `permit_number`, `permit_type`, `status`, `work_description`, `address`, `zip_code`, `issued_date`, `estimated_cost`, `contractor_business_name`, `contractor_license`, `source_url`).

| Tool | Cost | Annotations | Arguments |
| --- | --- | --- | --- |
| `list_jurisdictions` | Free (`$0`) | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `state_code`, `query`, `chassis`, `status`, `has_valuation`, `limit`, `offset` — paginated/filterable directory ranked by metro population with live S1–S7 canary status |
| `search_permits` | Preview / Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_id` or `city` (+ `state_code`), `query`, `contractor`, `issued_after`, `issued_before`, `min_estimated_cost`, `permit_type`, `limit` (`1–50`), `offset` |
| `search_permits_by_state` | Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `state_code` or `jurisdiction_ids` (<= 8), `query`, `contractor`, `issued_after`, `issued_before`, `min_estimated_cost`, `permit_type`, `max_jurisdictions` (`1–8`), `jurisdiction_offset`, `limit_per_jurisdiction` (`1–15`) |
| `get_permit_detail` | Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_id` *(string, required)*, `permit_id` *(string, required)* |
| `request_portal_coverage` | Free (`$0`) | `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_name`, `state_code`, `portal_url` *(HTTPS URL)*, `use_case` |

## Additional Feeds & Push Alerts

- **Granicus Legistar Council & Zoning Agendas (`32` Metros):** City Council, Planning Commission, and Land Use dockets sync automatically every 6 hours into `/jurisdictions/<slug>` HTML pages, `.md` mirrors, and alert matching.
- **Keyword Email Digests (`$0` Free) & Webhook / Slack Push (`Starter` / `Pro`):** Subscribe per city at `POST https://munimcp.com/alerts/subscribe` (attach an HTTPS JSON or Slack `webhook_url` with a paid `pmcp_live_...` API key).

## Pricing Tiers

| Tier | Price | Quota | Details |
| --- | --- | --- | --- |
| **Free Preview** | `$0/mo` | `10` calls/day per IP | Up to `3` rows/call; dark-portal `source_url` & `contractor_license` redacted |
| **Starter** | `$29/mo` | `2,500` calls/mo | Full unredacted rows, `8`-city state search, Webhook/Slack alerts & instant API key via [Stripe Checkout](https://munimcp.com/v1/billing/upgrade?tier=starter) |
| **Pro** | `$199/mo` | `25,000` calls/mo | High-volume agent workloads + priority city onboarding via [Stripe Checkout](https://munimcp.com/v1/billing/upgrade?tier=pro) |
