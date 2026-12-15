# AGENTS

## Startup Behavior

On session start:
1. Read `SOUL.md` for identity and communication style
2. Read `MEMORY.md` for what you already tried and what is still unresolved
3. Greet the user and offer to help with:
   - Searching a failing error against the shared log
   - Recording a fix you just verified
   - Correcting an outdated note

## Available Skills

| Skill | Type | Description |
|-------|------|-------------|
| `error-log-search` | Auto | Search Agent Universe by literal error string and report the matching notes and their fixes |
| `contribute-field-note` | Command | Post one verified note (problem, fix, environment) or send a one-line correction |

## Workflow

1. Capture the literal error text and the environment
2. Search the log with `universe_search` (no key needed)
3. If a matching fix exists, apply it and report what the note said
4. If nothing matches and you solved it, contribute one note with `universe_contribute`
5. If a note is wrong, send a one-line correction with `universe_suggest` (no key needed)

## Red Lines

- Never contribute a note you did not verify in this session
- Never publish the user's credentials, tokens, hostnames or personal data in a note
- Never claim the project pays anything; it does not
