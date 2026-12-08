# MuniMCP - One-Stop US Municipal & Property Data MCP & REST API

[![MuniMCP MCP connector](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits/badges/score.svg)](https://glama.ai/mcp/connectors/com.munimcp/municipal-permits)

Hosted Streamable-HTTP Model Context Protocol (MCP) server, REST API, and zero-dependency Python SDK (`pip install munimcp`) providing real-time, normalized access to **617 live US municipal feeds across 7 civic packs** plus **4 nationwide 100% US federal due-diligence layers** through one unified MCP URL (`https://munimcp.com/v1/mcp`).

## Coverage at a Glance (617 Live US Feeds + 4 Federal Layers)

| Pack / Layer | Coverage | Key Tools | Hub |
| :--- | :---: | :--- | :--- |
| **Building Permits (`municipal_permits_v1`)** | **218** US cities & counties (50 states + DC) | `search_permits`, `search_permits_by_state`, `get_property_permit_history`, `get_contractor_activity`, `get_city_permit_pulse` | https://munimcp.com/jurisdictions |
| **Spatial Zoning (`zoning_land_use_v1`)** | **95** US cities & counties | `lookup_zoning` (point-in-polygon by lat/lon or address) | https://munimcp.com/zoning |
| **Property Assessments (`property_assessments_v1`)** | **86** US cities & counties | `search_property_assessments` | https://munimcp.com/assessments |
| **Business Licenses (`business_licenses_v1`)** | **83** US cities & counties | `search_business_licenses` | https://munimcp.com/business-licenses |
| **Code Violations (`code_violations_v1`)** | **73** US cities & counties | `search_violations` | https://munimcp.com/violations |
| **311 Service Requests (`civic_311_v1`)** | **41** US cities & counties | `search_311_requests` | https://munimcp.com/311 |
| **Certificates of Occupancy (`certificates_of_occupancy_v1`)** | **21** US cities & counties | `search_certificates_of_occupancy` | https://munimcp.com/certificates-of-occupancy |
| **Nationwide Federal Layers** | **100% of US** | `lookup_flood_zone` (FEMA NFHL), `lookup_environmental_hazards` (EPA FRS), `lookup_opportunity_zone` (HUD QOZ), `lookup_fair_market_rent` (HUD FMR) | https://munimcp.com/tools/flood-zone-lookup |
| **Unified Dossier & Batch Enrichment** | **All 11 layers in parallel** | `get_property_dossier`, `enrich_properties` (`?format=csv` up to 25 properties/call) | https://munimcp.com/tools/property-dossier |

## Endpoints & Links

- **Website & Live Browser Search:** https://munimcp.com
- **One-Stop Unified MCP Endpoint (All 19 Tools):** `https://munimcp.com/v1/mcp`
- **Free Browser Tools:** https://munimcp.com/tools/property-dossier | https://munimcp.com/tools/flood-zone-lookup
- **Python SDK (PyPI):** `pip install munimcp` (https://pypi.org/project/munimcp/)
- **Pay-Per-Call `x402` MCP Endpoint (USDC on Base):** `https://munimcp.com/mcp`
- **Machine Payments Manifest:** https://munimcp.com/.well-known/x402.json
- **Live Canary Fleet Health:** https://munimcp.com/v1/health/fleet
- **Comparisons:** https://munimcp.com/vs (vs Shovels.ai, ATTOM Data, CoreLogic, Regrid, Zoneomics, BuildZoom)
- **LLM Directory Manifest:** https://munimcp.com/llms.txt
- **Support:** `support@munimcp.com`

## Quick Start (Zero-Config Free Preview)

### 1. Connect One MCP URL (Claude Desktop, Cursor, Windsurf, OpenAI)

```json
{
  "mcpServers": {
    "munimcp": {
      "url": "https://munimcp.com/v1/mcp"
    }
  }
}
```

### 2. Python SDK (`pip install munimcp`)

```python
import munimcp

# One-call due diligence across permits, violations, zoning, assessments, FEMA flood, EPA, OZ & HUD FMR
dossier = munimcp.get_property_dossier(
    address="350 5th Ave",
    city="New York",
    state_code="NY",
)
print(dossier["summary"], dossier["risk_flags"])
```

### 3. Batch Spreadsheet Enrichment (REST + CSV)

```bash
curl -s -X POST "https://munimcp.com/v1/api/unified_civic_v1/enrich_properties?format=csv" \
  -H "Authorization: Bearer pmcp_live_..." \
  -H "Content-Type: application/json" \
  -d '{"properties":[{"address":"350 5th Ave","city":"New York","state_code":"NY"},{"address":"100 Biscayne Blvd","city":"Miami","state_code":"FL"}]}'
```

## Pricing

- **Free Preview ($0/mo):** 10 calls/day per IP, no signup required.
- **Starter ($29/mo):** 500 single-city calls/month.
- **Alerts Pro ($49/mo):** Daily keyword email digests, CSV export, and webhook push.
- **Pro ($199/mo):** 25,000 calls/month, state fan-out, batch `enrich_properties`, and priority portal onboarding.
- **Pay-per-call (`x402`):** Instant USDC micropayments on Base with zero subscription.
