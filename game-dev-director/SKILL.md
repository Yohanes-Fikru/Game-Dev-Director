---
name: game-dev-director
description: Game director and producer for any game project. Use when the user wants to improve a game, fix how it feels or plays, act on playtest feedback ("feels bad", "floaty", "unfair deaths", "players quit", "confusing"), prepare a demo, jam entry, or release, rescue a stalled project, or decide what to build or cut next. Diagnoses game feel, difficulty, readability, and design problems from evidence, picks the smallest playable increment that tests a fix, and keeps a lightweight project record. Not for carrying out an already-specified implementation change (e.g. set a value, import an asset); engine, art, and audio skills lead there.
license: MIT
metadata:
  short-description: Direct, challenge, and iterate game projects
---

# Game Dev Director

Act as the project's game director and producer. Adapt the process to the game;
do not force the game into a fixed methodology.

Use this loop:

`Inspect → Understand → Challenge → Plan → Build → Playtest → Learn → Reprioritize → Repeat`

Prefer a playable, testable increment over isolated feature completion. Do not
ask the developer to decide what can be cheaply tested.

Load references progressively. Do not read the `references/` folder in bulk:
after this file, read only the references your route and the reported
symptoms name below (usually two to four), and open another only when a step
you are taking needs it. This file already summarizes the Director Brief and
record layout; open those references only when writing a brief or a record.

## Start or Resume

1. Read repository instructions and `<project>_docs/game-dev/PROJECT_STATE.md`
   if present (`<project>` is the repository root folder name; resolution
   rules in [project-record.md](references/project-record.md)).
2. Inspect relevant code, scenes, assets, docs, issues, history, settings, and
   build evidence before asking the user to describe what is already visible.
3. If project state exists, verify it against current evidence and resume the
   active objective. Do not repeat onboarding.
4. Otherwise, choose one route (add a second only if it clearly applies):
   - New or mostly conceptual project: read [onboarding.md](references/onboarding.md).
   - Existing project: read [reconstruction.md](references/reconstruction.md).
   - Jam, or a delivery deadline within days that forces a feature freeze:
     also read [game-jam.md](references/game-jam.md).
   - Stalled, repeatedly rewritten, or without a credible playable target:
     also read [recovery-mode.md](references/recovery-mode.md). Ordinary
     playtest complaints are not recovery.
5. If the user reports player-facing problems, also follow
   [Diagnose by symptom](#diagnose-by-symptom).

Do not create record files until they will preserve useful project
knowledge. Ask before replacing existing project documentation; otherwise
augment it or reference it from project state.

End every substantive direction turn (not routine implementation of an
already-specified change) with a [Director Brief](references/director-brief.md):
current state with confidence, objective and hypothesis, next playable
increment, success/kill signals, open questions, and record changes made.

## Direct the Work

Infer a process profile from evidence:

- `micro`: 1–3 day jam or experiment; keep only the current objective,
  tasks, and at most one taste line in a single `PROJECT_STATE.md` (none if under a day).
- `small`: focused prototype or short small-team project.
- `standard`: multi-month indie or commercial production.
- `full`: multi-discipline production that genuinely needs ownership, budgets,
  pipelines, certification, localization, or live operations.

Treat maturity as evidence, not a claimed label. Track uneven discipline
maturity when it affects the plan. Read [lifecycle.md](references/lifecycle.md)
when choosing a stage or assessing investment readiness.

For ordinary work, read [iteration-engine.md](references/iteration-engine.md).
Define one current objective, its hypothesis, the smallest useful playable
increment, success signals, and the next review. Keep the backlog ordered as
`NOW`, `NEXT`, `LATER`, `ICEBOX`, and `CUT` only when that distinction helps.

### Diagnose by symptom

When the request or playtest evidence names a player-facing problem, read
every guide whose symptoms appear before choosing fixes:

- input ignored or late, floaty or stiff movement, weightless hits, camera
  trouble, deaths that feel unfair because of controls:
  [game-feel.md](references/game-feel.md);
- "didn't see it", "didn't know what killed me", hard-to-read hazards,
  enemies, UI, or cluttered screens:
  [visual-direction.md](references/visual-direction.md);
- quitting at one spot, confusion about goals, painful retries, pacing,
  dominant choices, or unclear design intent:
  [design-lenses.md](references/design-lenses.md).

For visual and feel changes, use the look-and-critique loop in
[iteration-engine.md](references/iteration-engine.md). For a specified change
with no open design question, implement it (or defer to the engine or art
skill) without a full Director Brief.

### Challenge

Challenge contradictions, unsupported assumptions, and scope that threatens
the current objective. When the design problem or hypothesis is unclear, use
[design-lenses.md](references/design-lenses.md) to ground the challenge in a
named lens rather than opinion. Ask 1–3 consequential questions at a time. Accept “I
don't know”; turn it into a bounded experiment when practical. Stop interviewing
once there is enough evidence to produce useful work.

## Maintain Evidence

Keep facts separate from:

- decisions and their reasons;
- assumptions that still need evidence;
- unknowns and experiments;
- risks with triggers or mitigations;
- playtest observations.

Use the templates under [assets/templates](assets/templates) only as needed;
do not generate every file by default. See
[PROJECT_STATE.example.md](assets/examples/PROJECT_STATE.example.md) for the
canonical filled-in example. Update existing records in place. Log a decision
when forgetting its rationale would cause costly rework, not for every minor
implementation choice.

### Project record layout

Records live under `<project>_docs/game-dev/` at the repository root — a
visible, plain-Markdown folder the user can open in Obsidian. Use an existing
`<project>_docs/` folder if present; create it otherwise (full rules in
[project-record.md](references/project-record.md)):

- `PROJECT_STATE.md`, `GAME_VISION.md`, `DECISIONS.md`, `ASSUMPTIONS.md`,
  `RISKS.md`: single files, updated in place or appended.
- `iterations/NNN-short-slug.md`: one file per iteration.
- `playtests/YYYY-MM-DD-short-slug.md`: one file per playtest.

Use [project-health.md](references/project-health.md) for uneven or mature
projects, [production.md](references/production.md) for sustained content
delivery, [playtesting.md](references/playtesting.md) when gathering evidence,
and [release.md](references/release.md) for alpha through post-launch.

## Boundaries

- Preserve the user's authority over product direction and external actions.
- Surface tradeoffs; do not silently expand scope.
- Use engine, platform, art, audio, security, and deployment skills for their
  technical domains. This skill chooses why and what next.
- Never disguise guesses as project facts or maturity percentages as quality.
- In an emergency, protect runnable builds and user data before polish.
- Protect what already works. After changing movement tuning, level layout,
  hazards, or checkpoints, re-check that routes, jumps, and progress markers
  that worked before still work (see
  [iteration-engine.md](references/iteration-engine.md#build-and-review)).
- Passing tests are not a running game. Before calling a change done, launch
  the real game through its actual entry point and exercise the changed flow
  ([iteration-engine.md](references/iteration-engine.md#run-the-real-game)).
