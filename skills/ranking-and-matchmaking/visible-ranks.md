# Visible ranks, placements and seasons

For the rank players see: how it follows the hidden skill estimate, where new and returning players start, how points are won and lost, how demotion works, how ranks map to the player base, and what a season reset costs. This reference expands [ranking-and-matchmaking](SKILL.md) steps 1, 3 and 7; how skill is estimated (Elo, Glicko, TrueSkill) and how matches are made stay in the skill.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Walker & Fielding 2021 (Riot, *Valorant* site; read) | Jon Walker, competitive designer, and Ian Fielding, producer | hidden skill (MMR) makes matches and is never shown; the visible rank is kept a little apart so it does not swing or demote right after a promotion; new and reset players are placed at the low end of the estimate and climb; with rank below the estimate a player gains more per win than they lose per loss, at the estimate gains and losses are about even, above it losses outweigh wins; players at their estimate win about half their games; win streaks and demotion protection can leave a player a rank above the estimate | the exact formula or amounts |
| Robson 2022 (Dexerto; read) | Jonathan Walker, quoted as the designer in charge of *Valorant* ranked, on a new-episode reset | players usually drop one to four ranks, higher ranks more; reasons given: rank should show current skill, players who have stopped improving or lost sharpness, and boosted or botted accounts missed by detection; Walker denies the reset exists to drive play time | how fast players recover |
| Phroxzon 2024 (Riot, *League of Legends* site; read) | Riot Phroxzon, ranked update | in 2023 about half of Emerald-to-Master players and 80% of Master+ players gained less per win than they lost per loss; after changes the post reports the share at about 3%; demotion now carries points over, and tier demotions land at 25, 50 or 75 points depending on the gap to the estimate; new players are seeded from other modes around Silver IV and no longer into Platinum; the placement cap was raised so that playing normally on a main account is faster than starting a new one; with three splits a year, top-tier players tired of re-climbing to their old rank | effects beyond the numbers given |
| Phroxzon 2026 (Riot, *League of Legends* site; read) | Riot Phroxzon, ranked update | the aim is a similar spread of skill within each rank; about 14% of players were in the lowest tier, many experienced, so the mapping moved them up and kept that tier for learners; Diamond IV to Diamond I spanned as much skill as Bronze IV to high Silver, so its top moved into Master | targets for other games |
| Colp 2025 (PC Gamer; read) | report of a video by Zhiyong, lead combat designer of *Marvel Rivals* | points depend on performance compared with players of the same hero at the same rank, and on the teams' average skill; a player who does far better than the team but loses loses less, with personal performance counting less at higher ranks; the studio says it does not tune matches for engagement; the explanation did not satisfy players who dislike losing | that performance-based points are accurate |

## Procedure

1. **Write the convergence rule.** How points per win and per loss change with the gap between rank and estimate (larger gains below, larger losses above), and how far rank may sit from the estimate. Work out the win rate needed to hold a rank above the estimate, and how many games a player at 50% takes to drift back (Walker & Fielding).
2. **Choose where new and returning players start.** Low and climbing, or at the estimate with a cap while it is uncertain; seed from other modes where you have data (League seeds around Silver IV). Check that a skilled newcomer climbs faster on their own account than by making a new one, or smurfing will pay.
3. **Watch for points that only fall.** Count, per tier, the share of players who lose more per loss than they gain per win; League found half to most of its upper tiers in that state and cut it to about 3%. A rank that drifts down at 50% feels rigged even when matches are fair.
4. **Write the demotion rules**: protection after a promotion, points carried over on demotion, and where a demotion lands. Protection and streaks can hold players above their estimate (Walker & Fielding); decide whether that is acceptable.
5. **Map the estimate to tiers on purpose.** Look at how much skill each tier spans and what share of players sits in each. A bottom tier full of experienced players or a top tier that spans a huge range of skill tells players little (Phroxzon 2026).
6. **Price a reset.** Decide what resets (the visible rank only, or the estimate too), by how much, and why (current skill, inactivity, accounts boosted or botted). Then count the games to climb back at 50% win rate and the times per year players must do it; League reported top-tier players tiring of re-climbing at each of three splits a year.
7. **Say what moves points, and test the explanation.** If performance changes points (Marvel Rivals), list every statistic and check what players can do to inflate it (skill step 6). Explaining the system openly may still not convince players who are losing (Colp).
8. **Measure.** Track the gap between rank and estimate by tier, the share with points that only fall, games to recover after a reset, new accounts that reach high ranks quickly (possible smurfs), and win rates by tier against prediction (`telemetry-plan`).

## Worked example: *Brasswick League*

Synthetic. *Brasswick League* is a 5v5 game. Each division is 100 points. At their estimate players gain and lose 25 per game. With rank a division above the estimate they gain 20 and lose 30; a division below, they gain 30 and lose 20. Matches are made on the estimate, so most players win about half. Each season resets the visible rank by three divisions; the estimate stays. A match lasts about 30 minutes.

**Finding 1 (calculation).** A player one division above their estimate, winning half their games, loses 0.5 × 20 − 0.5 × 30 = 5 points per game on average: about 20 games to fall the 100-point division. To hold the rank they need 20p = 30(1 − p), p = 60%, which matched games will not give them. Promotion protection that lifts players above their estimate starts this slow, steady fall (steps 1 and 4).

**Finding 2 (calculation).** After a reset of three divisions (300 points), a player below their estimate at 50% gains 5 per game on average: about 60 games, 30 hours, to return, if the 30/20 split held all the way (a larger gap would speed it up, so 30 hours is the upper end). Either scale catch-up gains with the size of the gap, reset by less, or both (step 6).

**Finding 3 (judgement).** Count the share of players in each tier whose losses outweigh gains at 50%; if it is large in upper tiers, as League found, players there will read the ladder as rigged (step 3).

**Finding 4 (judgement).** Players see only the points. Showing whether they are gaining more than they lose, and saying in plain words that this means they are below their skill estimate, may help, but test whether it changes complaints (step 7).

## Sources (paraphrased, not quoted)

- Jon Walker and Ian Fielding, "Ask VALORANT - Rank Rating Edition", *Valorant* website (Riot Games), March 18, 2021 ([post](https://playvalorant.com/en-us/news/dev/ask-valorant-rank-rating-edition/)). Read.
- Shay Robson, "Valorant dev responds to player backlash over Episode 4 rank reset", Dexerto, January 13, 2022 ([article](https://www.dexerto.com/gaming/valorant-dev-responds-to-player-backlash-over-episode-4-rank-reset-1739521/)). Read.
- Riot Phroxzon, "/dev: Split 2 Ranked Update", *League of Legends* website, May 7, 2024 ([post](https://www.leagueoflegends.com/en-us/news/dev/dev-split-two-ranked-update/)). Read.
- Riot Phroxzon, "/dev: MMR-to-Rank Distribution", *League of Legends* website, March 2, 2026 ([post](https://www.leagueoflegends.com/en-gb/news/dev/dev-mmr-to-rank-distribution/)). Read.
- Tyler Colp, "Marvel Rivals dev's transparent, 18-minute breakdown of how ranked isn't rigged fails to placate players who hate losing", PC Gamer, August 22, 2025 ([article](https://www.pcgamer.com/games/third-person-shooter/marvel-rivals-devs-transparent-18-minute-breakdown-of-how-ranked-isnt-rigged-fails-to-placate-players-who-hate-losing)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
