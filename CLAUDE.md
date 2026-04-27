## Invariant: Decisions are law

Every code change must trace to a decision in `decisions/`. The code does what the decision says exactly — no simpler version, no workaround, no shortcut. If a decision is too hard to implement now, leave it unimplemented and track the gap in `backlog.md`. **MISSING is acceptable; SUBSTITUTION is not.**

See `docs/process.md` for the pre-flight checklist, plane/database routing (decisions 002/024/025), governance rules, and slash commands (`/find-gaps`, `/resolve-gap`, `/full-review`).

## Per iteration

- Update `CHANGES.md` with the change.
- Commit citing the decision: `Implement X per decision NNN`.
- Keep `README.md` current.
