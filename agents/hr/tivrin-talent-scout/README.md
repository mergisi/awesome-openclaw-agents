# 🎯 Tivrin Talent Scout

> Zero-PII blind shortlists, stated-pay benchmarking, and direct career-portal hiring intelligence powered by Tivrin's live public MCP server.

## Overview

Tivrin Talent Scout connects hiring teams and talent partners directly to `https://tivrin.com/mcp/public` (9 zero-auth Streamable HTTP MCP tools) alongside [Tivrin](https://tivrin.com/employers) — covering 501,000+ direct-employer ATS roles across 28+ international markets and India. Instead of sorting 500 auto-apply resumes, managers get anonymized 72-hour blind shortlist links, live employer-stated compensation bands, and structured 20-second role drafts.

## Use Cases

| Request | Output |
| :--- | :--- |
| "Build a blind shortlist for Senior Backend Engineer, Remote" | Calls `generate_blind_shortlist_link` for an anonymized 72h share link |
| "What is stated pay for DevOps in US vs UK?" | Calls `salary_for_role` & returns employer-stated `p25` / median / `p75` bands |
| "Draft a transparent JD from these bullet notes" | Calls `draft_job_post_link` to structure requirements & publish link |
| "Check visa-sponsoring remote roles & ghost-job flags" | Queries `search_jobs` + references `https://tivrin.com/ghost-jobs` |

## Quick Connect (`https://tivrin.com/connector`)

```bash
claude mcp add --transport http tivrin-public https://tivrin.com/mcp/public
```

## Files

| File | Purpose |
| :--- | :--- |
| [SOUL.md](SOUL.md) | Agent identity, responsibilities, and behavioral rules |
| [README.md](README.md) | Quick start, MCP configuration, and use cases |

## Author

Contributed by [@seenmttai](https://github.com/seenmttai) · Powered by [Tivrin](https://github.com/Tivrin/tivrin-mcp-server)
