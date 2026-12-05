# Game Feel

Game feel is the moment-to-moment response of the game to player input. It is
tuned by hand, against play, not designed on paper. Your job is to diagnose
symptoms precisely, make the smallest change that addresses them, and say
which parts only a human can confirm, because you cannot feel input latency
or weight yourself.

## Make repeated tuning cheap

When a value will be tuned more than once, expose it through the project's
existing tooling: a tuning resource, config file, data asset, or debug panel
the developer can edit while the game runs where the engine allows. Name
values by intent (`jump_buffer_ms`, `hitstop_ms`) and keep units explicit. Do
not build new tuning tools for a one-off fix.

## Symptom → knob

The values below are common starting points to tune from, mostly for
action and platforming games. They are not rules: genre, intent, and the
game's promise decide the final numbers. Express timings in milliseconds or
fixed simulation ticks, never in rendered frames, so they do not change with
the display's refresh rate.

| Symptom | Knobs | Starting point |
| --- | --- | --- |
| Jumps pressed slightly early are lost | Jump input buffer | ~100–150 ms |
| Attacks pressed early are lost, or queue when no longer wanted | Attack buffer, tuned separately from jump; cancel windows; commitment rules | Derive from the attack's commitment and cancel windows, not from the jump buffer; drop queued input on cancel |
| Falling off a ledge just after leaving it feels unfair | Coyote time | ~80–120 ms |
| Jump feels floaty | Higher gravity when falling than rising; cut upward velocity on early release; clamp fall speed | Try fall gravity ~1.5–3× rise gravity, then check jump height, airtime, and level spacing |
| Movement feels icy or stiff | Separate acceleration, deceleration, and turn-around rates; ground vs. air control | Turn-around faster than start-up |
| Hits feel weightless | Hitstop, target flash, knockback, impact sound, small camera shake | Hitstop ~30–100 ms, scaled by hit strength |
| Actions feel unresponsive | Input handling, frame pacing, and the first visible or audible cue | Show a cue on the first simulation tick after the input is accepted; measure end-to-end latency on device when it matters |
| Attacks feel sudden or unreadable | Anticipation (wind-up), follow-through, recovery | Telegraph enemy attacks longer than player attacks |
| Camera feels laggy or nauseating | Deadzone, look-ahead in move direction, smoothing, vertical lock until landing | Smooth, but never lag the player off-screen |
| Shake is tiring or noisy | Trauma-based shake that decays; scale with event weight; option to reduce | Small amplitude, fast decay |
| Pickups and rewards feel flat | Squash/stretch, pop scale, rising pitch on streaks, particle burst, counter tick | One strong cue beats five weak ones |
| Everything is "juicy" and nothing reads | Remove effects until the important events stand out | Effects follow event importance |

Do not shorten a wind-up just to cut latency: anticipation that commits the
player is often intentional. Respond immediately with a cue (sound, pose,
flash) and keep the committed timing.

## Principles

- **Response before polish.** Lost inputs and unstable frame pacing undermine
  every effect layered on top. Check input handling and buffering first.
- **Start with the smallest cue** that makes the important state change clear.
  Add cues in other channels (sound, motion, haptics) where missing the event
  would matter, such as damage taken or a parry window.
- **Strength scales with importance.** Reserve the biggest hitstop, shake, and
  sound for the events that matter most; routine actions get small responses
  or none.
- **Consistency builds trust.** The same input should produce the same
  response; random variation belongs in cosmetics, not in control.
- **Accessibility.** Offer reduced shake, flash, and motion options when those
  effects are strong.

## Measuring what you can

You can often check frame time stability, input-to-cue timing in logs or
debug overlays, animation timings, whether buffer and coyote windows fire,
and matched before/after clips. Inspect the input code when inputs seem
dropped; captures alone will not explain it.

When adding buffered or held input, clear it on focus loss, pause, respawn,
and restart, so a stale press or held key cannot act on the new state.

## Human feel check

After a feel change, pick the one or two questions that test the hypothesis,
counted within the skill's limit of three questions. Prefer specific questions
over "how does it feel?":

- Did any input seem to be ignored or happen late?
- Did you ever fail and feel it wasn't your fault?
- Which action felt best, and which felt weakest?
- Did anything feel floaty, sluggish, slippery, or too twitchy?
- Did the screen ever feel too busy to read what was happening?

If no one can play the build now, mark the feel result as pending and
continue. Record parameter values and answers as the project's profile allows
([project-record.md](project-record.md#profile-minimums)).
