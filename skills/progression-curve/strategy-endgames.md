# Strategy game endgames

How to check the late game of a long strategy game, such as a 4X or grand strategy game played against AI: when the outcome is decided, how long play goes on after that, what the victory conditions push players to do, and what the game throws at a runaway leader. How a lead grows or shrinks, and the general levers for catch-up, are in [leads and comebacks](../social-play-design/leads-and-comebacks.md); this file adds what long games with growing empires add to it.

## What the sources support

One is a designer's own post and one a feature quoting developers. Neither reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Johnson 2021 (Designer Notes; read) | the designer of *Old World* on how its games end | Johnson argues no 4X reliably delivers a climactic ending, because after a few hundred turns the state is too unpredictable to know where the finish line belongs; victory conditions are needed or the game becomes an open simulation; separate victory types (culture, religion, diplomacy) push players to commit to one path from the start; *Old World*'s main victory is ten completed ambitions drawn three at a time, with harder ones entering only after earlier ones are done; a run of ten rulers could last 50 turns or 500 in playtests, so it was dropped as the length; the player also wins on reaching double the score of the nearest AI, to cut the long stretch of ending turns after the result is certain; in multiplayer, players learned to attack a new ruler, so the penalty for losses landed on a ruler with nothing to offset it; the AI cannot win by ambitions and wins only by dominating | turn times, or a measured effect of any rule |
| PCGamesN feature on strategy endgames (read; headline, author and date not shown on the page read) | interviews with Ed Beach (*Civilization VI*), William Dyce (*Humankind*), Stephen Muray and Daniel Moregard (*Stellaris*), Alexander Oltner (*Crusader Kings III*) and Jack Lusted (*Three Kingdoms*) | strong players outgrow the AI (Muray); the longer a session runs without a major intervention, the more the endgame becomes a countdown; responses tried: all factions turning on the leader (*Shogun 2*'s Realm Divide), factions splitting when someone claims to be Emperor (*Three Kingdoms*, which Lusted says moved the endgame from the threat of rival size to time pressure), late invasions or crises, a shared score instead of tied victory types (*Humankind*), better AI that gangs up on a runaway empire (Dyce); players still sometimes steamroll the late scenarios; Moregard says strategy games have not taught players that losing can be fun | how well any response worked |

## Procedure

1. **Mark when the outcome is decided.** From playtests or a model, find the turn at which the leader's position can no longer realistically be lost, for typical and strong players. Leads and comebacks step 7 gives a way to measure it.
2. **Measure the tail**: turns and real time from that point to the end screen, using turn time as the empire grows (units, cities, choices per turn). A tail that grows with empire size costs the most exactly when the result is least in doubt.
3. **Read the victory conditions** for what they make players do from the start: one dedicated path, a mix, or whatever is cheapest from each. Check whether a condition can arrive soon after the result is decided (a score ratio, a concession, an offer to finish).
4. **Pick a late-game pressure, if any**: rivals uniting against the leader, a crisis, a split, a timer. Write who it hits (the leader, everyone), when it starts, and whether a strong player can simply absorb it.
5. **Decide the AI's role**: does it chase the same victories as the player, or act as an obstacle with its own ways to win? Write what the AI gets at each difficulty (more start, more per turn, smarter play).
6. **Decide how losing ends**: whether the player can lose before the end, how they find out, and whether a lost game can still be finished as a story. Johnson and Moregard both treat endings and losing as unsolved; record what you are trying.
7. **Measure in play** (`telemetry-plan`): turn of the decided point, tail length in turns and minutes, turn time by empire size, which victory each win used, and where players quit.

## Worked example: *Ashen Crowns*

Synthetic. *Ashen Crowns* is a single-player 4X. From turn 50 the player's score grows about 4% a turn and the strongest AI's about 2.5%, starting level. The only victory is conquest: take all 12 rival capitals, which a strong army manages at most once every 8 turns. A turn takes about 20 seconds plus 6 seconds per city the player owns; the player has 4 cities at turn 50 and gains one every 5 turns.

**Finding 1 (calculation).** The score ratio grows by 1.04 / 1.025 a turn, so the player is at double the AI's score after ln 2 / ln(1.04 / 1.025) ≈ 48 turns, around turn 98.

**Finding 2 (calculation).** Conquest needs at least 12 × 8 = 96 more turns, to turn 194. Turns 50 to 98 take about 58 minutes; turns 98 to 194, with the empire growing from about 14 to 33 cities, take about 4.2 hours. More than four fifths of the play after turn 50 comes after the double-score point.

**Finding 3 (judgement).** Whether double the score means the result is decided depends on the game; the double-score rule in *Old World* is Johnson's choice, not a measured threshold. Test it: log when the leader at double the score goes on to win. If it is almost always, options are a score-ratio victory, an offer to finish the game, or a late pressure that the leader cannot simply absorb.

**Finding 4 (judgement).** A conquest-only victory makes every game a war; adding separate victory types risks the commit-from-turn-one problem Johnson describes. A shared condition that several activities feed, like *Old World*'s ambitions or *Humankind*'s score, is one alternative to try.

## Sources (paraphrased, not quoted)

- Soren Johnson, "Old World Designer Notes #11: The End", Designer Notes, October 14, 2021 ([post](https://www.designer-notes.com/?p=1748)). Read.
- PCGamesN feature on strategy game endgame design ([article](https://pcgamesn.com/civilization-vi/strategy-game-endgame-design)). Read; headline, author and date not shown on the page read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
