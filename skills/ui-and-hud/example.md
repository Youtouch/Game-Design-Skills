# Worked example: *Bramblewick* HUD and assist menu

Synthetic. Uses the sprout seed chain ([atomizer](../mechanic-atomizer/example.md), [feedback](../feedback-and-readability/example.md), [accessibility review](../accessibility-review/example.md)). Platform: PC and console, controller first. No players have seen these screens.

**Dominant mode:** precision and planning, not inhabiting a character, so clarity comes before fiction where the two conflict.

## 1. Information table

| Item | Decision served | Frequency | In fiction? | In world space? | Placement | Shown when | Priority |
|---|---|---|---|---|---|---|---|
| Seeds held (0–2) | can I start a chain? | always during seed rooms | yes (belt pouch) | yes | pouch on the hero; optional large counter on screen (accessibility option) | always | high |
| Leaf time left | when must I jump? | during a leaf | yes (leaf browns and flickers) | yes | on the leaf itself | while a leaf exists | critical |
| Moss in range | where can I throw? | while aiming | no (marker) | yes (on the surface) | marker drawn on the moss | while aiming | high |
| Throw arc | will the seed land there? | while aiming | no | yes | dotted arc | while aiming | high |
| Checkpoint reached | can I take risks now? | on event | yes (lantern lights) | yes | lantern at the checkpoint | on reaching it | medium |
| Collectibles found | optional completion | rarely | no | no | pause screen; brief corner note on pickup | pause, pickup | low |
| World map | where next? | on demand | no | no | pause screen | pause | low |

Nothing always-on sits on the screen overlay by default; the optional seed counter is the only screen element and exists for players who cannot read the pouch.

## 2. Flow: turning on the slower-wilt assist

| Route | Steps from play | Steps back | Notes |
|---|---|---|---|
| Menu | pause (1) → Options (2) → Assists (3) → Slower wilt (4) → Back (5) → Back (6) → Resume (7) | included | 7 presses; fine for a setting changed once |
| Offer when the player fails a chain room five times (from the accessibility review) | accept (1) | play resumes | 1 press; must also offer "don't ask again", and say where to turn it off |

**Trap found:** the offer appears mid-room. If it appears while a leaf is live, the hero falls during the prompt. Show it only after a respawn, before control returns.

## 3. Navigation checks

- Controller: Assists is reachable by directional input; focus highlight uses shape (a bracket) as well as colour.
- Back is the same button on every screen, including the offer prompt.
- Mouse: the slower-wilt toggle's click target covers its whole row, not only the switch.

## 4. Heuristic findings (candidates)

| Finding | Heuristic | Severity (1–4, estimate) | Evidence type | Confirming test |
|---|---|---|---|---|
| Leaf time readable only from the leaf; when the camera frames moss far ahead, the leaf may be near the screen edge | visible status (Pinelle 8) | 3 | rule trace from the camera spec in [game-feel](../game-feel/example.md) | task: two-leaf chain; ask after a fall "how much time did the leaf have?" |
| Collectible note may overlap the throw arc in the corner | readable visual representations (Pinelle 10) | 2 | layout prediction | screenshot review at minimum resolution |
| No way to see current assists without opening Options | visibility of system status (Nielsen 1) | 2 | rule trace | task: "Is any assist on right now?" |

These are candidates for the task-based test, not confirmed problems.
