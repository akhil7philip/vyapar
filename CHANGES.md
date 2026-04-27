# CHANGES.md

## FORMAT

Each entry follows this structure (newest first, separated by `---`):

```
## YYYY-MM-DD — Short Descriptive Title

One-paragraph summary of what was done and why.

- **Bold key**: decision, deferral, or resolution detail
- More bullet points as needed
```

- Focus on **decisions, deferrals, and resolutions** — not file diffs (git tracks that)
- Summary paragraph explains the "what and why" in plain language
- Use **bold keys** for structured details (decisions, key patterns, deferred items, etc.)

---

## 2026-04-27 — Trim CLAUDE.md to hard rules + extract process to docs/

Slimmed CLAUDE.md from 132 lines to 11 (5 content lines) so every session loads only the universal invariant + per-iteration rules. Detailed governance, pre-flight checklist, plane/database routing, and slash-command workflow moved to a single reference file.

- **Resolution**: CLAUDE.md keeps the decisions-are-law invariant, MISSING > SUBSTITUTION rule, and per-iteration commit/CHANGES/README rules. Everything else cites `docs/process.md`.
- **Extracted**: pre-flight checklist, plane boundaries (decisions 002/024/025), governance rules, "decision needed vs not" classification, and `/find-gaps` / `/resolve-gap` / `/full-review` workflow → `docs/process.md`.
- **Dropped**: the repo-structure tree (derivable from filesystem) and the duplicated zero-shortcut wording (folded into the invariant).
