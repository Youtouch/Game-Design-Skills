# Games with one difficulty

How to design a hard game that ships one difficulty, as many action games in the style of *Dark Souls* do: what the challenge is for, which levers inside the game let players who struggle get through (other routes, help, builds, stealth, items), how long each hard gate takes per attempt, how risk and reward and relief are paced, how to test with less skilled players, and when to add difficulty options after all. The demand matrix is in [the difficulty matrix](SKILL.md); retries and checkpoints are in [failure cost](failure-cost.md); difficulty that changes per player is in [adaptation](adaptation.md); summoning other players is in [asynchronous play](../social-play-design/asynchronous.md); boss fights are in [bosses](../enemy-design/bosses.md); access needs are in `accessibility-review`.

## What the sources support

All are journalists' reports of developer interviews or statements. None publishes test data.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Walker 2021 (Kotaku; read) | Hidetaka Miyazaki, director of *Elden Ring*, to Famitsu, via a translation | no difficulty options; a less linear world so a player stuck on a boss can go elsewhere, with some bosses not needed to finish; stealth and summoned allies making fights less overwhelming; overall difficulty put near *Dark Souls III* | the effect of these levers |
| Wood 2021 (GamesRadar+; read) | the same Famitsu interview | instead of lowering difficulty, more ways to overcome it: about 100 weapon skills freed from specific weapons, stealth, summoned allies, easier co-operative play | that any build is intended as an easy mode (that is the journalist's remark) |
| Peel 2022 (GamesRadar+; read) | Miyazaki to the New Yorker | hardship central to the studio's games, with meaning found in overcoming it; a line drawn at challenges that feel impossible; the open world easing difficulty because players can flee and try other routes | any change for players who give up |
| Chalk 2024 (PC Gamer; read) | Miyazaki to the Guardian | an easier game could reach more players but would change its identity and remove the sense of achievement | that options harm other games |
| Berich 2023 (Press Start; read) | Choi Ji-Won, director of *Lies of P*, at launch | one difficulty chosen because level design and balance were thought too important to split; items and features added to welcome newcomers; demo players who replayed thought the game had been made easier, though it had not been changed: they had improved | numbers |
| Williams 2025 (TechRadar; read) | Choi, in a video letter after the *Overture* expansion | some areas did not turn out as intended; changes focused on combat, with players reporting near one-hit deaths and groups of enemies; combat changes need careful testing | what was changed |
| Serin 2026 (GamesRadar+; read) | Lee Jeonghyeon, combat director on *Lies of P* | in internal sessions where staff played the game on its fixed difficulty, skilled players finished easily while less skilled ones mostly ran out of time before halfway; two easier settings were added years after launch, with *Overture*; feedback after that was much more positive | what the settings change or any numbers |
| McCrae 2025 (GamesRadar+; read) | Junho Lee, creative director of *The First Berserker: Khazan* | difficulty feels unfair when risk outweighs reward; stress needs relief or players quit; an easy mode first unlocked only after the first boss was to be offered earlier to players who die repeatedly before it, after demo feedback and data | the outcome |

The sources disagree on options. Miyazaki holds that lowering difficulty would change the game; the *Lies of P* team began with one difficulty for similar reasons and later added easier settings after internal tests. Treat the choice as a design decision with evidence to gather, not a settled rule.

## Procedure

1. **Say what the single difficulty is for and who must finish.** Write the experience the challenge serves (Miyazaki's sense of achievement from overcoming it) and which players should be able to reach the end, and roughly in what time. If the answer is "most players who buy it", the levers below have to carry that.
2. **List the levers inside the game.** For each: other routes, help from computer allies or other players, builds and weapon skills, stealth, consumable items, levelling. Write when each becomes available, what it costs, and whether a struggling player will find it without being told.
3. **Map each required gate.** For every boss or area the player must clear, list what else is open while they are stuck there, and which gates can be skipped. A linear stretch with nothing else open is where players stop.
4. **Price each gate in attempts and time.** Estimate the chance of winning one attempt for a less skilled player, expected attempts (1 ÷ chance), the chance of still being stuck after k attempts ((1 − chance)^k), and minutes per attempt including the walk back ([failure cost](failure-cost.md)). Recompute with each lever in step 2. Mark the chances as estimates until tested.
5. **Pace risk, reward and relief.** Check each hard gate pays enough for what it asks, and that runs of hard gates have a rest between them; Lee calls unrelieved stress a reason players quit.
6. **Test with less skilled players against a time budget.** The *Lies of P* team found skilled staff finished easily while others ran out of time before halfway. Record how far each tester gets, which levers they found, and where they stopped. Compare first attempts, not repeat runs: *Lies of P* demo players who replayed believed the game had been made easier when they had improved.
7. **After launch, fix places, not the whole game.** Read feedback for named areas and causes (near one-hit deaths, groups of enemies in *Overture*) and change those, testing combat changes carefully.
8. **Decide on options with evidence.** If testers who should finish do not, even with the levers found, weigh adding settings and where they appear: *Lies of P* added two easier settings years later; *Khazan* moved its easy mode earlier for players who die repeatedly. Record what the single difficulty would lose, in Miyazaki's terms, and see [failure cost](failure-cost.md) step 6 and [adaptation](adaptation.md).

## Worked example: *Gravemoss Keep*

Synthetic. A hard action game with one difficulty and six required bosses in a row. Attempts take about 4 minutes (2 minutes walking back, 2 fighting). The chances below are a less skilled tester's estimated wins per attempt; none were measured.

| Boss | Win chance per attempt | Expected attempts |
|---|---|---|
| 1 | 0.40 | 2.5 |
| 2 | 0.30 | 3.3 |
| 3 | 0.08 | 12.5 |
| 4 | 0.20 | 5.0 |
| 5 | 0.15 | 6.7 |
| 6 | 0.10 | 10.0 |

**Finding 1 (calculation).** Expected attempts total 40, about 160 minutes of boss attempts. Boss 3 alone takes 12.5 attempts, about 50 minutes, and a player has 0.92¹⁰ ≈ 43% chance of still being stuck after 10 attempts.

**Finding 2 (judgement).** Before boss 3 the world is linear: nothing else is open, and the summonable ally is in an area that opens only after it. A stuck player has no route and no help.

**Finding 3 (calculation, then judgement).** Revision: open two side areas before boss 3, one holding the ally. If the ally lifts the win chance to an estimated 0.25, boss 3 takes 4 attempts, about 16 minutes, and the six bosses 31.5 attempts, about 126 minutes. Test that estimate; it is the weakest number here.

**Finding 4 (judgement).** Boss 3 pays only the key to the next area, and bosses 4 to 6 follow with no rest between them. Add a reward a player can use at once and a safe area after boss 4.

**Finding 5 (judgement).** In testing, players who replayed the demo said boss 1 got easier. Nothing changed; compare first-attempt results only when judging the tuning.

**Finding 6 (judgement).** Run a session in which ten less skilled testers play for a set budget and record how far each gets and which levers they found. If most still stop before the halfway point, raise the option of easier settings with the team, and say what the single difficulty would lose.

## Sources (paraphrased, not quoted)

- Ian Walker, "Elden Ring Will Be Easier, Dev Says, But No Difficulty Options", Kotaku, June 17, 2021 ([article](https://kotaku.com/elden-ring-will-be-easier-dev-says-but-no-difficulty-1847123843)). Read; reports a translated Famitsu interview.
- Austin Wood, "Elden Ring is 'very difficult, but it can be handled' thanks to all the new character build options", GamesRadar+, June 17, 2021 ([article](https://gamesradar.com/elden-ring-is-very-difficult-but-it-can-be-handled-thanks-to-all-the-new-character-build-options)). Read; the same interview.
- Jeremy Peel, "Elden Ring creator Miyazaki 'feels apologetic' towards players defeated by his games", GamesRadar+, February 28, 2022 ([article](https://gamesradar.com/elden-ring-creator-miyazaki-feels-apologetic-towards-players-defeated-by-his-games)). Read; reports a New Yorker interview.
- Andy Chalk, "Lowering Elden Ring's difficulty would attract more players but would also 'break the game itself,' says director Hidetaka Miyazaki", PC Gamer, June 21, 2024 ([article](https://www.pcgamer.com/games/action/lowering-elden-rings-difficulty-would-attract-more-players-but-would-also-break-the-game-itself-says-director-hidetaka-miyazaki)). Read; reports a Guardian interview.
- James Berich, "Lies Of P Interview – Balancing Difficulty, Bloodborne And The Importance Of Game Pass", Press Start, September 19, 2023 ([article](https://press-start.com.au/features/2023/09/19/lies-of-p-interview-balancing-difficulty-bloodborne-and-the-importance-of-game-pass/)). Read.
- Demi Williams, "Lies of P director confirms new Overture DLC's difficulty will be nerfed based on player feedback", TechRadar, June 10, 2025 ([article](https://www.techradar.com/gaming/lies-of-p-director-confirms-new-overture-dlcs-difficulty-will-be-nerfed-based-on-player-feedback-we-identified-areas-that-did-not-turn-out-quite-as-we-intended)). Read.
- Kaan Serin, "Soulslike prince Lies of P added difficulty settings after its own developers struggled to beat it", GamesRadar+, August 8, 2026 ([article](https://www.gamesradar.com/games/rpg/soulslike-prince-lies-of-p-added-difficulty-settings-after-its-own-developers-struggled-to-beat-it-most-couldnt-even-make-it-halfway/)). Read.
- Scott McCrae, "'Games are meant to be engaging, not exhausting': Lead dev on promising Soulslike RPG pushes balanced difficulty", GamesRadar+, March 16, 2025 ([article](https://www.gamesradar.com/games/action-rpg/games-are-meant-to-be-engaging-not-exhausting-lead-dev-on-promising-soulslike-rpg-pushes-balanced-difficulty-because-if-stress-keeps-piling-up-without-relief-players-will-eventually-want-to-quit)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
