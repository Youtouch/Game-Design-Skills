# Run-based games and meta-progression

For games played in runs that end and restart (roguelikes, roguelites, run-based deck builders and shooters): what resets, what carries over, and how carried-over power changes the time to a first win for different players. The level and power curves in [progression-curve](SKILL.md) still apply inside a run and to the permanent layer.

## What the sources support

All four are developer accounts. None reports a controlled comparison.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Lee, *Rogue Legacy* design notes (Cellar Door Games; read) | the designer's notes from development | one currency (gold) carries over and buys permanent upgrades; experience points were cut so gold was the only upgrade path; unspent gold is lost on re-entering, so death still costs something; the aim was skill far above grinding, with grinding still a route for less skilled players; stats meant to matter little in the short term and a lot in the long term | the size of any upgrade; how players actually split skill and grind |
| Kasavin on *Hades* God Mode (Inverse, 2021; read) | interview with the creative director | an optional mode that starts at 20% damage reduction and adds 2 points per death up to 80%; chosen over a plain easy mode so that dying and repeating stayed central, and so struggling players could survive longer and learn patterns | effects on completion or play time |
| Kasavin on *Hades* story (Game Developer, 2020, from a Rock Paper Shotgun interview; read) | interview | story scenes are triggered by what happens in a run, so failed runs also produce new content; the aim was that a death should not feel like wasted time | how often scenes trigger |
| Giovannetti and Yano on *Slay the Spire* data (Game Developer, 2018; read) | developer account of their metrics | logging every choice from the prototype on; pick rate and appearance in winning decks as the two key numbers; a card almost never picked is effectively not in the game; changes judged by the team rather than by formula, with player feedback alongside | thresholds for acting on a number |

## Procedure

1. **List what resets and what carries over**, by kind: power (stats, upgrades), options (new items, characters, routes added to the pool), knowledge, story, and assists. Options widen what a run can be; power lowers difficulty. Say which each unlock is.
2. **Decide how much of a win comes from skill and how much from carried power**, for a skilled and a struggling player, and write the intent in a sentence (*Rogue Legacy*'s was skill far ahead of grinding, with grinding still possible).
3. **Model runs to first win.** Give each player profile a starting win chance per run and the gain per run from carried power, with any cap. Compute expected runs to first win and the share who have won within a set number of runs. Multiply by run length for hours (`progression-curve` time-to-X).
4. **Decide what a failed run pays**: currency, unlocks, story, or nothing; and what a death takes (unspent currency, a streak). Check that a failed run gives the player something they asked for, without making losing a quicker way to progress than winning.
5. **Consider an assist that grows with failure** and that players switch on themselves, as with *Hades*'s God Mode. Decide whether it shows on scores or achievements (`difficulty-matrix` [adaptation](../difficulty-matrix/adaptation.md)).
6. **Track build variety**: per option, how often it is picked when offered and how often it appears in winning runs (`telemetry-plan`, `balance-table-check`). An option almost never picked is absent from the game; one in almost every winning run narrows it.
7. **Check where runs end**: by stage, cause and run number. Early runs ending in the same place may point to a gate; late runs ending there may point to a missing answer in the build pool. Check by watching those runs.
8. **Re-check after each unlock wave**: new options dilute the pool, which changes how often each build comes together (`card-game-design` for draw and offer odds).

## Worked example: *Saltmarsh Descent* runs to first win

Synthetic. *Saltmarsh Descent* is a run-based action game; a run lasts about 30 minutes. Playtests suggest a skilled player wins 10% of runs with no upgrades and a struggling player 1%. Carried-over upgrades raise the chance by a fixed amount per run played, up to 25%.

| Carried power per run | Skilled: expected runs to first win | Skilled: won within 10 runs | Struggling: expected runs to first win | Struggling: won within 30 runs |
|---|---|---|---|---|
| none | 10 | 65% | 100 | 26% |
| +0.5 points | 7.8 | 73% | 16.5 | 93% |
| +1 point | 6.9 | 79% | 12.2 | 99% |

**Finding 1 (calculation).** Carried power barely changes the skilled player (10 runs to about 8) but changes the struggling player's first win from about 50 hours away to about 8 hours away at +0.5 points per run.

**Finding 2 (calculation).** The gap between the two players shrinks from tenfold to about twofold, so a first win says less about skill. If the team wants wins to show mastery, carry over options rather than power, or add an opt-in assist so the choice is the player's.

**Finding 3 (judgement, to test).** Whatever is chosen, log runs to first win by player and where runs end (step 7); the 1% and 10% starting chances are the weakest numbers here.

## Sources (paraphrased, not quoted)

- Teddy Lee, "*Rogue Legacy* Design Notes", Cellar Door Games, undated ([notes](https://cellardoorgames.com/rogue-legacy-design-notes)). Read.
- Tomas Franzese, interview with Greg Kasavin on *Hades*'s God Mode, *Inverse*, August 11, 2021 ([article](https://inverse.com/gaming/hades-god-mode-interview)). Read.
- Alissa McAloon, "How Supergiant weaves narrative rewards into *Hades*' cycle of perpetual death", Game Developer, February 13, 2020 ([article](https://gamedeveloper.com/design/how-supergiant-weaves-narrative-rewards-into-i-hades-i-cycle-of-perpetual-death)). Read; it reports a Rock Paper Shotgun interview.
- Game Developer staff, "How *Slay the Spire*'s devs use data to balance their roguelike deck-builder", February 27, 2018 ([article](https://gamedeveloper.com/design/how-i-slay-the-spire-i-s-devs-use-data-to-balance-their-roguelike-deck-builder)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
