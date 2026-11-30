# MuniMCP — US Municipal Building Permits MCP & REST API

[![MuniMCP MCP connector](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits/badges/score.svg)](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits)

Hosted Streamable-HTTP Model Context Protocol (MCP) server and REST gateway providing unified, normalized access to US municipal building permits and inspections across **175 US municipalities** (47 states + DC) spanning **Socrata Open Data**, **Tyler EnerGov**, **ArcGIS FeatureServer/MapServer**, **Accela Citizen Access**, **CKAN DataStore**, **Carto SQL**, and **OpenDataSoft**.

- **Website & Directory:** https://munimcp.com ([All 175 Jurisdictions](https://munimcp.com/jurisdictions))
- **Streamable-HTTP MCP Endpoint:** `https://munimcp.com/v1/mcp/municipal_permits_v1`
- **Live Canary Fleet Health:** https://munimcp.com/v1/health/fleet
- **LLM Directory Manifest:** https://munimcp.com/llms.txt
- **Support:** `support@munimcp.com`

## Quick Start (Zero-Config Free Preview)

Unauthenticated callers receive **10 preview calls/day per IP** (up to 3 rows per call; dark-portal `contractor_license` and `source_url` fields are redacted in preview mode). Starter and Pro keys unlock full unredacted records and higher monthly quotas.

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
| `list_jurisdictions` | Free (`$0`) | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | *(none)* — returns all active jurisdictions, chassis badges, and live S1–S7 canary status |
| `search_permits` | Preview / Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_id` *(string, required)*, `query` *(string, optional)*, `issued_after` *(YYYY-MM-DD, optional)*, `issued_before` *(YYYY-MM-DD, optional)*, `min_estimated_cost` *(number >= 0, optional)*, `permit_type` *(string, optional)*, `limit` *(int `1–50`, default `10`)*, `offset` *(int `>= 0`, default `0`)* |
| `search_permits_by_state` | Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `state_code` *(2-letter US state/DC code)* or `jurisdiction_ids` *(array <= 8)*, `query`, `issued_after`, `issued_before`, `min_estimated_cost`, `permit_type`, `max_jurisdictions` *(1–8, default `5`)*, `limit_per_jurisdiction` *(1–15, default `5`)* |
| `get_permit_detail` | Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_id` *(string, required)*, `permit_id` *(string, required)* |
| `request_portal_coverage` | Free (`$0`) | `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_name` *(string, required)*, `state_code` *(string, required)*, `portal_url` *(HTTPS URL, required)*, `use_case` *(string, optional)* |

## Pricing Tiers

| Tier | Price | Quota | Details |
| --- | --- | --- | --- |
| **Free Preview** | `$0/mo` | `10` calls/day per IP | Up to `3` rows/call; dark-portal `source_url` & `contractor_license` redacted |
| **Starter** | `$29/mo` | `2,500` calls/mo | Full unredacted rows + instant API key via [Stripe Checkout](https://munimcp.com/v1/billing/upgrade?tier=starter) |
| **Pro** | `$199/mo` | `25,000` calls/mo | High-volume agent/pipeline workloads via [Stripe Checkout](https://munimcp.com/v1/billing/upgrade?tier=pro) |
