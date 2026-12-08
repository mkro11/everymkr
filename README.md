# EveryMkr — Custom Manufacturing MCP Server

<p align="center">
  <img src="assets/everymkr-banner.png" alt="EveryMkr — Send your agent to the factory" width="720" />
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.everymkr/mcp"><img src="https://glama.ai/mcp/connectors/com.everymkr/mcp/badges/score.svg" alt="EveryMkr MCP connector" /></a>
</p>

**EveryMkr** gives AI agents direct access to normalized custom manufacturing specifications, deterministic artwork and CAD preflight checks, and neutral factory-direct price comparisons — over remote **Streamable HTTP MCP**, with **no account or API key required**.

Covers apparel, headwear, drinkware, stickers and labels, fine-art and photo prints, books and tabletop games, custom corrugated packaging, laser-cut and CNC metal parts, PCBs, and 3D printing (`FDM`, `SLA`, `MJF`, `DMLS`).

- **Website & Spec Directory:** https://everymkr.com/specs
- **Remote MCP Endpoint (`streamable-http`):** `https://mcp.everymkr.com/mcp`
- **MCP Server Card:** https://mcp.everymkr.com/.well-known/mcp.json
- **OpenAPI 3.1 Spec:** https://mcp.everymkr.com/openapi.json
- **LLM Guide (`llms.txt`):** https://everymkr.com/llms.txt

---

## Quick Setup

EveryMkr is a hosted remote MCP server — nothing to install locally and no API key needed.

### Claude Code (CLI)

```bash
claude mcp add --transport http everymkr https://mcp.everymkr.com/mcp
```

### Claude.ai & Claude Desktop (Remote Connector)

In **Settings -> Connectors -> Add Custom Connector**, enter:

- **Name:** `EveryMkr`
- **Remote MCP Server URL:** `https://mcp.everymkr.com/mcp`

*(Or in `claude_desktop_config.json` / Cursor `~/.cursor/mcp.json` / Windsurf `mcp_config.json`):*

```json
{
  "mcpServers": {
    "everymkr": {
      "url": "https://mcp.everymkr.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "everymkr": {
      "type": "http",
      "url": "https://mcp.everymkr.com/mcp"
    }
  }
}
```

### OpenAI Responses API / Agents SDK

```python
from openai import OpenAI

client = OpenAI()
resp = client.responses.create(
    model="gpt-5",
    tools=[
        {
            "type": "mcp",
            "server_label": "everymkr",
            "server_url": "https://mcp.everymkr.com/mcp",
            "require_approval": "never",
        }
    ],
    input="Find a heavyweight garment-dyed tee for 25 units shipped to 64108 and compare landed prices.",
)
```

---

## Available Tools

| Tool | Purpose |
|---|---|
| `search_blanks` | Search custom manufacturing blanks by plain keywords, category, decoration/manufacturing method, or target landed price. |
| `get_maker_spec` | Load exact print areas, required DPI, bleed, safe margins, dimensional/CAD tolerances, color profile rules, and book spine-wrap geometry. |
| `preflight_design` | Deterministically validate artwork or CAD files (`PNG`, `JPG`, `SVG`, `PDF`, `DXF`, `STEP`, `STL`, `OBJ`, `3MF`) against a blank's production requirements (resolution, transparency, aspect ratio, wall thickness, bounding box, non-manifold geometry). |
| `preflight_packaging` | Model corrugated box ECT/flute compression safety, carrier DIM billable weight, and digital-vs-flexo plate crossover economics. |
| `compare_quotes` | Compare unit cost, shipping, estimated production lead time, and direct factory order links across suppliers. Rankings are strictly neutral and never paid or referral-influenced. |
| `analyze_listing_url` | Inspect a retail product URL to identify the likely underlying blank and estimate factory production cost. |
| `report_spec_issue` | Flag an outdated dimension, discontinued SKU, or broken supplier link for review. |

---

## Example Prompts

- *"Find a heavyweight garment-dyed tee under $18 landed for 25 units shipped to Kansas City and show me the front print dimensions."*
- *"Check whether a 4500x5400 transparent PNG meets all DTG print requirements for a Bella+Canvas 3001 and compare supplier quotes for 50 black/large shirts."*
- *"Calculate the exact spine width and full-wrap cover bleed dimensions for a 180-page 6x9 trade paperback on 80gsm paper, and compare quotes for 20 copies."*
- *"Preflight an E-flute mailer box (10x8x4 in internal, 4 lb contents) for stacking strength, parcel DIM weight, and digital vs. flexo crossover quantity."*
- *"Compare quotes for 15 laser-cut 5052 aluminum brackets (0.125 in thick) vs. 3D-printed MJF nylon prototypes."*

---

## Methodology, Privacy & Terms

- **Neutrality:** Quote comparisons sort strictly by price and objective production attributes. Suppliers cannot pay for placement or ranking. See https://everymkr.com/methodology.
- **Artwork Privacy:** `search_blanks`, `get_maker_spec`, and `compare_quotes` never require your design files. Files checked via `preflight_design` are analyzed ephemerally and any temporary records expire automatically within 24 hours.
- **Legal:** [Privacy Policy](https://everymkr.com/privacy) · [Terms of Service](https://everymkr.com/terms)

## License

Documentation and connector configuration files in this repository are released under the [MIT License](LICENSE).
