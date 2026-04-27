---
name: resolve-gap
description: Resolve an implementation gap doc into decisions, docs updates, and deferrals.
---

# Resolve Implementation Gap

Resolve an implementation gap doc by extracting decisions, updating specs, and tracking deferrals.

## Input

The argument is a path to an implementation doc (e.g., `implementation/03-continuous-monitoring.md`). Read it fully before proceeding.

## Process

### Step 1: Triage

Read the implementation doc line by line. Classify every section into one of four buckets:

| Bucket | Criteria | Destination |
|--------|----------|-------------|
| **Decision ready** | Clear recommendation exists or the answer is obvious from context | `decisions/` |
| **Needs user input** | Multiple viable options, no clear winner, or policy/product judgment call | Ask the user |
| **Design detail** | Implementation behavior, planner logic, or engineering guidance | Fold into relevant `docs/` section |
| **Deferred** | Not needed for current phase, or needs real data/usage to decide | `open-questions.md` or `backlog.md` |

### Step 2: Present the plan

Show the user a summary table:

```
Section → Bucket → Proposed action
```

For "Needs user input" items, present the options clearly and ask for a decision before continuing. Do NOT proceed past this step until the user confirms or provides input on all items that need their decision.

### Step 3: Execute (only after user confirms)

For each section, in order:

1. **Decisions**: Create a decision record in `decisions/` following the format (Context → Decision → Rationale → Implications). Use the next sequential number.

2. **Docs updates**: Fold design details into the relevant `docs/` file. Find the right section — don't just append. Link back to decisions where relevant.

3. **Deferrals**: Add unanswered questions to `open-questions.md` (bucketed by area, with priority). Add known future work to `backlog.md`.

4. **Verification**: Do a final line-by-line check of the original implementation doc. Confirm every piece of content has landed somewhere. List what went where.

5. **Cleanup**: Delete the implementation doc. Update `implementation/README.md`.

6. **Changelog**: Add an entry to `CHANGES.md` following the repo's structured format.

7. **Commit**: Stage and commit all changes with a meaningful message.

## Rules

- Never skip the user confirmation step. If there are items needing user input, stop and ask.
- Never lose content. Every line in the implementation doc must end up somewhere.
- Keep decision records short and self-contained.
- When updating `docs/`, find the right existing section — don't create new files unless absolutely necessary.
- Link everything: decisions reference each other, docs link to decisions, open-questions link to decisions when answered.
