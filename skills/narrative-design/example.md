# Worked example: narrative pass for *Bramblewick*

Synthetic. Uses the *Bramblewick* project from the [GDD example](../game-design-doc/example.md) and the sprout seed from the [atomizer example](../mechanic-atomizer/example.md). Nothing here was playtested; effects on players are predictions.

**Draft premise (as the team wrote it).** The hero is the last gardener of a dying forest and must heal it, world by world, by planting seeds. Pillars: Plan, then move. Growth is temporary. Kind failure. Writing budget: one part-time writer, no voice.

## 1. Purpose and role

- **Purpose:** give the seed a reason to exist and give each world a mood. The story is context and theme, not the reward; most players come for the platforming (team assumption, to confirm with the audience research).
- **Role:** the hero is a gardener's apprentice. The player and the hero learn the forest's rules together, so there is no knowledge gap to manage.

## 2. Rules against fiction

| Story claim | Rule or behaviour | Effect on the player (prediction) | Intended? |
|---|---|---|---|
| You heal the forest | every leaf wilts after 3.0 s; nothing the player grows lasts | the central verb contradicts the promise: players may read the seed as failing at its job | **no** |
| The forest is dying | seeds refill for free on touching ground | the world is generous, not scarce | partly: fits "Kind failure" |
| Falling is a setback | respawn is short and nearby | stakes stay low | yes |

The first row is the finding. Two repairs, each keeping the rule (which a pillar protects):

- **Change the claim:** the forest is not dying; it lends its growth and takes it back. The apprentice learns to borrow, not to own. This fits "Growth is temporary" and turns the wilt into the theme.
- **Keep the claim and add an arc:** each world ends with one permanent bloom the player earns. The wilt stays the rule; healing becomes the long arc.

Recommendation: change the claim. This is a story change only; no rule changes. A single permanent bloom as the final beat could make the ending land harder because nothing else lasted, but it contradicts the pillar as worded ("nothing the player plants lasts"), which the [GDD example](../game-design-doc/example.md) already asks the team to settle. It is a team decision, not a writing choice.

## 3. Beats and channels

| Beat | Must know? | Channel | Alternative | Cost |
|---|---|---|---|---|
| Seeds come from the forest | yes | enacted: the first seed is handed over by a branch that lowers itself | told (one text card) | one animation |
| Growth is borrowed | yes | enacted: the first leaf wilts while the player stands on it, over a floor (kind failure) | told by a mentor | none beyond the level |
| What happened to the old gardeners | no | embedded: abandoned tools beside moss that has no seeds left | told in a journal | props and cues |
| The forest's mood per world | no | evoked: autumn wood, flooded grove, frozen canopy | — | art direction |
| Final bloom (only if the team allows an exception to the pillar) | yes, at the end | enacted: the last seed grows a tree in the hub that stays, as scenery, not a platform | cutscene, or drop the beat | a pillar exception; if allowed, a special case for `systems-interaction-map` |

Required understanding (beats 1 and 2, and 5 if kept) is never only embedded.

## 4. Choice structure and content

The main line is a gauntlet: linear, with optional secret rooms that rejoin at once. A companion moth comments on what the player is doing, chosen by world state (salience-based): falls in the last minute, seeds held, time on a leaf. Defaults first (one line per situation), specific variants later.

Content estimate for 6 situations with 3 variants each: 6 × 3 = 18 lines. For comparison, the team's earlier idea of four two-way story choices would need 2 + 4 + 8 + 16 = 30 scenes after the opening without rejoining (16 endings), or 4 × 2 + 5 = 13 scenes if every choice rejoins. With one part-time writer and the story's job being context, the gauntlet plus barks fits; branching does not serve the purpose.

## 5. Risks and the check

- **Risk:** barks repeat. Check the number of times each line fires per session in a playtest build, and add variants where one fires most.
- **Risk:** players read the wilt as failure even with the new framing. **Retell check:** after World 1, ask "What do the seeds do, and why do the leaves disappear?" Compare answers with the intended "the forest lends growth and takes it back". A mismatch in most sessions points at beat 2's delivery, not at the rule.
