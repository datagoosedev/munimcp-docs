# MuniMCP - US Municipal Building Permits MCP & REST API

[![MuniMCP MCP connector](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits/badges/score.svg)](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits)

Hosted Streamable-HTTP Model Context Protocol (MCP) server and REST gateway providing unified, normalized access to live and multi-year historical US municipal building permits, property/parcel histories, contractor records, and council/zoning agendas across **200 US municipalities (all 50 states + DC)** spanning **Tyler EnerGov (74)**, **ArcGIS FeatureServer/MapServer (69)**, **Socrata Open Data (37)**, **Accela Citizen Access (11)**, **CKAN DataStore (5)**, **OpenDataSoft (3)**, and **Carto SQL (1)**.

- **Website & Live Browser Search:** https://munimcp.com
- **All 200 Covered Jurisdictions:** https://munimcp.com/jurisdictions
- **50-State & DC Hubs:** https://munimcp.com/states
- **Portal Platform API Guides:** https://munimcp.com/platforms
- **Commercial Use Cases:** https://munimcp.com/use-cases
- **Property & Parcel History Guide:** https://munimcp.com/use-cases/property-permit-history-api
- **Streamable-HTTP MCP Endpoint (Permits — API Key / Preview):** `https://munimcp.com/v1/mcp/municipal_permits_v1`
- **Pay-Per-Call `x402` MCP Endpoint (Permits — USDC on Base):** `https://munimcp.com/mcp`
- **Montgomery County MD DMV MCP Endpoint (`com.munimcp/moco-dmv`):** `https://munimcp.com/v1/mcp/moco_dmv_v1`
- **Machine Payments Manifest:** https://munimcp.com/.well-known/x402.json
- **Live Canary Fleet Health:** https://munimcp.com/v1/health/fleet
- **LLM Directory Manifest:** https://munimcp.com/llms.txt
- **Terms, Billing & Privacy Policy:** https://munimcp.com/legal
- **Support:** `support@munimcp.com`

## Quick Start (Zero-Config Free Preview)

Unauthenticated callers receive **10 preview calls/day per IP** (up to 3 rows per call; dark-portal `contractor_license` and `source_url` fields are redacted in preview mode). Starter and Daily Alerts Pro keys unlock unredacted single-city queries (`500` calls/mo) and webhook/email alerts, Pro unlocks `25,000` calls/mo and 8-city statewide fan-out, and `x402` USDC settles pay-per-call queries autonomously.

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

### Autonomous Agents (`x402` USDC on Base Mainnet)

```ts
import { wrapFetchWithPayment } from "@x402/fetch";

const fetchPay = wrapFetchWithPayment(fetch, walletClient);
const res = await fetchPay("https://munimcp.com/mcp", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    jsonrpc: "2.0",
    id: 1,
    method: "tools/call",
    params: {
      name: "search_permits",
      arguments: {
        jurisdiction_id: "chicago_buildings",
        address: "233 S Wacker Dr",
        issued_after: "2015-01-01",
      },
    },
  }),
});
```

## MCP Tool Reference (23-Field `PermitRecord`)

All query tools emit unified 23-field `PermitRecord` objects:
`jurisdiction_id`, `city`, `state`, `chassis`, `permit_number`, `permit_type`, `status`, `work_description`, `address`, `zip_code`, `applied_date`, `issued_date`, `finaled_date`, `approval_days`, `estimated_cost`, `parcel_id`, `latitude`, `longitude`, `owner_name`, `contractor_business_name`, `contractor_license`, `source_url`, `notes`. Individual residential owner PII is redacted automatically while corporate owners and licensed contractors remain intact.

| Tool | Cost | Annotations | Arguments |
| --- | --- | --- | --- |
| `list_jurisdictions` | Free (`$0`) | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `state_code`, `query`, `chassis`, `status`, `has_valuation`, `limit`, `offset` (returns per-city S1-S7 health plus `has_valuation`, `has_coordinates`, `has_parcel_id`, `has_cycle_times` flags) |
| `search_permits` | Preview / Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_id` or `city` (+ `state_code`), `query`, `address`, `parcel_id`, `issued_after`, `issued_before`, `min_estimated_cost`, `permit_type`, `contractor`, `limit` (`1-50`), `offset` |
| `search_permits_by_state` | Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `state_code` or `jurisdiction_ids` (<= 8), `query`, `address`, `parcel_id`, `issued_after`, `issued_before`, `min_estimated_cost`, `permit_type`, `contractor`, `max_jurisdictions` (`1-8`), `jurisdiction_offset`, `limit_per_jurisdiction` (`1-15`) |
| `get_permit_detail` | Paid | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_id` *(string, required)*, `permit_id` *(string, required)* |
| `request_portal_coverage` | Free (`$0`) | `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | `jurisdiction_name`, `state_code`, `portal_url` *(HTTPS URL)*, `use_case` |

## Multi-Year Property History, Council Feeds & Push Alerts

- **Multi-Year Property & Parcel Lookup (`address` / `parcel_id`):** Server-side pushdown across Socrata, ArcGIS, Carto SQL, CKAN SQL, Accela, EnerGov, and OpenDataSoft queries permit histories back to 2007 to 2018+ on major metros without archival lag. Pair with https://bitemporal.dev for bulk point-in-time Parquet downloads.
- **Granicus Legistar Council & Zoning Agendas (`32` Metros):** City Council, Planning Commission, and Land Use dockets sync automatically every 6 hours into `/jurisdictions/<slug>` HTML pages, `.md` mirrors, and alert matching.
- **Keyword Email Digests (`$0` Free), Webhook/Slack Push (`Starter` / `Daily Alerts Pro` / `Pro`), & Daily CSV Digests (`Daily Alerts Pro`):** Subscribe per city at `POST https://munimcp.com/alerts/subscribe` (attach an HTTPS JSON or Slack `webhook_url` with a paid `pmcp_live_...` API key).

## Montgomery County MD DMV & GIS Permits (`com.munimcp/moco-dmv`)

Dedicated Streamable-HTTP MCP server (`v1.1.1`) at `https://munimcp.com/v1/mcp/moco_dmv_v1` ([`server-moco-dmv.json`](./server-moco-dmv.json)) covering Montgomery County DPS (`moco_dps`), Rockville MGO (`rockville_mgo`), and Gaithersburg PPL (`gaithersburg_ppl`):

| Tool | Cost | Annotations | Arguments / Purpose |
| --- | --- | --- | --- |
| `resolve_moco_permitting_jurisdiction` | Free (`$0.00`) | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | Resolve street address/city/ZIP via authoritative MoCo GIS boundaries before querying permits (`https://munimcp.com/tools/maryland-permitting-jurisdiction`). |
| `preview_dmv_permits` | Free (`$0.00`) | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` | Preview MoCo DPS, Rockville, and Gaithersburg permit records (sample/preview mode). |
| `query_issued_limbo_permits` | `$0.01` USDC | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` | Query Montgomery County issued-limbo permits (issued without final inspection). |
| `search_dmv_permits` | `$0.05` USDC | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true` | Search live & indexed Montgomery County MD DMV authority permit records. |

## Pricing & Payment Rails

| Tier | Price | Quota / Rail | Details |
| --- | --- | --- | --- |
| **Free Preview** | `$0/mo` | `10` calls/day per IP | Up to `3` rows/call; dark-portal `source_url` & `contractor_license` redacted |
| **Starter** | `$29/mo` | `500` single-city calls/mo | Up to `25` unredacted rows/call, single-city MCP/REST tools, Webhook/Slack alerts & instant API key via [Stripe Checkout](https://munimcp.com/v1/billing/upgrade?tier=starter) |
| **Daily Alerts Pro** | `$49/mo` | Daily digests + `500` calls/mo | Daily email + inline CSV digests (up to `50` matches/digest), Webhook/Slack alerts & `500` single-city API calls/mo via [Stripe Checkout](https://munimcp.com/v1/billing/upgrade?tier=alerts_pro) |
| **Pro** | `$199/mo` | `25,000` calls/mo | Up to `50` rows/call, all 5 tools including `8`-city `search_permits_by_state` fan-out & priority city requests via [Stripe Checkout](https://munimcp.com/v1/billing/upgrade?tier=pro) |
| **`x402` Pay-Per-Call** | `$0.01 - $0.05` / call | USDC on Base (`eip155:8453`) | Per-call agent settlement at `POST https://munimcp.com/mcp` (`$0.01` `get_permit_detail`, `$0.03` `search_permits`, `$0.05` `search_permits_by_state`; `$0` on upstream errors; [manifest](https://munimcp.com/.well-known/x402.json)) |

See [Terms, Billing, Refunds & Privacy](https://munimcp.com/legal).
