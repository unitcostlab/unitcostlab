# UnitCostLab

**Agent-Native Meta-API Studio & Remote MCP Gateway · [api.unitcostlab.com](https://api.unitcostlab.com) · [unitcostlab.com](https://unitcostlab.com)**  
UnitCostLab is the umbrella brand for all our Meta-APIs across industries. Each endpoint serves a distinct audience and workflow with deterministic rules, zero-cost official APIs, compact JSON outputs, and a strict `$0.00` zero-charge contract on errors.

[![Live API v1.6.0](https://img.shields.io/badge/API%20v1.6.0-api.unitcostlab.com-f2a33f?style=flat-square)](https://api.unitcostlab.com/healthz)
[![44 Standalone Docs](https://img.shields.io/badge/Tool%20Docs-44%20Standalone%20Pages-0969da?style=flat-square)](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-38%20Active%20Servers-6f42c1?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.unitcostlab.api)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-5%20Actors%20%C2%B7%2050%20Tasks%20(38%2F38)-00c853?style=flat-square)](https://apify.com/unitcostlab)
[![Glama MCP](https://img.shields.io/badge/Glama%20MCP-100%25%20Profile-8957e5?style=flat-square)](https://glama.ai/mcp/connectors?query=namespace%3Acom.unitcostlab.api)
[![x402](https://img.shields.io/badge/x402-Base%20USDC-0052ff?style=flat-square)](https://api.unitcostlab.com/)

---

### Production Flagship · [`unitcostlab-meta-api`](https://github.com/unitcostlab/unitcostlab-meta-api) (`v1.6.0`)

One unified production gateway serving **44 products and 171 scenarios**:

- **38 Synchronous REST & Streamable HTTP MCP APIs** (`160` built-in scenarios, `3–24 credits = $0.03–$0.24` per valid result)
- **6 Asynchronous Monitors** (`11` built-in scenarios, `6–12 credits = $0.06–$0.12` per preview or first report claim via prepaid key at [`GET /v1/monitors`](https://api.unitcostlab.com/v1/monitors); repeat claims cost `$0.00`)
- **Browse Every Tool Page on GitHub:** [**All 44 Standalone Tool Docs (`docs/tools/README.md`)**](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md) · [`38` Single-Tool `mcp-servers/`](https://github.com/unitcostlab/unitcostlab-meta-api/tree/main/mcp-servers) · [`38` Agent `skills/`](https://github.com/unitcostlab/unitcostlab-meta-api/tree/main/skills)
- **Live Portal & Specs:** [`/tools`](https://api.unitcostlab.com/tools) · [`/openapi.json`](https://api.unitcostlab.com/openapi.json) · [`/mcp`](https://api.unitcostlab.com/mcp) · [`/v1/monitors`](https://api.unitcostlab.com/v1/monitors) · [`/llms.txt`](https://api.unitcostlab.com/llms.txt) · [`/healthz`](https://api.unitcostlab.com/healthz)

#### Vertical Catalog & Apify 5-Actor Store Matrix (`50` Live Public Tasks)

| Vertical / Track | Products | Scope & Audiences | GitHub Docs & Apify Store |
| :--- | :---: | :--- | :--- |
| **Trade, Tariffs & Sourcing** | 10 APIs | CN/HK→US landed cost (`USITC 2026HTSRev24`), FBA/UPS/FedEx fee cliffs, reverse FOB, China/HK supplier & lab certs, 1688 MOQ, customs BOL, collectibles & sourcing briefs | [Docs](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md#trade-tariffs--sourcing-10-apis) · [Apify Actor](https://apify.com/unitcostlab/unitcostlab-trade-sourcing-mcp) |
| **Compliance, HR & Ad QA** | 9 APIs | US CPSC eFiling/recalls, 18-state pay transparency, EU Omnibus/UK DMCC/FTC promo law, ATS job verification, ad-landing drift, EU KYB, NHTSA vehicle recalls, food allergens & NWS venue weather | [Docs](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md#compliance-hr--ad-qa-9-apis) · [Apify Actor](https://apify.com/unitcostlab/unitcostlab-compliance-legal-mcp) |
| **DevSecOps, Mobile & RAG** | 7 APIs | iOS/Android SDK privacy manifest diff, npm/PyPI OSV & license gate, RAG citation freshness, academic DOI retractions, app review triage, major OSS upgrades & AI site readiness | [Docs](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md#devsecops-mobile--rag-7-apis) · [Apify Actor](https://apify.com/unitcostlab/unitcostlab-devops-software-mcp) |
| **Market, Pricing & Content Intel** | 12 APIs | B2B payee/RDAP checks, Shopify catalog & SaaS pricing diffs, local hours/holidays, SERP clustering, topic echo, return vs. rewrite triage, branch reviews, FAQ gaps, brand/channel prices, place dedupe & music catalog splits | [Docs](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md#market-pricing--content-intel-12-apis) · [Apify Actor](https://apify.com/unitcostlab/unitcostlab-ecommerce-intel-mcp) |
| **Asynchronous Monitors** | 6 Monitors | Multi-snapshot versioned diff jobs for GEO vs. SEO visibility, post-funding/federal hiring velocity, SEC rumor/earnings clocks, competitor ad angles, SaaS churn triggers & patent prior-art timelines | [Docs](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md#asynchronous-scheduled-monitors-6-products--11-scenarios) · [`/v1/monitors`](https://api.unitcostlab.com/v1/monitors) |

- **Full 38-API Studio Actor:** [UnitCostLab on Apify Store](https://apify.com/unitcostlab/unitcostlab-meta-api) (`50` Public Tasks across 5 Store Actors, **38/38** sync tools covered)
- **MCP Discovery:** [Official MCP Registry (`38` Active Servers, `v1.6.0`)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.unitcostlab.api) · [Glama MCP Connectors (`com.unitcostlab.api`)](https://glama.ai/mcp/connectors?query=namespace%3Acom.unitcostlab.api) · Isolated single-tool endpoints at `/mcp/:slug` & `/openapi/:slug.json`
- **Billing & Payment Rails:** Unified `cent_v2` prepaid credit ledger (`1 credit = $0.01`) across Stripe Prepaid REST/MCP, `x402` Base Mainnet USDC (`eip155:8453`), Apify Pay-Per-Event, and Monid Connector — with **`$0.00` on all `400/401/402/413/429/503` errors**.

---

### Free Interactive Engineering Suite at [unitcostlab.com](https://unitcostlab.com)

| Tool | Focus |
| :--- | :--- |
| [Tariff & Margin Calculator](https://unitcostlab.com/tariff-margin) | CN/HK → US stacked tariff & margin modeling |
| [Dimensional Weight Cliff](https://unitcostlab.com/dim-weight) | Carrier volumetric weight thresholds & packaging savings |
| [Box BCT & Pallet Layout](https://unitcostlab.com/box-pallet) | Corrugated box crush strength & palletization engineering |
| [Hardware Certification Labs](https://unitcostlab.com/hardware-cert) | FCC / UL / CPSC / CE compliance lab directory |
| [Low-MOQ Manufacturing Labs](https://unitcostlab.com/low-moq-labs) | Small-batch prototyping & production directory |
| [Specialized 3PL Directory](https://unitcostlab.com/3pl-directory) | Cross-border fulfillment provider directory |

---

### Core Stack

`TypeScript` · `Node.js 24` · `Hono` · `Zod` · `SQLite FTS5` · `Model Context Protocol (MCP)` · `x402 (Base USDC)` · `Apify` · `Docker` · `Caddy`
