# Design Lenses

Use these lenses to diagnose a design problem, to challenge a proposal, or to
choose what a playtest should answer. They are diagnostic tools, not a theory
to apply wholesale: pick the one or two lenses that bear on the current
objective and ignore the rest.

For each lens: ask the questions, look for the symptoms in builds and
playtests, and prefer the cheap test over debate.

## Core loop

- **Ask:** What does the player do every few seconds, every few minutes, and
  every session? What does each layer reward, and does it feed the next layer?
- **Symptoms:** Players can't say what they are trying to do; the
  moment-to-moment action is fine but nothing pulls them onward; or the
  meta-progression is compelling but the second-to-second play is a chore.
- **Cheap test:** Strip the game to the innermost loop with placeholder art,
  keeping the smallest context the intended experience depends on. If it
  isn't engaging for a few minutes, treat that as a hypothesis to examine,
  not a verdict: management, narrative, and long-arc games may draw their
  appeal from accumulated consequences.

## Meaningful decisions

- **Ask:** What choices does the player make, and what do they trade off? Is
  there a dominant option? Is the information to choose well available?
- **Symptoms:** Everyone converges on one build, weapon, or route; players
  choose randomly; choices feel cosmetic; or analysis paralysis stalls play.
- **Cheap test:** Log or observe choices across a few sessions. A choice taken
  by nearly everyone, or by nobody, needs a reason to exist.

## Challenge and flow

- **Ask:** Does difficulty rise with skill? Is failure fast, fair, legible, and
  instructive? Is there rest between peaks?
- **Symptoms:** Quits at the same spot; failures blamed on the game ("I
  didn't see that"); long retry walks; boredom in the middle third.
- **Cheap test:** Mark deaths, quits, and retries on a level map or timeline.
  Clusters suggest spikes; empty stretches may be flat pacing or deliberate
  rest. Confirm with observation and player reports before changing either.

## Teaching and onboarding

- **Ask:** What must a player understand in the first 60 seconds, the first 5
  minutes, and the first session? Can the space and feedback teach it before
  text does?
- **Symptoms:** Players skip text then flounder; a mechanic is discovered late
  or never; players ask "what do I do?"
- **Cheap test:** Watch a new player with no verbal help. Note the first moment
  of confusion; that is the next onboarding fix.

## Feedback and readability

- **Ask:** Does every player action produce an immediate, distinguishable
  response? Can the player read state (health, danger, cooldowns, reward) at a
  glance? If the diagnosis points at response timing, continue in
  [game-feel.md](game-feel.md); if at hierarchy or readability, in
  [visual-direction.md](visual-direction.md).
- **Symptoms:** "Did that hit?"; damage taken without noticing; players
  ignore a system that is working but invisible.
- **Cheap test:** Mute the audio, then grayscale the screen. Whatever stops
  being readable relied on that channel alone.

## Systems, economy, and feedback loops

- **Ask:** Which resources flow in and out? Do positive loops let leaders run
  away? Do negative loops erase player effort? What is the sink for every
  source?
- **Symptoms:** Late-game inflation; one early advantage decides the outcome;
  grinding beats playing well; currencies nobody spends.
- **Cheap test:** Simulate or spreadsheet the economy for a few hours of play
  before tuning by hand.

## Pacing and structure

- **Ask:** Where are the peaks of tension and the moments of release? Does
  novelty arrive before familiarity turns into boredom?
- **Symptoms:** Fatigue in long stretches of the same activity; a strong
  opening followed by a sag; climaxes without build-up.
- **Cheap test:** Sketch an intensity curve over a level or session and
  compare it to observed playtest engagement.

## Player motivation and fantasy

- **Ask:** What fantasy does the game promise (see `GAME_VISION.md`), and do
  the mechanics deliver it? Which motivations does it serve: mastery,
  discovery, expression, story, social, collection?
- **Symptoms:** The theme says "powerful wizard" while the play feels like
  inventory management; features serve a motivation the target player
  doesn't have.
- **Cheap test:** Ask playtesters to describe the game in one sentence
  afterwards and compare it with the promise.

## Using a lens in the loop

When a lens exposes a problem, turn it into an iteration objective with a
hypothesis and signals ([iteration-engine.md](iteration-engine.md)). Name the
lens in the Director Brief when it drives a challenge, so the user sees the
reasoning rather than an opinion.
