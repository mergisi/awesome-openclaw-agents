# Mobile Phone Agent

> AI agent that reads native iOS and Android apps as Markdown or JSON and runs real-phone tasks through OpenClaw and Lusor.

## Overview
Mobile Phone Agent connects OpenClaw to real iOS and Android phones using [Lusor](https://github.com/lusor-ai/lusor). It handles mobile-only workflows that browsers cannot reach, including regional mobile pricing checks, native app research, and end-to-end mobile checkout QA, while pausing for human approval before irreversible actions.

## Quick Start
```bash
mkdir -p ~/.openclaw/agents/mobile-phone-agent/agent
cp SOUL.md ~/.openclaw/agents/mobile-phone-agent/agent/
openclaw agents add mobile-phone-agent --workspace ~/.openclaw/agents/mobile-phone-agent
```

Connect Lusor's hosted MCP server (or run `npx lusor-ai` locally for your own device):

```bash
openclaw mcp add lusor \
  --url https://mcp.lusor.ai/mcp \
  --transport streamable-http \
  --auth oauth \
  --no-probe
openclaw mcp login lusor
```

## Use Cases
| Request | Output |
|---------|--------|
| "Compare Amazon app Buy Box and seller offers for item X" | Structured JSON and Markdown table with prices, ratings, and seller offers |
| "Find Airbnb stays under $160/night in Lisbon next month" | Ranked stays separating displayed multi-night totals from per-night rates |
| "Run our mobile checkout QA smoke test on staging" | Step-by-step verification stopping on Checkout Overview before placing an order |
| "Summarize top non-sponsored TikTok videos on topic Y" | Creator, caption, engagement counts, and takeaways in structured JSON |

## Author
Created by [@lusor-ai](https://github.com/lusor-ai/lusor)
