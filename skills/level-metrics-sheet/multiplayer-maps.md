# Multiplayer maps

How to check a competitive or team map for routes, travel times, held positions, high ground, spawns and side balance. This reference adds what the [level-metrics-sheet](SKILL.md) audit does not cover when other players, not designed encounters, decide where fights happen. Model routes and travel with [steps 1 and 2](SKILL.md); this file says what to measure on a multiplayer map and what the sources do and do not support.

## What the sources support

All sources are practitioner accounts or analyses. None reports measured player outcomes for a layout.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Holloway 2013 (Game Developer; read) | interviews with Kynan Pearson (lead multiplayer level designer, 343 Industries, *Halo 4*), Mike Clopper (lead level designer, Certain Affinity) and Geoff Smith (game designer, Respawn) | Pearson: the team sets standards for map size and for time to cross the map or reach an objective, aiming for low time to death with a breather between fights; avoid dead ends and unused areas; a common practice gives any defensible area three entrances; gaps should be clearly makeable or clearly not; symmetric maps suit end-to-end objective modes because neither side gets better elevation or cover; maps grew when sprint became standard. Smith: check whether high ground is used, too strong, clearable by the other team, or too easy to hold. The author: power weapons and vehicles pull players, and *Halo 4* marks them on screen; orientation cues such as Blood Gulch's decals; *Modern Warfare 2* capture the flag swaps ends at halftime, which helps asymmetric maps | any travel-time target or entrance count as a rule outside those games; measured effects |
| Burkart 2015 (80.lv; read) | a level designer's eight points for deathmatch maps | flow first; keep spawns out of enemy sight so they cannot be camped; about 2 to 3 spawn points per player in free-for-all (8 to 12 for 4 players); spawn players facing something interesting or a weapon; sounds that give away position (puddles, creaking boards) and distinct sounds for pickups and lifts; light paths clearly and under-decorate rather than over-decorate; use the game's own movement; size changes cost, not difficulty by itself | the spawn ratio for team modes or other games |
| Gaunt 2017 (Game Developer blog; read) | a blogger's layout analysis of *Dust II*, *Temple of Anubis* and *Sovereign*, with diagrams and no data | read a map as lanes, choke points and a "line of scrimmage" where the teams meet; *Dust II* has three pathways and two entries to each objective; too many routes make objectives hard to defend, and too many choke points make each choice matter less | that three lanes or two entries are right for any map |
| Fenlon 2020 (PC Gamer; read) | Chris Carney and Steve Cotton, who led multiplayer map design for *Halo 2* and *Halo 3*, on *High Ground* | a strongly asymmetric attack-and-defend map can still work for other modes; entrances were added during development (the design document had one alternate entrance, the final map two); the sniper tower's height was tied to a jump pad so attackers could reach it | spawn design (not discussed); playtest data |
| Hullett 2012 (PhD dissertation, UC Santa Cruz; definitions read) | a catalogue of first-person shooter level patterns, with studies of player behaviour | names: choke point (narrow, no alternative route, exposed), stronghold (confined, covered, few entries, easy to defend), flanking route (alternative path to an enemy's side or rear), sniper location (elevated, protected, overlooking), gallery (elevated beside a narrow passage), split level (a corridor whose upper part fires down on the lower) | multiplayer findings: the studies were on single-player levels, and the results chapters were not read here |

## Procedure

1. **Fix the frame first.** Players per side, modes, move speed (with sprint or dash), weapon and ability ranges, respawn time and the objective rule. Map size follows from these; Pearson says *Halo 4*'s maps grew once sprint became standard.
2. **Draw the route graph** (step 1 of the [skill](SKILL.md)): spawns, objectives, power items and every held position. Name each place with Hullett's words where they fit. Mark dead ends and count entrances to every held position; treat three as one team's practice, not a rule. Mark where the teams first meet.
3. **Time the routes for each side**: spawn to each objective by each route, objective to objective, and death to back in the fight (respawn plus travel). On a map meant to be fair by symmetry, compare the sides; on an asymmetric map, write down which side the difference favours and what pays for it (a side swap, mode rules).
4. **Check held positions and high ground** with Smith's four questions: is it used, too strong, clearable by the other side, too easy to hold? Each needs a route up for the side it watches. List sightlines from it against the weapon and ability ranges.
5. **Check spawns**: out of enemy sight, facing something that orients (a landmark, a weapon), and how far from the first fight. For free-for-all, Burkart's 2 to 3 per player is one designer's starting point. Spawn selection rules are not covered by the sources read here.
6. **Place items and power weapons** knowing they pull players; in a symmetric map, time them from each side. Decide whether they are marked or learned.
7. **Check readability**: jumps clearly makeable or not (feasible and inviting are separate claims: [step 3](SKILL.md)), position-revealing sounds, players visible against the set dressing.
8. **Measure in play** (`telemetry-plan`): win rate by side with its uncertainty ([turn order](../balance-table-check/turn-order.md)), route use per side, where kills happen and from where, time to first engagement, time on each held position. Pearson's team sets standards for crossing times and aims for a low time to death.

## Worked example: *Kilnyard* on *Ferrygate*

Synthetic. *Kilnyard* is the 3v3 arena brawler from the [ability-kit-design example](../ability-kit-design/example.md): heroes run at 5 m/s with a 4 m dash on an 8 s cooldown; Ember, the ranged hero, hits up to 12 m. The new control-point map *Ferrygate* has a river across team B's side. Respawn takes 6 s; the point captures after 10 s with no enemy on it.

| Route | Team A | Team B |
|---|---|---|
| Spawn to point, main | 38 m | 44 m (bridge) |
| Spawn to point, flank | 55 m | 70 m |
| Spawn to balcony over the point | 20 m (stairs) | no route except across the point |

The balcony is 10 m from the centre of the point.

**Finding 1 (calculation).** At round start, A reaches the point in 38 / 5 = 7.6 s and B in 44 / 5 = 8.8 s, so A arrives 1.2 s first. Both teams have the same dash, so it does not close the gap. 1.2 s cannot capture (10 s needed), but A is set up on the point and its approaches when B arrives, every round. **Levers:** move B's spawn or the point by 6 m, or swap sides each round as the author notes *Modern Warfare 2* does at halftime; then check side win rates.

**Finding 2 (calculation).** The flank costs A 17 m (3.4 s) more than the main route and B 26 m (5.2 s) more. Death to back on the point by the main route is 6 + 7.6 = 13.6 s for A and 6 + 8.8 = 14.8 s for B, so B's flank adds about a third to its return. Whether B stops flanking is a hypothesis; route use per side in playtests will show it. **Lever:** shorten B's flank to about 61 m to match A's 3.4 s extra.

**Finding 3 (count and judgement).** The balcony is a stronghold with one entrance, and that entrance is on A's side. Ember on the balcony reaches the whole point (10 m within 12 m), and B can answer only by crossing the point. By Smith's questions, B cannot clear it. **Levers:** a second route up from B's side (Carney and Cotton tied *High Ground*'s tower height to a jump pad for attackers), or lower the balcony out of Ember's range. Test: kills from the balcony by side and time held by each side.

## Sources (paraphrased, not quoted)

- James Holloway, "Deathmatch Map Design: The Architecture of Flow", Game Developer (then Gamasutra), June 26, 2013 ([article](https://www.gamedeveloper.com/design/deathmatch-map-design-the-architecture-of-flow)). Read.
- Ben Burkart, "8 secrets of a great multiplayer map", 80.lv, June 2, 2015 ([article](https://80.lv/articles/8-secrets-of-a-great-multiplayer-map/)). Read.
- Curtis Gaunt, "Analyzing level layouts to improve level design in competitive FPS", Game Developer blog, April 5, 2017 ([post](https://gamedeveloper.com/design/analyzing-level-layouts-to-improve-level-design-in-competitive-fps)). Read.
- Wes Fenlon, "What made Halo 3's High Ground a great map, according to the people who made it", PC Gamer, July 17, 2020 ([article](https://www.pcgamer.com/what-made-halo-3s-high-ground-a-great-map-according-to-the-people-who-made-it)). Read.
- Kenneth M. Hullett, *The Science of Level Design: Design Patterns and Analysis of Player Behavior in First-Person Shooter Levels*, PhD dissertation, University of California, Santa Cruz, 2012 ([eScholarship](https://escholarship.org/uc/item/1m25b5j5)). Pattern definitions and study design read; results not read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
