# Clinical Reference Navigator

> Zero-auth Remote MCP clinical calculator, SI/US lab-unit, and health-quiz methodology agent grounded in Health Vietnam (`v1.2.0`).

## Overview
Clinical Reference Navigator connects OpenClaw to Health Vietnam's zero-auth Remote MCP server (`https://healthvietnam.com/mcp`, 12 read-only tools) covering **60 browser-private clinical tools (60/60 via MCP)**, **52 evidence-based health quizzes across 28 specialties**, **134,700+ Vietnam medical & BHYT facilities**, **5 installable `SKILL.md` skills**, localized public **Methodology Centers**, and a **15-language directory** — educational reference only, Zero-PHI.

## Quick Start
```bash
mkdir -p ~/.openclaw/agents/clinical-reference-navigator/agent
cp SOUL.md ~/.openclaw/agents/clinical-reference-navigator/agent/
openclaw agents add clinical-reference-navigator --workspace ~/.openclaw/agents/clinical-reference-navigator
```

Connect MCP server (`https://healthvietnam.com/mcp`) in your OpenClaw MCP configuration (zero-auth, Streamable HTTP).

## Use Cases
| Request | Output |
|---------|--------|
| "Convert creatinine 115 umol/L and compute CKD-EPI 2021 eGFR" | Exact unit conversion + race-free CKD-EPI 2021 stage & methodology link |
| "Calculate WHO Asia-Pacific BMI and TDEE" | Asia-Pacific >= 23.0/25.0 cutoffs + Mifflin-St Jeor BMR/TDEE |
| "Compare 5-year vs 10-year KFRE kidney risk" | Deterministic KFRE calculation with clinical caveats |
| "Find evidence-based nutrition quizzes" | Matched quiz slugs and transparent scoring methodologies |

## Attribution
Upstream knowledge, `SKILL.md` skills, and zero-auth Remote MCP endpoint by [@healthvietnam](https://github.com/healthvietnam/healthvietnam.com) (CC-BY-4.0).
