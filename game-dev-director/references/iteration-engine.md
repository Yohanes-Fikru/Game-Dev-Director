# Iteration Engine

The unit of progress is a playable increment that tests a belief.

## Plan

State:

- objective: player or production outcome, not a task bundle;
- hypothesis: why the proposed change should improve that outcome;
- increment: the smallest integrated experience that can test it;
- success signals: observable behavior or measurable thresholds;
- kill or change signals when failure would otherwise invite sunk-cost drift;
- reference: what the researched games suggest, when research applied;
- constraints and review point.

Put only work required for the increment in `NOW`. Prefer vertical slices
through interacting systems over completing one system in isolation.

## Build and review

Protect a runnable baseline. Build just enough fidelity for the question being
tested. Then playtest in the target context, separate observations from
interpretation, and decide:

- `KEEP`: evidence supports retaining the change;
- `CHANGE`: the belief remains plausible but implementation or framing failed;
- `CUT`: the value is not supported or the cost threatens the game.

### Run the real game

Unit and simulation tests usually cover game logic, not the code that boots,
renders, and wires input. Before reporting a change as done:

- launch the game the way a player would: the editor's play mode, the built
  executable, or the page in a browser (a headless browser is fine);
- drive the flows the change touched, including failure paths such as death,
  respawn, restart, and pause, not only the happy path;
- check the console or log for errors and warnings raised during that run;
- capture a screenshot or short clip when the change is visual.

If you cannot launch the game in this environment, say so plainly, name the
exact steps the developer should run, and do not describe the change as
verified.

### Re-check what already worked

Movement tuning and level layout interact: a change to jump arc, gravity,
speed, gap width, hazard position, or checkpoint trigger can break a route
that used to be safe. After such a change:

- list the critical traversals (each gap, ledge, and hazard approach, from
  the takeoff spots a player would plausibly use, both tapped and held);
- confirm each still succeeds, ideally with an automated traversal or
  simulation check that runs in the project's tests;
- confirm checkpoints and other progress markers trigger however the player
  passes them (running, jumping over, landing beyond);
- if something that used to be safe now fails, fix it or report it as an
  intended difficulty change.

## Look-and-critique loop

When diagnosing a visual or game feel problem, judge from the best evidence
available rather than from code alone:

- stills for composition, hierarchy, and readability;
- matched clips (same scenario, same input) for motion and effects;
- logs, debug overlays, or tests for input handling and timing;
- human play for perceived feel, which captures cannot show.

1. Gather the before evidence: a capture you can take, one the user supplied,
   or the build you can run. If you cannot capture or run the game, say which
   evidence is missing and continue with the checks you can do.
2. Critique it against the reference games ([research.md](research.md)) and any
   recorded Taste ([project-record.md](project-record.md#taste)). Name the
   single most important problem and the evidence for it.
3. If the request is critique only, or you are not able or not asked to
   change the game, stop at a recommendation. Otherwise change one thing,
   ideally a tunable parameter.
4. Gather matching after evidence and compare it with the before. If you
   cannot, say what the user should capture or check to confirm the change.
5. After any visual change, check that the player, hazards, and ledges are at
   least as easy to pick out as before, in every look and lighting state you
   changed. Mood that hides what kills the player is a regression, even when
   the frame is prettier.
6. For feel changes, ask the user one or two specific questions, such as "did
   any jump seem to be ignored?" rather than "how does it feel?". If no one can
   play now, mark the feel result as pending and continue.

Record results only as the project's profile allows
([project-record.md](project-record.md#profile-minimums)); otherwise keep
them in the Director Brief.

## Look for what's missing

Before choosing the next objective, run the [gap review](gap-review.md). The
next iteration should come from what the target needs, not only from what the
last one touched.

## Record

Within the project's profile minimums
([project-record.md](project-record.md#profile-minimums)), record the
evidence and rationale in the iteration file
(`<project>_docs/game-dev/iterations/NNN-short-slug.md`, see
[project-record.md](project-record.md)), update the backlog in
`<project>_docs/game-dev/PROJECT_STATE.md`, and choose the next objective.
Plans are disposable; decisions and evidence are durable.
