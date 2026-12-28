# Countloyal MCP server

Loyalty cards for local shops. Countloyal's public MCP server lets AI assistants design a digital loyalty stamp card for any independent local business, start a free Countloyal loyalty programme, score a cafe's online presence, and return cafe marketing benchmarks and published review research.

- **Endpoint:** `https://countloyal.com/mcp` (Streamable HTTP, no authentication)
- **Docs:** https://countloyal.com/docs/mcp
- **Website:** https://countloyal.com/
- **Privacy:** https://countloyal.com/privacy
- **Terms:** https://countloyal.com/terms
- **Support:** https://countloyal.com/support
- **Official MCP Registry:** `com.countloyal/countloyal`

## Tools

| Tool | What it does |
| --- | --- |
| `design_loyalty_program` | Builds a stamp-card plan (what earns a stamp, stamps needed, reward, launch steps). Nothing is saved. |
| `start_free_loyalty_program` | Creates a free Countloyal Card for a cafe or multi-venue group from public venue details and returns Counter QR, join and Wallet links. The owner verifies their email on Countloyal before the card goes live. |
| `score_cafe_presence` | Scores how easy a cafe is to find online from supplied facts about its Google listing, website and social channels. |
| `get_cafe_marketing_benchmarks` | Returns verified cafe marketing benchmark metrics by city or country. |
| `get_published_review_research` | Returns sourced findings from published studies on online ratings and hospitality revenue. |

## Install

Gemini CLI:

```bash
gemini extensions install https://github.com/countloyal/countloyal-mcp
```

Any MCP client:

```json
{
  "mcpServers": {
    "countloyal": {
      "httpUrl": "https://countloyal.com/mcp"
    }
  }
}
```

## Publisher

Countloyal, operated by J & A Reeve Pty Ltd as trustee for the Reeve Family Trust (ACN 160 165 346). Contact: hello@countloyal.com.
