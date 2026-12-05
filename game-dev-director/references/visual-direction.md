# Visual Direction

Judge visuals from what is on screen, not from what the code or asset list
says. Use a capture at the target resolution and aspect ratio (one you take
or one the user supplies), critique it against the checks below and any
recorded taste, and change one thing at a time. If no capture is possible,
say so and limit the critique to what the evidence supports. Engine, art, and shader skills govern how to make the
change; this guide decides what to change and why.

## Readability checks

Run these on a screenshot or short clip of real gameplay, not on isolated
assets:

- **Grayscale test:** Desaturate the frame. The player, threats, and
  interactable objects should still separate from the background by value
  (lightness), not by hue alone. This checks hierarchy; it does not verify
  color-blind accessibility (see [UI and text](#ui-and-text)).
- **Squint or blur test:** Blur or shrink the frame. The first thing you see
  should be the most important thing.
- **Silhouette test:** Fill characters, enemies, and key props with flat black.
  Each type should be recognizable by shape alone, and distinct from the
  others.
- **Motion test:** In a clip, important moving things should stand out from
  ambient motion (foliage, particles, parallax).

## Visual hierarchy

Rank what the player must see, typically: player > immediate danger >
interactables and rewards > navigation cues > background. Express that rank
with contrast, saturation, detail density, edge sharpness, and motion. The
background should usually be lower in contrast and detail than the play
layer. When everything is bright, saturated, or detailed, nothing reads.

## Consistency

Inconsistency reads as low quality faster than low fidelity does. Check:

- one pixel density or texel density (no mixed-resolution pixel art);
- one light direction and shadow treatment;
- one line weight and outline rule;
- a deliberate, limited palette with roles (play layer, background, UI,
  danger, reward);
- one animation style and frame rate per layer;
- one UI typeface family and icon style.

## UI and text

- Text is legible at the target resolution, device, and viewing distance
  (couch, handheld, desktop).
- UI does not cover the play space where action happens.
- State the player needs during action (health, ammo, cooldown) is readable
  at a glance, ideally near the point of focus.
- Contrast meets accessibility norms for text.
- Color is never the only signal: critical states (danger, team, rarity,
  status) also differ by shape, icon, pattern, or label. When color carries
  important distinctions, check them with a color-vision-deficiency simulator
  rather than inferring from grayscale.

## Taste profile

Generic "good-looking" defaults drift toward a bland average. Anchor visuals
and feel in the user's taste, stored as described in
[project-record.md](project-record.md#taste):

- **References:** games, films, art, or images, each with the specific quality
  liked ("the hit flash in X", "the muted palette of Y"), not the whole work.
  References inspire; do not copy a specific game's characters, art, or look.
- **Adjectives made concrete:** translate words into checkable targets, e.g.
  "punchy = short hitstop + strong impact sound + small shake",
  "cozy = warm low-contrast palette, rounded shapes, slow easing".
- **Never list:** things the user dislikes or wants to avoid.
- **Verdicts:** approved and rejected changes with the reason, kept when they
  reveal a durable preference. Read them before proposing visual or feel
  work.

If no taste is recorded, use the direction the project already shows (its
art, the game promise, existing style docs) and proceed with reversible
work. When visual direction itself is the objective and genuinely open, ask
for two or three references and one "never" as part of your 1–3 questions;
do not block a readability or consistency fix on it.

## Critique output

When critiquing a capture, report: what reads well, the single most important
problem with the check that found it, the proposed change, and how the next
capture will show whether it worked. Offer two or three contrasting options
only when direction is genuinely open; otherwise recommend one.
