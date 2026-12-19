# UnitCostLab

**Agent-Native Meta-API Studio · [unitcostlab.com](https://unitcostlab.com)**  
Building deterministic **Agent-Native Meta-APIs**, **Remote MCP Servers**, and engineering calculators for global cross-border supply chain, US-China tariff compliance, and packaging optimization.

---

### Featured Production Project

#### [`unitcostlab-meta-api`](https://github.com/unitcostlab/unitcostlab-meta-api) — US-China Landed Cost, 2026 Tariff & Compliance Meta-API / MCP
A single deterministic `<1.5s` machine-first endpoint replacing 5 manual customs & sourcing lookups, backed by **9,627 live official USITC `2026HTSRev24` lines** in SQLite + FTS5:

- **Live Gateway**: [`https://api.unitcostlab.com`](https://api.unitcostlab.com/) · [`OpenAPI 3.1`](https://api.unitcostlab.com/openapi.json) · [`Health & Schedule`](https://api.unitcostlab.com/healthz)
- **Remote MCP (Streamable HTTP)**: `https://api.unitcostlab.com/mcp` (`calculate_cn_us_landed_cost`)
- **Tariff & Compliance Engine**: Column 1 MFN + Section 301 Lists 1–4A + July 2026 +12.5% Section 301 Forced Labor (`9903.05.31` / `9903.05.43`) + Section 232 + CBP FY2027 MPF/HMF + Volumetric Weight Optimization + Live US CPSC Recalls API
- **Multi-Rail Agent Monetization**: `x402` (Base Mainnet USDC) · Apify Standby MCP (Pay-Per-Event) · Monid Connector · Stripe Prepaid Credit Packs

---

### Live Engineering Suite at [unitcostlab.com](https://unitcostlab.com)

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

`TypeScript` · `Node.js 24` · `Hono` · `Zod` · `SQLite FTS5` · `Model Context Protocol (MCP)` · `x402 (Base USDC)` · `Docker` · `Caddy`
