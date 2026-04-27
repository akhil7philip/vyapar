# Process

How decisions, gaps, and code changes flow through this repo. CLAUDE.md cites this file; details live here.

## Pre-flight checklist (run before every code change)

1. Which decision number backs this change? If none → STOP, create decision first.
2. Correct database per decisions 002/024?
   - Company, relationships, frameworks, mappings, certifications → **ArangoDB** (Data Plane)
   - Controls, processes, SCF library → **PostgreSQL controls schema** (Controls Plane)
   - Engagements, assessments, evidence, audit → **PostgreSQL tenant schemas** (Execution Plane)
3. Plane boundaries respected per decision 025?
   - `controls/` ⊄ `execution/`, `data/`
   - `execution/` ⊄ `controls/` (except documented exceptions)
   - `data/` ⊄ `controls/`, `execution/`
   - Shared code → `common/`
4. Matches the decision exactly — not approximately?
5. Substituting a simpler mechanism? If yes → STOP. Leave it MISSING instead.
6. Commit message cites the decision number?
7. Architectural change (new plane, new DB, cross-plane integration, restructure)? ADR exists in `decisions/`? If not → STOP, write ADR first.

If any answer is wrong, do not write the code.

## Decision and documentation process

### Gap or new feature
1. Needs design work → create `implementation/` doc.
2. Straightforward decision → go straight to `decisions/`.

### Decision made
1. Record in `decisions/` (Context → Decision → Rationale → Implications).
2. Update relevant `docs/` section so the spec stays current.
3. Link from `open-questions.md` if it answers a tracked question.

### Deferred work
- Unanswered design question → `open-questions.md` (bucketed by area, with priority).
- Known feature deferred → `backlog.md` (with context + dependencies).

### Resolving an implementation doc
Before deleting, verify every piece of content has a home:
- Decisions in `decisions/`
- Deferred items in `open-questions.md` or `backlog.md`
- Design details (including planner/implementation behavior) folded into `docs/`
- Line-by-line check — nothing lost in the move
- Then delete the implementation doc.

## Code change governance

### Zero-shortcut rule
Never substitute a simpler mechanism for what a decision specifies. A shortcut that works is worse than a gap that's visible. Shortcuts pass review, create false confidence, violate the architecture. A gap is honest — it shows up in `/find-gaps` and gets fixed.

If a decision is too complex right now: leave it unimplemented (MISSING is acceptable, SUBSTITUTION is not), track in `backlog.md` with decision reference, implement correctly later.

### Before writing code
- Quick addition → decision record first, then implement.
- Needs design → `implementation/` doc → `/resolve-gap` → implement.
- Conversational request → record decision immediately, then implement.
- Bug fix or wiring → no new decision needed if connecting decided components, but commit must reference the decision being implemented.

### Commit message format
```
Implement X per decision NNN
Wire Y per backlog #NN
Fix Z (bug in decision NNN implementation)
```

### No decision needed for
- Bug fix in existing code (same behavior, just correct)
- Tests for existing behavior
- Refactor without behavior change
- Doc/README updates matching current code

### Always needs a decision first
- New API endpoint, MCP tool, or service
- Behavior change (new logic, different algorithm)
- New dependency or integration
- Data model or schema change
- Assessment, scoring, or control-resolution logic change
- DB choice (must match decisions 002/024)

## Development loop

1. **Start**: `/find-gaps` — design gaps + implementation status, prioritized.
2. **Build**: highest-priority item.
3. **End**: commit, update `CHANGES.md`, update `backlog.md` if anything changed.

### Slash commands
- `/find-gaps` — single "what's next?". Audits design gaps (specs, decisions, contradictions) and implementation status (stubs, unwired services, test coverage).
- `/resolve-gap <path>` — resolve an implementation doc: triage sections, gather decisions, record, update docs, clean up.
- `/full-review` — full consistency review across docs ↔ decisions ↔ code. `soft` reports only; `hard` fixes with confirmation.
