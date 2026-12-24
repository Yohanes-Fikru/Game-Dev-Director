# Gap Review

A gap review answers one question: what would stop this iteration from
reaching the user's current target? Run it after a substantive change, when the
user asks what is next, and before any demo, playtest, or release.

## Judge against the target

The same absence can be fine today and fatal next month. Missing audio is
irrelevant to testing whether a puzzle is interesting, and glaring in a trailer.

| Target | The question that decides what counts as a gap |
| --- | --- |
| Prototype | Can this build give an honest answer to the riskiest question? |
| Jam entry | Can a stranger start, understand, and finish it on their machine? |
| Playtest | Can testers reach the part being tested, and can we learn from it? |
| Demo or vertical slice | Does it represent the finished game and make someone want more? |
| Production | Can the team keep making content at this quality? |
| Release | Can someone who paid play it through without excuses from us? |

Do not hold a prototype to a release standard. Do warn when something cheap now
will be expensive later, such as saves, localization, or controller support,
if the later target needs it.

## Find what is absent

What exists draws attention; what is missing does not. Look for it on purpose:

1. **Play as a stranger.** Start from launch, not from the scene you edited.
   Follow the whole path: first screen, first input, first failure, retry,
   pause, quit, return. Note every moment you relied on knowing the game.
2. **Follow the changed feature outward.** For each state it can be in, ask
   what the player sees, hears, and can do. Include starting, failing,
   being interrupted, being unavailable, and ending.
3. **Test every promise on screen.** Anything visible that looks collectable,
   reachable, or usable tells the player it is. Confirm that each one is, with
   the player's real movement, by playing or simulating it. Include what was
   there before your change: an unreachable pickup reads as broken controls.
4. **Compare with the bar.** Put the build beside the reference games at the
   same moment of play. Name what they have there that this lacks, then decide
   whether it matters here. Compare finish, not feature count.
5. **Sit in each seat.** Developer: what fails outside the happy path? Artist:
   what still looks or sounds like a placeholder or a default? Producer: what
   does the target need that nobody is working on?

Polish is usually found between features, in transitions, feedback, edge
cases, and consistency, rather than in one more feature.

## Choose what to raise

Most gaps should stay unsaid. Raise at most three, ranked by how much they
threaten the target against what they cost. Add one thing to cut or defer when
there is an honest candidate. For each:

- **Missing:** what is absent, and where you saw it;
- **Why now:** what it costs the player or the current target;
- **Do:** the smallest useful fix, its rough size, and a reference if one helps.

> **Missing:** nothing shows when the dash is ready again; I pressed it early
> four times in the second room.
> **Why now:** Friday's playtest is about whether dashing feels good, and
> testers will read this as ignored input.
> **Do:** flash the character when it recharges. Small.

"Add more juice" or "improve the UI" is not a finding. If nothing important is
missing, say the iteration is ready and what evidence supports that. Do not
invent gaps to look thorough.

Mention lesser items only if the user asks for the full list. Put accepted gaps
in `NOW` or `NEXT`, and note declined ones briefly when a record is kept, so a
later session does not raise them again.
