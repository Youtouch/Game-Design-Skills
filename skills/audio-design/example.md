# Worked example: *Bramblewick* chain rooms

Synthetic. Takes the sound choices from the [feedback example](../feedback-and-readability/example.md) and checks them together. No audio has been made or tested.

## 1. Sound table

| Sound | Event | Function | Urgency | Identifiable from | Positional? | Priority group | Visual equivalent |
|---|---|---|---|---|---|---|---|
| Descending tone | leaf wilting (last 1.0 s) | warning | critical when the player is on that leaf | pitch falling, one fixed sound | yes, from the leaf | A | edges brown, 2 Hz flicker |
| Click | leaf opens | orientation: safe to jump now | high | short, bright | yes | A | leaf unfurls |
| Rising pitch | bud swelling | orientation: when the leaf will open | high | rising, 0.8 s | yes | B | bud swells |
| "Tock" | seed misses moss | rejects the action | medium | dull, wooden | yes | B | grey puff, slashed ring |
| Soft "fff" | throw with no seeds | rejects the action | medium | breathy | no | B | empty-hand gesture |
| Rustle | seeds refill | confirms | low | soft | no | C | pouch fills |
| Garden ambience, music | always | mood | none | — | ambience yes, music no | C | — |

## 2. Problems found

1. **A warning from the wrong leaf.** In a two-leaf chain the first leaf can still be alive after the player has moved to the second. With L = 3.0 s (a band 4 room with the slower-wilt assist; two-leaf chains appear only in bands 4–5), if the player lands on leaf 1 at 0.3 s and throws at once, leaf 2 opens at 0.3 + 1.4 = 1.7 s and the player lands on it around 2.3 s; leaf 1's descending tone plays from 2.0 to 3.0 s, while the player stands on a fresh leaf. It sounds like a warning about their own leaf. **Rule:** the wilt tone plays at full level only for the leaf the player is standing on; an empty leaf wilts quietly, positioned at that leaf.
2. **Off-screen leaf.** The [UI review](../ui-and-hud/example.md) found the leaf can sit near the screen edge when the camera frames far ahead. Its tone is positional, so it points toward the leaf; check on TV speakers, where left-right separation is weaker than on headphones.
3. **Variation.** The click and the descending tone each use a single sound with no random variants, so players learn them. The rustle and ambience can vary freely.

## 3. Mix rules for the busiest moment (two-leaf chain)

- **Always audible (group A):** the wilt tone of the leaf under the player; the leaf-open click.
- **Ducked:** ambience and music while the player stands on a wilting leaf.
- **Dropped if three or more group B and C sounds overlap:** the refill rustle (it repeats when the player lands anyway).

## 4. State map

| State | Music | Ambience |
|---|---|---|
| Exploring | full garden theme | birds, wind |
| Standing on a leaf | theme drops to a single layer | wind only |
| Fall and respawn | short soft phrase, no failure sting (pillar: Kind failure) | resumes |

## 5. Checks to run

- Sound only (screen covered after the throw): can players say when to jump in a one-leaf crossing?
- No sound: is the flicker alone enough? (Already required by the accessibility review.)
