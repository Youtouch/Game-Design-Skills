# Match-3 and tile puzzle levels

How to brief, tune and order levels in match-3 and similar tile puzzle games, where a random board, a move limit and a goal make each level a run of attempts: what each level is for, how many elements it uses, difficulty as attempts per win, how hard levels are spaced, how new blockers arrive, how levels are tested, and how live data and revenue bear on changes. Puzzles with one designed solution are in [puzzle design](../puzzle-design/SKILL.md); paid boosters and extra moves are in [monetization review](../monetization-review/SKILL.md); what to log is in [telemetry-plan](../telemetry-plan/SKILL.md); the parent brief is [level-brief](SKILL.md).

## What the sources support

Developer talks and interviews reported by trade press, plus two practitioner blog posts. None publishes pass-rate data for named levels except the Playrix dropout figures.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Astle 2026 (PocketGamer.biz; read) | John Davies, senior product manager at King, on *Candy Crush Saga* | each level's objective, rough difficulty and target experience set before design; blockers on a staircase, simple early and more complex later; newer blockers built to create choices rather than only absorb moves; each new blocker must behave differently, not vary an old one; a blocker's look should say how it works; levels mix recent and established blockers; difficulty varied rather than steadily raised, with a hard level often followed by an easier one; hard levels favour choosing what to clear first over grinding through layers; bots simulate many plays to predict pass rates and find outliers but do not show how a level feels | pass-rate figures |
| Long 2024 (Mobilegamer.biz; read) | Jan Wedekind and Xavier Guardiola of King at GDC 2024 | level 65, once the last level, was too hard: it earned the most and lost the most players, and an early test found an easier version kept players longer; churn alone does not show a level is bad, since difficulty drives churn; time to abandon and time to pass used to score fun separately from difficulty; longer levels less likely to be fun, and harder levels should be shorter; player skill profiled from wins, losses and attempts; fixing the 100 least fun levels raised engagement; very hard levels rarely pay off over time and designing for the average player works poorly | the scoring formula or thresholds |
| Chapple 2016 (PocketGamer.biz; read) | Jeremy Kang, principal game designer at King, at GDC Europe 2016 | levels move from concept to layout, balancing and testing, and balancing never ends in a live game; four aims: difficulty, rhythm, flow and a distinct hook per level; designers' sense of fun is often wrong, so tester and player data are needed | numbers |
| Nesterenko 2019 (Game World Observer; read) | Aleksandr Shilyaev, lead game designer at Playrix, on *Gardenscapes* | 16 mechanics over 300 levels at soft launch, 29 over 1,300 about six months later; new elements arrive quickly early and less often later; a master document holding each level's position, difficulty, goals and element count; rules: three or four elements per level, known compatible combinations, one distinct idea per level, every level beatable without boosters; difficulty as losses ÷ attempts, tuned with move counts and similar settings toward a target; runs of consecutive levels at 92 to 95% difficulty watched as discouraging; tests of the current level against an easier and a new version, where at two early levels the versions that cut dropout were kept despite a small loss in spending | targets other than the 92 to 95% warning |
| Emelyantseva 2019 (Game Developer blog; read) | Darina Emelyantseva, lead level designer at Room 8 Studio | levels reordered or tuned after soft-launch data; pass rate is a weaker measure than it was, and mean and median attempts per level are better, especially with difficulty that adjusts; generated levels were often impossible, too easy or dull, so levels are still made by hand | that these claims were measured |
| Kladova 2020 (Game Developer blog; read) | Anastasiia Kladova, practitioner blog | targets as wins per attempt: about one win in two for easy levels and one in 8 to 10 for the hardest; three testers of different skill replay a level until the target attempt count; bots a weak substitute because they do not make human mistakes; live data takes one to three months; a decision table that keeps a hard level with high churn if it earns well | that these targets suit other games |

The sources disagree on two points. Davies uses bots to predict pass rates and Kladova calls them a weak substitute; both say human testing stays. Kladova would keep a hard, high-churn level that earns well, while Wedekind says very hard levels rarely pay off over time and Playrix kept versions that cut dropout at a small cost in spending.

## Procedure

1. **Write each level's job first.** Its position, objective, target difficulty, target experience and the one idea that makes it different, in one row of a master table (Playrix, King). A level with no distinct idea is a candidate to cut.
2. **Limit what is on the board.** Count elements per level, including blockers, special pieces and goal items; Playrix keeps three or four and tracks which combinations work together. Check the level can be beaten without boosters.
3. **State difficulty as attempts.** Difficulty d = losses ÷ attempts, so the chance of winning one attempt is p = 1 − d, expected attempts per win are 1 ÷ p, and the chance a player is still stuck after k attempts is (1 − p)^k. Set a provisional target per level type; Kladova's are one win in two for easy levels and one in 8 to 10 for the hardest. Track mean and median attempts as well as pass rate (Emelyantseva).
4. **Shape the sequence.** Vary difficulty rather than ramping it: follow a hard level with an easier one, and look for runs of very hard levels in a row, which Playrix watched at 92 to 95% difficulty. Sum expected attempts and time over each run.
5. **Keep hard levels short and separate fun from difficulty.** Harder levels should take fewer moves and less time per attempt (King). Make hard levels hard through choices about what to clear first, not more layers to grind. Measure fun apart from difficulty, for example how long players keep trying before abandoning against how long they take to pass.
6. **Bring in blockers on a staircase.** Each new blocker needs its own behaviour and a look that says how it is cleared. Introduce new elements quickly early and less often later, mix them with established ones, and add one only when the existing set cannot make the levels you want (King, Playrix).
7. **Test in layers.** The designer plays first; testers of different skill replay to the target attempt count; bots, if used, play many times to find outliers and predict pass rates, and are calibrated against human play since they miss how a level feels. Compare predicted and live difficulty a few weeks after launch.
8. **Tune live levels with retention in view.** Test an easier and a new version against the current one and watch dropout, attempts and spending together. Find the least fun levels by your fun measure and fix them. Decide in advance how you weigh a level that loses players but earns well; King's level 65 earned the most and lost the most, and an easier version kept players longer. Review paid extra moves and boosters with [monetization review](../monetization-review/SKILL.md).

## Worked example: *Honeycomb Harbor*

Synthetic. A match-3 game; levels 41 to 48 are about to ship, each attempt takes about 3 minutes, and difficulty comes from bot runs. No numbers here were measured.

| Level | Difficulty (bots) | Expected attempts per win | Elements |
|---|---|---|---|
| 41 | 0.55 | 2.2 | 3 |
| 42 | 0.70 | 3.3 | 3 |
| 43 | 0.93 | 14.3 | 4 |
| 44 | 0.94 | 16.7 | 6 |
| 45 | 0.92 | 12.5 | 4 |
| 46 | 0.60 | 2.5 | 3 |
| 47 | 0.75 | 4.0 | 4 |
| 48 | 0.80 | 5.0 | 4 |

**Finding 1 (calculation).** Levels 43 to 45 are three in a row at 92 to 94%, the range Playrix watched. Together they take about 43.5 expected attempts, roughly 130 minutes of play, and on level 43 alone a player has 0.93¹⁰ ≈ 48% chance of still being stuck after 10 attempts.

**Finding 2 (calculation, then judgement).** Revision: move level 46 to follow 43, and ease 44 to 0.80 by removing two of its six elements, which also brings it within Playrix's three or four. Levels 43 to 46 then take 14.3 + 2.5 + 5.0 + 12.5 ≈ 34.3 attempts against 46.0 before, about 103 minutes against 138. Two hard levels remain, now apart.

**Finding 3 (calculation).** Playtesters found level 42 harder than the bots: about 85% difficulty against 70%, or 6.7 attempts per win against 3.3. Recheck the other bot figures against human play before trusting the table; the gap may come from players missing moves the bots see.

**Finding 4 (judgement).** Level 43 runs 35 moves. As a hard level it should be short; cut the goal and the moves together so the target difficulty holds, and test again.

**Finding 5 (judgement).** Level 44 introduces a new blocker, a jar cleared by two matches beside it, with the same art as the jar on level 30, which needs a special piece. Give the new blocker its own look, introduce it on an easier level, and mix it with two established blockers.

**Finding 6 (judgement).** After launch, test level 43's current version against an easier one and watch seven-day dropout and spending together. Agree before the test which result would make you keep the hard version.

## Sources (paraphrased, not quoted)

- Aaron Astle, "Crafting Candy Crush's difficulty: Blockers, level design, AI and the 'complexity staircase'", PocketGamer.biz, January 16, 2026 ([article](https://www.pocketgamer.biz/crafting-candy-crushs-difficulty-blockers-level-design-ai-and-the-complexity-staircase)). Read.
- Neil Long, "How King defines a 'good' Candy Crush Saga level – and constantly prunes the bad ones", Mobilegamer.biz, March 27, 2024 ([article](https://mobilegamer.biz/how-king-defines-a-good-candy-crush-saga-level-and-why-it-constantly-prunes-the-bad-ones/)). Read.
- Craig Chapple, "How King uses magic and data to find the fun in Candy Crush", PocketGamer.biz, August 15, 2016 ([article](https://www.pocketgamer.biz/king-on-finding-the-fun-in-candy-crush)). Read.
- Oleg Nesterenko, "Playrix: Creating levels and elements for match-3 games", Game World Observer, September 27, 2019 ([article](https://gameworldobserver.com/2019/09/27/playrix-levels-elements-match-3)). Read.
- Darina Emelyantseva, "Smart & Casual: The State of Tile Puzzle Games Level Design. Part 1", Game Developer, July 24, 2019 ([post](https://gamedeveloper.com/design/smart-casual-the-state-of-tile-puzzle-games-level-design-part-1)). Read; a blog post.
- Anastasiia Kladova, "Tile Games Level Design: Best Practices for Testing Like a Pro", Game Developer, October 1, 2020 ([post](https://gamedeveloper.com/design/tile-games-level-design-best-practices-for-testing-like-a-pro)). Read; a blog post.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
