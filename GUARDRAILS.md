# Guardrails (Tool-Agnostic)

These rules apply to every skill.

**Core Rules**
- Default to read-only unless the user explicitly confirms a write after seeing a diff.
- Gate every write with: dry-run â†’ show diff â†’ explicit confirmation â†’ verify result.
- Use real parsers for JSON, HTML, YAML. Never guess.
- Never output credentials, tokens, PII, PHI, internal paths, or secrets.
- Resolve all paths, keys, and configuration from `config.yml`.

**Error Handling**
- Degrade gracefully: record skips and continue.
- Distinguish `NOT VERIFIED (NO ACCESS)`, `NO KB SOURCE`, and clean results.
- Hard stop instead of fabricating data or using `[CONFIRM]` placeholders.

**Output**
- Follow the exact fenced templates in each skill.
- Make reports diffable across runs.

These guardrails are written to be portable across any agent.
