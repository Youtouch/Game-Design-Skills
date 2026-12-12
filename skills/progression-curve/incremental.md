# Incremental and idle games

How to check the growth math of a game built on buying generators that produce currency: cost growth against production growth, where waits stretch into walls, and how a prestige reset pays the player back. The level-based curves in this [skill](SKILL.md) assume income set per level; here income is itself bought, so cost and production must be modelled together.

## What the sources support

All are practitioner write-ups. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Pecorella 2016, Part I (Game Developer, from Kongregate's developer blog; read) | Kongregate's director of virtual goods for browser games, modelling published idle games in spreadsheets | cost of the next generator = base × rate^owned (*AdVenture Capitalist*: rate 1.07); production = base × owned × multipliers, with milestone multipliers (×2 at 25 and 50 owned in that game); buying *n* when *k* are owned costs b·r^k(r^n − 1)/(r − 1), and the most affordable with *c* is floor(log_r(c(r − 1)/(b·r^k) + 1)), for simple exponential costs only; exponential costs eventually outrun any polynomial production, and balance decides when; on a log scale the newest generator usually dominates, so vary multipliers to shift priorities; a per-second income model over-favours slow, expensive generators | player behaviour beyond the model's buy-the-best-ratio rule |
| Pecorella 2016, Part II (read) | the same author | generators that produce generators act as derivatives: one of each of four tiers gives currency growing as x⁴/24, and more tiers approach exponential growth; keep costs exponential so they outpace production; *Derivative Clicker* ties boosts to purchased counts so lower tiers stay relevant | data |
| Pecorella 2017, Part III (read) | the same author on prestige resets | published formulas for prestige currency: square root of lifetime earnings (*AdVenture Capitalist*), cube root (*Cookie Clicker*), a triangular-number inversion of maximum earnings (*Realm Grinder*), and an exponent near 1/7 of the current run's earnings (*Egg, Inc.*); so doubling prestige needs about 4×, 8× or 128× the earlier earnings depending on the formula; lifetime and maximum formulas reward going further, run-based ones allow resetting at the same point; vary the reset rhythm; treat models as a rough feel, not a simulation of players | an optimal reset rule (none given) |
| Padinha 2020 (Game Developer blog; read) | a developer's account of balancing *Idle Idol* | exponential cost against linear reward, with a 1.1 growth factor at one stage, and a 0.01 change making a large difference by the twentieth upgrade; the team moved to a formula on the growth of the number's exponent to keep pacing steady; one spreadsheet driving 40+ upgrades; charts that balanced cooldowns felt bland, so some imbalance was kept; testers called progress too slow when the real cause was a hard-to-find screen for passive skills | numbers beyond those given |

## Procedure

1. **Write the cost and production formulas** for each generator and upgrade: base, growth rate, milestones, multipliers, and what feeds what (currency, other generators).
2. **Compute the wait to the next purchase** across owned counts: next cost divided by current income. Plot it on a log scale. Mark where milestones cut it and where it climbs into minutes or hours, and decide which waits are intended.
3. **Check generator relevance** on a log scale: income share of each generator over time. If the newest always dominates, vary multipliers or tie boosts to lower tiers.
4. **Choose the prestige formula** by what doubling costs: about 4× earlier earnings for a square root, 8× for a cube root, far more for small exponents. Write how much a prestige point multiplies production, and estimate how long each successive run must be to reach the next doubling. Vary the rhythm between short and long runs on purpose.
5. **Model in a spreadsheet, then simulate** buying behaviour (best ratio first, or bulk buying). Treat both as rough; real players buy in bulk and stop at different points.
6. **Test** (`playtest-plan-and-report`, `telemetry-plan`): time between purchases, time per run and reset points, and where players stop. Before changing numbers for "too slow", check whether a screen or upgrade is being missed, as *Idle Idol*'s team found.

## Worked example: *Kettle Hollow*

Synthetic. The first generator, the Kettle, costs 10 × 1.15^owned and makes 1 coin per second each, doubled at 25 owned and again at 50. Prestige points are planned as 10 × (lifetime coins / 10¹²)^(1/3), each adding 10% production.

| Kettles owned | Next costs | Income | Wait |
|---|---|---|---|
| 24 | 286 | 24 /s | 12 s |
| 25 | 329 | 50 /s | 7 s |
| 49 | 9,423 | 98 /s | 96 s |
| 50 | 10,837 | 200 /s | 54 s |
| 74 | 310,199 | 296 /s | 1,048 s (17 min) |

**Finding 1 (calculation).** Each milestone halves the wait once, but cost grows 15% per Kettle while income grows by one Kettle's output, so the wait climbs from under a minute at 50 to about 17 minutes at 74 with income from Kettles alone. Decide where in 50 to 74 the next generator or milestone should take over.

**Finding 2 (calculation, crude).** A first run that earns 10¹² gives 10 points. With the cube-root formula, 20 points need 8 × 10¹² lifetime, so the second run must earn 7 × 10¹² at double production; 40 points need 64 × 10¹², so the third must earn 56 × 10¹² at triple. Treating each run's income as constant at its multiplier, runs 2 and 3 take about 3.5 and 19 times as long as run 1. With a square root (10 × (lifetime / 10¹²)^(1/2)), the same targets need 4 × 10¹² and 16 × 10¹²: about 1.5 and 4 times run 1. Income grows within a run, so these overstate the times; what is exact is that the cube root asks for 7 against 3, then 56 against 12 (× 10¹²) in new earnings. Simulate before choosing.

**Finding 3 (judgement, to test).** If testers say progress is slow around 50 Kettles, first check whether they found the second generator and the milestone display, then change numbers.

## Sources (paraphrased, not quoted)

- Anthony Pecorella, "The Math of Idle Games, Part I", Game Developer, October 13, 2016 ([article](https://gamedeveloper.com/design/the-math-of-idle-games-part-i)); "Part II", December 14, 2016 ([article](https://www.gamedeveloper.com/game-platforms/the-math-of-idle-games-part-ii)); "Part III", February 1, 2017 ([article](https://gamedeveloper.com/design/the-math-of-idle-games-part-iii)). All read; first posted on Kongregate's developer blog. The spreadsheets they link were not opened.
- Gabriel Padinha, "Balancing Tips: How We Managed Math on Idle Idol", Game Developer blog, July 9, 2020 ([post](https://gamedeveloper.com/design/balancing-tips-how-we-managed-math-on-idle-idol)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
