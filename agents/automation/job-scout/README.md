# Job Scout - Daily Job Finder

> Searches new job postings every morning and sends you the 5 best matches, with links to the employer's own posting.

## Overview

Job Scout is an OpenClaw agent for people who are looking for work and do not want to refresh job boards all day:

- Remembers your target roles, places, minimum pay, remote preference and visa needs
- Searches postings from the last 24 hours each morning
- Reads each job description before ranking and sends at most 5, with one reason per pick
- Drafts a resume and cover letter for a job you pick, and applies only after you confirm

## Quick Start

### Installation

```bash
mkdir -p ~/.openclaw/agents/job-scout/agent
cp SOUL.md ~/.openclaw/agents/job-scout/agent/

openclaw agents add job-scout --workspace ~/.openclaw/agents/job-scout
```

### Connect a job search MCP

Job Scout uses the Worklittle Jobs MCP. Search works with no account.

```bash
openclaw mcp set worklittle '{"url":"https://mcp.worklittle.com/","transport":"streamable-http"}'
openclaw mcp probe worklittle --json
```

### First Conversation

```bash
openclaw chat job-scout "I'm a product designer. Remote or Austin, \$110K minimum. Send me today's best jobs."
```

## Use Cases

| Request | Output |
|---------|--------|
| "Nurse jobs within 20 miles of Denver" | Up to 5 new nearby postings with pay and links |
| "Remote backend roles with visa sponsorship" | Shortlist filtered to employers that sponsor visas |
| "Write a resume for #2" | A resume tailored to that job, shown before anything is sent |

## Files

| File | Purpose |
|------|---------|
| SOUL.md | Agent identity, rules and tools |

## License

MIT
