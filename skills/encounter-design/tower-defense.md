# Tower defense

How to check a tower defense level: how long enemies spend under fire, whether the towers a player can afford deal the damage a wave brings, what the economy lets them build by each wave, and which design choices keep the game about planning. The encounter question, roles and readability in the [skill](SKILL.md) still apply; this file adds the arithmetic and the choices particular to towers along a path.

## What the sources support

Three are developer accounts; one is a blogger's balance notes on a released mobile game. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Sidorina 2013 (Game Developer blog; read) | balance notes worked through on *Goal Defense*, a mobile game released in 2012 | balancing from tower damage per second, enemy health and speed, and how many tiles of path each tower covers; a wave's length on the path from its count, spawn gap and speed (the post uses a 0.5 s minimum gap); sizing the first wave for the towers a player can afford at the start; income per kill set so a player can buy a tower or upgrade after the first wave and needs new towers every one or two waves; aiming for the field to be about 60–70% full at the end; no level should be winnable with only one or two of the ten towers | the post's later numbers for a 40-tile route, which are inconsistent on the page; any figure as a general standard |
| Doucet 2014 (Game Developer, from the author's blog; read) | the developer of *Defender's Quest* on its design | the whole map on one screen; full stats for any unit, percentages turned into concrete numbers, a preview of the next wave; pause with commands and speeds from 1/4× to 4×; range is the strongest stat, so melee towers need much more damage or something unique (rangers were weakened three times before release); no enemy that only one tower can answer (armored enemies had at least nine answers) and no flyers that ignore the path; few towers, each with a clear niche; fixed paths rather than mazes, to keep each placement one decision | that these choices suit every tower defense game; measured results |
| Azofra 2013 (Kodeco interview; read) | a co-founder of Ironhide Game Studio on *Kingdom Rush* | the team wanted players to feel involved and busy during a battle rather than set a strategy and watch | any numbers (none given) |
| Watson 2018 (PC Gamer; read) | an interview with Michael Austin, creative director at Hidden Path, on *Defense Grid* | enemies carry the cores they reach back along the path, giving a second chance to stop them; losing a core is not losing the level, so experts aim to keep all and beginners can win with one; Austin describes this as letting everyone finish while keeping depth, without a difficulty setting | measured results |

## Procedure

1. **Write the numbers**: path length in tiles or metres, enemy speed and health, tower damage per second, how much path each tower's range covers, tower and upgrade costs, starting money, and income per kill and per wave.
2. **Compute time under fire.** One tower sees a wave for `covered path / speed + (count − 1) × spawn gap` seconds. Its damage on that wave is at most its damage per second times that window. This is an upper bound: overkill, targeting, splash and slows change it.
3. **Compare damage with health wave by wave**: the total health of each wave against the summed upper bounds of the towers a player can own by then. Where the bound falls short, enemies get through whatever the player does; where it is far above, the wave tests nothing.
4. **Walk the economy**: money at each wave start from starting money and income, and the towers it buys. Check that a new purchase or upgrade comes every wave or two, and that the field fills by the end as intended.
5. **List what answers each enemy.** For each enemy type, the towers and abilities that deal with it. An enemy with one answer, or one that ignores the path, turns the level into a test of whether the player built that answer.
6. **Check what each tower is for**: range, damage, area, effects and cost against the others. A tower beaten on every number by another at the same cost will not be built.
7. **Decide what failure costs**: a lost life per leak, a lost level, or a sliding scale such as carried cores. Write how a beginner and an expert each finish the level.
8. **Decide time and information**: pause, speed controls, wave previews, whether the map fits one screen, and how much the player has to do during a wave as well as before it.
9. **Measure in play** (`telemetry-plan`): leaks by wave, towers built by type, money left unspent at each wave, and time at each game speed.

## Worked example: *Bramble Gate*

Synthetic. *Bramble Gate* is a fixed-path tower defense game. The path is 30 tiles long. Grunts move 1 tile a second; wave 1 is 10 grunts of 60 health and wave 2 is 12 grunts of 70 health, both spawning 0.5 seconds apart. The Archer tower costs 50, deals 20 damage a second and covers 4 tiles of path. Players start with 150 and earn 5 per kill. Wave 3 adds Wisps, which fly straight to the gate, ignore the path, and can only be hit by the Mage tower.

**Finding 1 (calculation).** One Archer sees wave 1 for 4 / 1 + 9 × 0.5 = 8.5 seconds: at most 170 damage. The wave has 600 health, so it needs at least 600 / 170 = 3.5, that is 4 Archers. The starting money buys 3, which deal at most 510: enough to kill at most 8 grunts of 60 health. At least 2 get through wave 1 however the towers are placed.

**Finding 2 (calculation).** With at most 8 kills, wave 1 pays at most 40, short of a fourth Archer. Wave 2's window is 4 + 11 × 0.5 = 9.5 seconds, 190 damage per Archer: 570 for the 3 the player has, against 840 health. Even a fourth Archer would give only 760. Either start with 200 or lower the first two waves' health.

**Finding 3 (judgement).** Wisps have one answer, the Mage, and ignore the path. A player who has not built a Mage by wave 3 loses to them whatever else they did. Doucet argues against both choices; if Wisps stay, preview them a wave ahead and give a second answer.

**Finding 4 (judgement).** If a single leak ends the level, Findings 1 and 2 mean the level cannot be won. With lives or carried cores it can, at a cost; decide which failure you want before tuning the waves.

## Sources (paraphrased, not quoted)

- Alexandra Sidorina, "Balance in td-games", Game Developer blog, June 5, 2013 ([post](https://gamedeveloper.com/design/balance-in-td-games)). Read.
- Lars Doucet, "Optimizing Tower Defense for FOCUS and THINKING - Defender's Quest", Game Developer, September 23, 2014 ([article](https://gamedeveloper.com/design/optimizing-tower-defense-for-focus-and-thinking---defender-s-quest)), from the Fortress of Doors blog. Read.
- "Making a Hit Tower Defense Game: A Top App Dev Interview", Kodeco, February 22, 2013 ([interview](https://www.kodeco.com/30636/top-developer-interviews-ironhide-game-studio)), with Alvaro Azofra of Ironhide Game Studio; interviewer not named on the page. Read.
- Eric Watson, "Defense Grid, the 'beer game' that changed a genre", PC Gamer, April 24, 2018 ([article](https://www.pcgamer.com/defense-grid-the-beer-game-that-changed-a-genre)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
