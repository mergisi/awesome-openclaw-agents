# Ledger - LLM Token Cost & Quota Diagnostics Auditor

> Quantitative OpenClaw development agent that audits non-linear long-context pricing cliffs, calculates prompt-cache breakeven thresholds, and triages API/CLI quota errors.

## Overview

Ledger helps engineering teams keep multi-turn coding and agentic workloads predictable:

- **Context-Cliff Guard**: Flags prompt and tool-log growth approaching non-linear long-context thresholds (e.g., >272K input tokens triggering 2x full-request pricing) and recommends compaction targets (~240K).
- **Prompt-Cache Breakeven Audit**: Computes exact hit-rate breakeven points (e.g., `5/23 ≈ 21.74%` for `1.25x` write / `0.10x` read) against provider TTL windows so caching never turns net-negative.
- **Deterministic Quota & Error Triage**: Isolates shadowed environment variables (`OPENAI_API_KEY` overriding OAuth), burst limits vs. rolling windows, and upstream `529`/`503` overload retries.
- **Optional Open-Source MCP Pairing**: Compatible with the zero-dependency MIT MCP server [`suzhe-ai/ai-pricing-mcp`](https://github.com/suzhe-ai/ai-pricing-mcp) and [`suzhe-ai/ai-error-codes-reference`](https://github.com/suzhe-ai/ai-error-codes-reference).

## Use Cases

- Auditing runaway monthly LLM API bills in multi-step coding agents
- Verifying whether prompt caching saves money on dynamic tool prompts
- Debugging false `HTTP 429 insufficient_quota` errors in Codex CLI or Claude Code
