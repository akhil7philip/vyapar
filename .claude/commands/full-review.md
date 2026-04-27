---
name: full-review
description: Full consistency review across docs, decisions, backlog, and code. Use hard to auto-fix deterministic issues, soft to report only.
---

# Full Consistency Review

Review the entire repo for consistency between docs, decisions, backlog, implementation, and code.

**Mode is determined by the argument:**
- No argument or `soft` → **Soft mode**: report discrepancies only, change nothing
- `hard` → **Hard mode**: autonomously fix deterministic issues (STALE + DRIFT), report judgment calls (VIOLATION + SUBSTITUTION + MISSING)

## Process

### Step 1: Read all sources of truth

Read ALL files in:
- `docs/` (all .md files) — the product spec
- `decisions/` (all decision records) — resolved decisions
- `open-questions.md` — tracked unknowns
- `backlog.md` — deferred work
- `implementation/` (any active docs) — in-progress design
- `CLAUDE.md` — governance rules

### Step 2: Read all code

Read/scan all files in:
- `src/vyapar/` — all Python source files
- `tests/` — all test files
- `scripts/` — seed scripts, demo
- `pyproject.toml` — dependencies

### Step 3: Check docs ↔ decisions consistency

For each decision in `decisions/`:
1. Does the corresponding section in `docs/` match? (e.g., decision 008 control resolution → docs/07 controls framework)
2. Are there contradictions? (decision says X, doc says Y)
3. Are decision links in docs correct and not stale?

For each section in `docs/`:
1. Is it backed by a decision where appropriate?
2. Does it reference deleted implementation files?
3. Is it consistent with other docs?

### Step 4: Check code ↔ decisions consistency

For each decision, check whether the corresponding code:
1. **Implements what the decision says** — not more, not less
2. **Doesn't add undocumented behavior** — features, tools, endpoints, logic not in any decision
3. **Uses the algorithms specified** — if decision 008 says "scope-first filtering," code must do scope-first
4. **Doesn't substitute a different approach** — if a decision says "OAuth 2.1 + PKCE" and code uses header-based auth, that's a SUBSTITUTION, not a MISSING

**Critical: detect substitutions, not just gaps.**

A SUBSTITUTION is when code exists for a capability that a decision covers, but the code implements a DIFFERENT mechanism than the decision specifies. This is worse than MISSING (no code at all) because:
- It actively contradicts the decision
- It creates a false sense of "this is done" when it's not
- Comments like "Phase 1 simplification" or "Phase 2: do it properly" without a decision authorizing the deferral are red flags

**Substitution detection checklist:**
- Decision says OAuth → code uses header/cookie auth? **SUBSTITUTION**
- Decision says separate DB per tenant → code uses shared DB with org_id filter? **SUBSTITUTION**
- Decision says LLM-based → code uses rule-based WITHOUT a decision explicitly allowing Phase 1 rule-based? **Check the decision** — if it says "Phase 1: rule-based" that's authorized. If it doesn't, it's a SUBSTITUTION.
- Decision says configurable per tenant → code hardcodes values with no override mechanism? **DRIFT** (lesser severity — mechanism exists but config missing)

**Self-check against rationalization:**
Before classifying something as MISSING or DRIFT, ask: "Is there code that does something INSTEAD of what the decision says?" If yes, it's a SUBSTITUTION, not MISSING. Code comments saying "Phase 1" or "TODO: implement properly" do not authorize deviations — only decisions do.

Specific checks:
- **MCP tools**: Compare tools in `src/vyapar/mcp/server.py` against decision 007 + docs/08. Any tool not in the decision is undocumented.
- **API endpoints**: Compare routes in `src/vyapar/api/routes/` against docs/08. Any endpoint not in docs is undocumented.
- **Auth mechanism**: Compare `src/vyapar/api/dependencies.py` and `src/vyapar/auth/` against decision 007. Is the auth mechanism what the decision specifies?
- **Tenant isolation**: Compare DB access patterns against decision 004. Is data physically isolated or filtered?
- **Services**: Compare service behavior against the decision that specifies it.
- **Models**: Compare Pydantic models against docs/04 data model.
- **Agent assignment**: Compare `plan_generation.py` AGENT_ASSIGNMENT against decision 011.
- **Thresholds**: Compare hardcoded values against decision 012.

### Step 5: Check backlog freshness

For each item in `backlog.md`:
1. Is it still relevant? (not already implemented)
2. Does it reference deleted files?
3. Has it been implemented in code without being marked resolved?

### Step 6: Check code for undocumented behavior

Search for patterns that suggest undocumented features:
- Functions/classes not traceable to any decision
- Hardcoded values not in decision 012 or any other decision
- Logic branches that aren't specified in any decision
- Error handling patterns not in decision 009
- Comments containing "Phase 1", "Phase 2", "TODO", "simplification" — each one is suspect until verified against a decision

### Step 7: Present findings

Output a structured report with three sections:

```
## Docs ↔ Decisions Discrepancies
| Location | Issue | Decision | Severity |

## Code ↔ Decisions Discrepancies
| File:Line | What code does | What decision says | Severity |

## Backlog / Tracking Issues
| Item | Issue | Action needed |
```

Severity levels (ordered by seriousness):
- **SUBSTITUTION** — code implements a DIFFERENT mechanism than what a decision specifies. Worst category: the decision exists, code exists, but they disagree.
- **VIOLATION** — code does something no decision authorizes (extra features, undocumented behavior)
- **DRIFT** — code deviates in minor ways from a decision (hardcoded values that should be configurable, minor threshold differences)
- **STALE** — doc/backlog references something that no longer exists
- **MISSING** — decision exists but NO code exists for it (empty gap, not a wrong implementation)

### Step 8: Act (mode-dependent)

**Soft mode (`/full-review` or `/full-review soft`):**
- Present the report
- Do NOT modify any files
- For each issue, state what would need to happen to fix it

**Hard mode (`/full-review hard`):**

Each severity type has a different action:

| Severity | Action | Autonomous? |
|----------|--------|-------------|
| **STALE** | Auto-fix: clean up dead references, mark resolved items | YES — no judgment needed |
| **DRIFT** | Auto-fix: update code to match the decision (decision is the spec) | YES — deterministic |
| **MISSING** | Report only: flag for implementation, do NOT auto-implement | NO — needs implementation work |
| **VIOLATION** | Report only: ask user "revert or create decision?" | NO — product judgment call |
| **SUBSTITUTION** | Report only: ask user "implement the decision properly or create a new decision authorizing the alternative?" | NO — architectural call |

For autonomous fixes (STALE + DRIFT):
1. Make the fix
2. Run critical analysis on the fix: "Does this change correctly match the decision?"
3. Run critical analysis again on the critical analysis: "Did I miss anything?"
4. If both passes confirm the fix is correct → commit
5. If either pass raises concerns → report to user instead of committing
6. After all fixes: run `python -m pytest tests/` to verify nothing broke
7. Commit with message: `Full review hard: fix N STALE + N DRIFT (decisions NNN, NNN)`

For non-autonomous items (SUBSTITUTION + VIOLATION + MISSING):
- Present to user with clear options
- SUBSTITUTION: "Decision NNN says X, but code implements Y instead. Options: (a) implement X as the decision requires, (b) create a new decision authorizing Y"
- VIOLATION: "This code has no backing decision. Options: (a) revert the code, (b) create a decision to authorize it"
- MISSING: "Decision NNN requires X but no code exists. Flag for next /find-gaps cycle."

## Rules

- Decisions are the source of truth. Code must match decisions, not the other way around.
- Hard mode is autonomous for deterministic fixes only. It never makes product or architectural decisions.
- If a drift fix would change user-visible behavior, escalate to user instead of auto-fixing.
- Critical analysis must pass twice before committing any auto-fix.
- In soft mode, NEVER modify files. Report only.
- Be specific: "dependencies.py:10 implements X-Org-Id header auth, but decision 007 specifies OAuth 2.1 + PKCE" not "auth doesn't match"
- Run tests after every auto-fix. If tests fail, revert the fix and report.
- **NEVER rationalize a shortcut as "Phase 1 simplification" unless a decision explicitly authorizes it.** The phrase "Phase 1" in a code comment is not a decision. Only `decisions/*.md` files are decisions.
- **SUBSTITUTION is worse than MISSING.** Wrong code that passes review is more dangerous than no code. Flag substitutions prominently.
