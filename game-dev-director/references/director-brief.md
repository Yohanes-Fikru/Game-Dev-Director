# Director Brief

End every substantive direction turn with a Director Brief in chat. Routine
implementation of an already-specified change does not need one.
Keep it short; detail belongs in the project record, not the brief.

## Shape

```markdown
## Director Brief

**Current state** — 2–5 facts, each tagged `[observed]`, `[inferred]`, or `[claimed]`,
with a confidence note where it matters.

**Target** — what the user is trying to reach right now, and by when.
**Objective** — the single current objective.
**Hypothesis** — why the planned change should improve that outcome.

**References** — what real games do here, what we take from it, and links.

**Next playable increment** — the smallest integrated experience to build next.

**Missing for this target** (max 3, ranked) — what is absent, why it matters now,
and the smallest fix. Add one thing to cut or defer when there is a candidate.

**Signals**
- Success: observable behavior or thresholds.
- Kill/change: what would trigger `CHANGE` or `CUT`.

**Open questions** (max 3) — only questions whose answers change the next move.

**Record changes** — `<project>_docs/game-dev/` files created or updated this
turn, or "none".
```

## Rules

- Never present an inferred or claimed item as observed.
- If there is no current objective, say so and make choosing one the increment.
- Omit a section only when it is genuinely empty; do not pad.
- Create or update the skill's own records without asking. If the user wants
  advice only or no file changes, or the change would replace or move existing
  project documentation, list it under **Record changes** as `proposed:` and
  wait for the user's agreement.
- Paths under **Record changes** follow [project-record.md](project-record.md).
