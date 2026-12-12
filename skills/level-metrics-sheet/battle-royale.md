# Battle royale and convergence

How to check a large free-for-all or squad map where many players start apart and are brought together: how far apart players are at each stage, whether a player can reach the next safe area in time, and what pulls players into fights (a shrinking area, objectives, or both). Spawns, lanes and side balance for smaller maps are in [multiplayer maps](multiplayer-maps.md); this file adds the stages of a match on one large map.

## What the sources support

One is a developer account, one reports a developer interview secondhand, and one is a critic's argument. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| *PUBG* map design (Game Developer staff, 2017; read) | an interview with Brendan Greene, creator of *PlayerUnknown's Battlegrounds* | up to 100 players dropped from a plane; towns hold more loot and more early danger, remote areas less of both; item spawns tuned; terrain and buildings varied in every direction; a play area that shrinks over time to push players together, with death outside it; bombed zones that move to flush out players who stay put; sound attenuation and occlusion to place threats; hundreds of playtests, played to win | map size, zone timings or any measured result |
| Cryer 2021 (GamesRadar, citing a Washington Post interview; read, original not read) | Patrick Kelly, development lead on *Call of Duty: Warzone* at Infinity Ward | the game was designed for 200 players and cut to 150, partly to make playtesting manageable; each test needed 100 to 150 recruited players and varied lobbies, and staff skill could skew results; file size limited what could be shipped | the effect of the count on play |
| Park 2022 (PC Gamer; read) | a critic's argument, no developer quoted | the shrinking area can make matches feel random and reward hiding; Park's estimate of a battle royale match as about 10 minutes looting, 20 wandering and 5 of real play; *Hunt: Showdown* brings 12 players together on a map of about 1 km by 1 km through shared objectives (bosses that alert the lobby when killed) and lets players leave at extraction points | that these estimates hold for any game; that objectives work better for players in general |

## Procedure

1. **Write the stages**: player count, map area, and for each phase of the safe area its size, when it is announced, when it starts to close and when it finishes. Write assumed survivors at each phase start, from playtests if you have them.
2. **Compute spacing per stage**: density = players alive / area; the mean distance to the nearest other player is about `1 / (2√density)` if players were spread at random (the same rough check as in `level-beat-chart`'s open worlds reference). Landing spots and loot cluster players, so treat it as an average to compare stages, not a prediction of fights.
3. **Check the move to safety**: for each phase, the farthest a player inside the old area can be from the new one. If the new area can sit anywhere inside the old, that is `2 × (old radius − new radius)`. Divide by speed on foot and by vehicle, and compare with the time before the area closes.
4. **Decide what draws players together**: the shrinking area, loot, objectives, sounds, or alerts. For each, write who it pushes (everyone, the leader, the hidden) and whether waiting in place is a strong choice.
5. **Check the landing**: how loot and danger spread across the map, and what choice that gives players at the start.
6. **Size the playtests**: how many testers a full match needs and how skill mix affects results, before relying on full-lobby tests.
7. **Measure in play** (`telemetry-plan`): kills and first fights by minute and place, deaths outside the safe area, distance travelled per phase, time with no enemy in sight, and placement against time spent hidden.

## Worked example: *Cinder Isle*

Synthetic. *Cinder Isle* is an 8 km by 8 km island for 100 solo players. The safe area finishes closing to radius 3.0 km at minute 5, 1.8 km at minute 10, 1.0 km at minute 14, 0.5 km at minute 18 and 0.2 km at minute 21. Each new area is announced 90 seconds before the edge starts moving, and the edge reaches it 2.5 minutes later: 4 minutes from announcement to fully closed. The new area can sit anywhere inside the old one. Assumed survivors when each of those areas is reached, from an early playtest: 70, 45, 25, 12 and 6. Players run 6 m/s; vehicles do 20 m/s.

**Finding 1 (calculation).** Mean nearest-neighbour spacing, as a rough random-spread figure: 400 m at the start (100 players on 64 km²), 318 m at minute 5, 238 m at minute 10, 177 m at minute 14, 128 m at minute 18 and 72 m at minute 21. Spacing falls only a fifth in the first 5 minutes and drops below half only by minute 14. Most fights before then will come from landing clusters, not from the area.

**Finding 2 (calculation).** From the 3.0 km area to the 1.8 km one, a player can be up to 2 × (3.0 − 1.8) = 2.4 km from safety. On foot that is 400 seconds, nearly 7 minutes; the area is fully closed 4 minutes after the announcement. A runner on the far side cannot make it without a vehicle (2 minutes). From 1.8 to 1.0 km the worst case is 1.6 km: 267 seconds on foot, still over 4 minutes. Either lengthen those phases, keep the next area nearer the centre, or make sure vehicles are easy to find.

**Finding 3 (judgement).** Late phases put 12 players within 128 m of each other on average. Whether hiding or moving wins there decides the end of most matches; Park argues the shrinking area rewards hiding. Log placement against time spent stationary before deciding whether to add pressure beyond the area.

## Sources (paraphrased, not quoted)

- Game Developer staff, "Designing the giant battle royale maps of Playerunknown's Battlegrounds", Game Developer, April 27, 2017 ([article](https://gamedeveloper.com/design/designing-the-giant-battle-royale-maps-of-i-playerunknown-s-battlegrounds-i-)). Read.
- Hirun Cryer, "Call of Duty: Warzone was originally designed with 200 players in mind", GamesRadar, April 21, 2021 ([article](https://gamesradar.com/call-of-duty-warzone-was-originally-designed-with-200-players-in-mind)), citing a Washington Post interview not read here. Read.
- Morgan Park, "The future of battle royale is here, and there's no circle", PC Gamer, February 17, 2022 ([article](https://www.pcgamer.com/au/the-future-of-battle-royale-is-here-and-theres-no-circle/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
