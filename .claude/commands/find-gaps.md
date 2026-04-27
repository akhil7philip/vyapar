---
name: find-gaps
description: Audit repo for design gaps AND implementation status. The single "what's next?" command.
---

# Find Gaps & Implementation Status

Single command for "where are we and what's next?" Covers both design gaps (specs, decisions) and implementation status (code, stubs, wiring).

## Process

### Part 1: Design Gaps

#### Step 1: Read everything

Read ALL files in:
- `docs/` (all .md files)
- `decisions/` (all decision records)
- `open-questions.md`
- `backlog.md`
- `implementation/` (any active docs)

#### Step 2: Cross-check for consistency

Check for contradictions between:
- `docs/` specs and `decisions/` — do they say the same thing?
- `docs/` specs and `backlog.md` — is something listed as a feature in docs but deferred in backlog?
- Different `docs/` files — does the data model align with the orchestration engine, controls framework, etc.?

Flag any contradictions found.

#### Step 3: Identify missing specs

For every system described in docs, ask: **"Could I implement this from what's written?"**

Check specifically for:
- **Algorithms**: Is there pseudocode or decision logic, or just a description of what the system does?
- **Data flows**: Is it clear what triggers what? Are inputs and outputs specified?
- **Edge cases**: Are conflict resolution rules defined? What happens when things fail?
- **Boundaries**: Are the interfaces between systems specified?

Check `backlog.md` and `open-questions.md` to avoid flagging items already tracked.

---

### Part 2: Implementation Status

#### Step 5: Scan the codebase

Read the codebase under `src/` and `tests/`:
- Search for `NotImplementedError`, `raise NotImplementedError`, `TODO`, `FIXME` in all Python files
- Check which services exist in `src/vyapar/services/` and whether each has a test file
- Check `src/vyapar/providers/` for stub implementations
- Check `src/vyapar/workflows/` for stub activities
- Check `src/vyapar/mcp/` for MCP server implementation status
- Check `src/vyapar/api/routes/` for API coverage
- Run `python -m pytest tests/ --tb=no -q` to get current test count and status

#### Step 6: Cross-reference decisions vs code

For each decision in `decisions/`:
- Is the decision implemented in code?
- Is it partially implemented?
- Is it not started? (e.g., a decision about MCP tools but no MCP server code)

#### Step 7: Check backlog freshness

For each item in `backlog.md`:
- Is it still deferred, or has the dependency been resolved?
- Is it stale (refers to deleted files or resolved implementation docs)?
- Should it be promoted to active work?

---

### Part 3: Present findings

#### Design Gaps (if any)

```
| Gap | Severity | Why it blocks | Already tracked? |
```

Severity: CRITICAL / HIGH / MEDIUM

For CRITICAL/HIGH gaps: suggest `implementation/` doc or direct decision.

#### Implementation Status

```
| Component | Status | Decision | Priority | What's needed |
```

Status values:
- **Done** — implemented + tested
- **Stubbed** — code exists but raises NotImplementedError
- **Partial** — some functionality, missing pieces
- **Not started** — no code exists
- **Stale** — backlog item that's outdated

Priority: what to build next, ordered by dependency chain.

#### Backlog Health

Flag any stale or newly-unblocked items in `backlog.md`.

---

### Part 4: Action (after user confirms)

For **design gaps**: create `implementation/` docs (same as before).

For **implementation items**: present a prioritized build plan. Don't create implementation docs for code work — just list what to build and in what order.

For **stale backlog items**: suggest updates to `backlog.md`.

## Rules

- Don't re-flag items already tracked in `open-questions.md` or `backlog.md` — just note they exist
- Don't flag future-phase work as blocking
- Focus on "what's next?" not "what's wrong?"
- Be specific: "Parallels provider is a stub, needs Task API integration" not "external integrations incomplete"
- Always check current state of decisions AND code before claiming something is missing
- This command is READ-ONLY — it reports, it doesn't modify files
- Prioritize by dependency chain: if B depends on A, list A first
