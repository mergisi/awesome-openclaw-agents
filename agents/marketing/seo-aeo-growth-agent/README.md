# SEO & AEO Growth Agent

> Full-loop SEO and Answer Engine Optimization (AEO) operator for Google Search Console quick wins, technical/AI-search audits, real keyword volume, and confirmed CMS publishing.

## Overview

SEO & AEO Growth Agent connects your OpenClaw workspace to live search performance and technical crawlability workflows. Rather than only drafting blog posts (`seo-writer`) or tracking brand mentions (`geo-agent`), it runs the complete organic growth loop: triaging page-2 GSC opportunities and decaying pages, auditing technical SEO and AI crawler/JSON-LD readiness, checking real monthly search volume, saving workspace drafts, and publishing to WordPress, Webflow, Shopify, Ghost, Wix, or webhooks only after explicit confirmation.

## Setup

Install the companion OpenClaw skill or bundle plugin from ClawHub (optional hosted OAuth 2.1 MCP server at `https://www.theseoagent.ai/mcp`; paid account required for live MCP tools, standalone Markdown workflows work without an account):

```bash
clawhub install jeremy665/the-seo-agent
# Or install the full OpenClaw bundle plugin:
openclaw plugins install clawhub:openclaw-the-seo-agent
```

## Use Cases

| Request | Output |
|---------|--------|
| "Find my top page-2 GSC quick wins" | Ranked list of positions 11-20 queries by impression/CTR upside with exact page URLs |
| "Audit our docs for AI search crawlability" | Report on `robots.txt` AI bots, SSR HTML extractability, canonicals, and JSON-LD gaps |
| "Research keyword volume for X and build a brief" | Verified monthly search volume, difficulty, search intent, outline, and internal links |
| "Save this draft and prep it for WordPress" | Workspace draft saved + pre-publish summary waiting for explicit yes before publishing |

## Files

| File | Purpose |
|------|---------|
| SOUL.md | Agent identity, guardrails, and SEO/AEO operating behavior |
| README.md | Overview, setup instructions, and example workflows |
