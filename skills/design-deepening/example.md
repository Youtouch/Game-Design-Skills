# Worked example: deepening the sprout seed

Synthetic. Builds on the sprout seed used across the Rational Game Design examples ([atomizer](../mechanic-atomizer/example.md), [difficulty matrix](../difficulty-matrix/example.md)). All values are design estimates, not playtested. No players were observed; every finding below is a rule trace, a calculation or a prediction, and is marked as such.

**Request.** "By World 3 the seed feels like a key that opens one door per room. How do we make it deeper for Worlds 3–4 without a new power?"

**Pillars.** Plan, then move. Growth is temporary. Kind failure.

**Current rules.** Throw a seed at moss (range 6 m, windup 0.2 s, flight about 0.4 s at range); after a 0.8 s delay a 1.5 m leaf opens, lasts 3.0 s, flickers and wilts. Two seeds, refilled on touching ground. Hero runs at 6 m/s; running jump 4.5 m; jump airtime about 0.6 s.

## 1. Decision inventory

| Decision | Options | Properties present / missing | Evidence type |
|---|---|---|---|
| Which moss to throw at | usually one patch in reach (assumption about the current World 2–3 layouts) | no trade-off; situation decides for the player | layout assumption, to check against the level plans |
| How many seeds to use | chains need at most two, and the player carries two | solved: use both when needed; refill on the next ground removes any long-term cost | rule trace |
| When to jump | after the leaf opens, before it wilts | timing skill, not a choice; fine as execution | rule trace |
| When to throw | as soon as in range, or early while still running | the only choice with a skill difference (see the ladder) | rule trace |

Reading: the seed is execution-deep and decision-thin. That conflicts with the "Plan, then move" pillar, so shallowness here is a defect, not a style.

## 2. Skill ladder

| Rung | What the player does | What blocks the next rung |
|---|---|---|
| Novice | stops at the edge, throws, waits for the leaf, jumps | — |
| Practised | throws on the approach to cut the wait | — |
| Expert (intended) | crosses a leaf gap without slowing down | **capped by the rules**: calculation below |

**Calculation (rule trace under stated assumptions).** Assume the hero can throw while running, the windup does not slow the run, the leaf grows where the seed lands, and the leaf must be open when the hero lands on it. The leaf opens 0.2 + 0.4 + 0.8 = 1.4 s after the throw starts. Landing comes 0.6 s after take-off, so take-off can be no earlier than 0.8 s after the throw: the hero must start the throw at least 6 × 0.8 = 4.8 m before the edge. From a leaf the hero clears at most 3.0 m, so the leaf's far end must lie within 3.0 m of the far side. For the narrowest one-leaf gap (6 m) that puts the leaf's centre at least about 2.25 m past the edge, and for the 8 m gap of band 3 at least about 4.25 m. The no-stop throw therefore spans at least about 7.05 m (6 m gap) or 9.05 m (8 m gap), both beyond the 6 m range. With the moss 2.25 m out and a throw at full range, the hero starts 3.75 m from the edge, takes off at about 0.63 s, lands at about 1.23 s and waits about 0.2 s for the leaf. No one-leaf gap allows a no-stop crossing with this tuning.

Whether experts would want that line is a prediction. The trace only shows the rules forbid it.

## 3. Diagnosis

| Type | Evidence | Rival explanation |
|---|---|---|
| Single valid option (which moss) | layout assumption | the levels may already offer choices that players do not notice (a readability issue); check the level plans first |
| Solved choice (seed count) | rule trace | none for the rule; it may still be right for World 2, where the budget's job is only to bound chains |
| Capped ladder (no-stop line) | calculation | the cap may be intended to keep "Plan, then move" from turning into pure speed; ask the team |

## 4–5. Extensions, smallest first

| Extension | Diagnosis | New rules | Reused knowledge | Pillar | Risks | Cheapest test |
|---|---|---|---|---|---|---|
| A. Throw range 6 → 8 m | capped ladder | none (retune) | throw, delay, lifetime | Plan, then move: planning the throw earlier | opens the no-stop line only on gaps up to just under 7 m (a 6 m gap needs a 7.05 m throw, a 7 m gap 8.05 m, an 8 m gap 9.05 m), so it is a narrow expert rung, not a general one; outside the atomizer's 4–6 m estimate; longer throws may reach moss meant for another route (`level-metrics-sheet` reach check); decoy bands in the difficulty matrix need re-reading | toy with range at 6, 7 and 8 m on three gap rooms; do practised testers find and use early throws, and do any route skips appear in existing greyboxes? |
| B. Two-route rooms | single valid option | none (layout) | moss, leaf, chain | Plan, then move | content cost per room; one route may dominate (compare routes' risk and time); a hidden second route adds nothing | greybox three rooms, each with a near patch under a hazard and a far patch that is safe but a longer throw; record which route testers take and whether they can say why |
| C. Leaves stop falling sap | solved seed count; isolated mechanic | one: a leaf blocks drips from above | leaf, lifetime, two-seed budget | Plan, then move; Growth is temporary (the shield wilts too) | cue for "solid from above" (`feedback-and-readability`); interaction with standing on a leaf under a drip (`systems-interaction-map`); re-teaching a known object (`mechanic-introduction-plan`) | greybox one room offering three seed uses (two possible leaves, one shield) with two seeds |
| D. Golden seed whose leaf never wilts | — | one | throw | **rejected**: contradicts "Growth is temporary" | — | — |

**Counting check for C.** Three possible uses and two seeds give 3 combinations of two uses. If exactly one combination reaches the exit, the room is a puzzle with one answer (`puzzle-design`); if two or more do, the player has a real budget choice. Decide which the room is meant to be, and verify the count in the greybox rather than in the sketch.

## 6. Recommendation

Prototype **A** first: it changes one number, leaves the novice path as it is, and opens an expert rung on narrow gaps that the calculation shows is currently impossible. If the team wants the rung on wider gaps too, the range would have to pass about 9 m, which raises the route-skip risk; decide that after reading A. Prototype **B** in parallel, since it needs no rule change. Hold **C** until A and B are read; it adds a rule and a teaching beat.

What would show failure: for A, practised testers never throw early or the range opens route skips the level team cannot close; for B, more than about four in five crossings take one route in every room (the threshold is a placeholder for the team to set), or testers cannot say why they chose. Either result is a prompt to look again, not a verdict, given small samples (see [playtest-plan-and-report](../playtest-plan-and-report/SKILL.md)).
