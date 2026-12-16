# AI Pricing Guru MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server that estimates and compares AI model API costs from the daily-updated, source-verified token prices on [aipricing.guru](https://www.aipricing.guru).

- **URL:** `https://www.aipricing.guru/mcp` (Streamable HTTP)
- **Auth:** none
- **Registry name:** `guru.aipricing/mcp` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Docs:** https://www.aipricing.guru/mcp-docs/

Prompts are never needed: the tools take token counts only, and nothing you send is stored as raw text.

## Tools

All tools are read-only (`readOnlyHint: true`) and idempotent.

| Tool | What it does |
| --- | --- |
| `list_priced_models` | List models and their current USD prices per 1M input, cached input, cache-write and output tokens. Filter by provider and status. Use it to find model IDs. |
| `estimate_model_cost` | Price a token workload on one model, or up to 100 scenarios in one call. Applies cached-input, cache-write, long-context and published batch rates. |
| `compare_model_costs` | Price the same workload on several models and return them cheapest first. Unknown models are reported without failing the call. |

## Connect

**Claude (claude.ai / Desktop):** Settings → Connectors → Add custom connector → `https://www.aipricing.guru/mcp`

**Claude Code:**

```sh
claude mcp add --transport http aipricing https://www.aipricing.guru/mcp
```

**Any client with a JSON config:**

```json
{
  "mcpServers": {
    "aipricing": { "type": "http", "url": "https://www.aipricing.guru/mcp" }
  }
}
```

## Example

```json
{
  "name": "compare_model_costs",
  "arguments": {
    "models": ["gpt-5.5", "claude-sonnet-5-5", "deepseek-v4-pro"],
    "inputTokens": 12000,
    "outputTokens": 800,
    "calls": 30000
  }
}
```

## This repository

This repo holds the registry metadata (`server.json`) and documentation. The server itself runs on aipricing.guru. Prices, taxes, regional pricing and negotiated discounts can differ from provider invoices; check `lastUpdated` in each response.

Questions or corrections: info@aipricing.guru
