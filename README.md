# UnitCostLab

Choose one of **[50 live-data recipes](https://github.com/unitcostlab/unitcostlab-meta-api/tree/main/docs/recipes)**. Each guide lists the inputs, sources, price per successful report and limitations.

[Browse all 50 recipes](https://api.unitcostlab.com/recipes) · [Check availability](https://api.unitcostlab.com/v1/recipes) · [REST](https://api.unitcostlab.com/openapi/recipes.json) · [MCP](https://api.unitcostlab.com/mcp/recipes)

```sh
claude mcp add --transport http unitcostlab https://api.unitcostlab.com/mcp/recipes
```

Use [16 supporting data APIs and 6 scheduled monitors](https://github.com/unitcostlab/unitcostlab-meta-api/blob/main/docs/tools/README.md) for individual lookups and follow-up checks. Discovery is free. A missing required source returns HTTP 503 at no charge.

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
