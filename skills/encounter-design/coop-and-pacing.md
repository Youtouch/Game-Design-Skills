# Co-op scaling and adaptive pacing

How a fight should change with the number of players, and how a game can place threats and rest periods during play instead of by script. Run the [pressure check](SKILL.md) for each player count; this file says what to scale, what scaling does to the check, and what the sources do and do not support. The relationship between players (who needs whom) belongs to `social-play-design`.

## What the sources support

All are developer accounts. None reports a measured comparison of scaling or pacing methods.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Booth 2009, "The AI Systems of Left 4 Dead" (Valve slides; read) | the talk's own slides | the Director estimates each survivor's intensity from damage taken, being incapacitated, being pulled off ledges and nearby kills, decaying over time except during combat, and uses the highest of the four; it cycles build-up (full threat until intensity peaks), a 3 to 5 s sustained peak, a fade at minimal threat, and 30 to 45 s of relaxation or until the team moves far enough on; it changes how often threats come, not how strong they are; bosses are placed along the route and ignore it; wandering and special enemies spawn only in areas the survivors cannot see; mobs every 90 to 180 s on Normal, 75% from behind; designers place item locations and the Director picks which appear; static placement lets players memorise | that the intensity estimate matches what players feel (the slides call it crude); measured effects |
| Booth 2009, "Replayable Cooperative Game Design: Left 4 Dead" (Valve slides, GDC 2009; read) | the same speaker on co-op design | the team as one player; each special enemy targets a co-op failure (the Hunter pounces on stragglers, the Smoker pulls a player away); downed players create rescues; keep the cost of leaving the group visible and fair rather than hidden leashes, teleports or out-of-bounds damage; mobs of 20 to 30 | that sales and awards (cited in the slides) came from these systems |
| *Full Metal Furies* developers 2017 (Game Developer; read) | a developer-written account of a 1 to 4 player action RPG | over 100 values change with player count, many as hand-set tables rather than formulas; enemy stats grow roughly logarithmically, so two players do not make it exactly twice as easy; extra large enemies at some counts but not others (none added from two to three players); enemy counts limited for readability; solo players control two heroes and swap, so revives still exist alone; stronger players draw more enemy attention | the values themselves; results |
| Francis 2023 (Game Developer; read) | Ska Studios on *Salt and Sacrifice* co-op | enemies have about 75% more health with more than one player; boss damage rises only slightly; a hit that nearly kills a solo player kills in co-op, because a partner can revive; the studio thought co-op bosses were easier than intended, and players after launch said they were harder | why the two readings differed |

## Procedure

1. **List the player counts** the fight must work for, and whether the same people play it at different counts. Decide what should stay the same across counts: fight length, the chance of losing, the number of things to watch, or the encounter question itself.
2. **Run the pressure check at each count.** Team damage grows with players; incoming damage is split among them; revives add effective health. Write time to clear and margin per count before choosing a scaling rule.
3. **Choose what to scale**: enemy health, enemy damage, the number attacking at once, enemy types and behaviour, or spawn rate. Each changes a different part of the check: health changes fight length, damage changes how fast one player falls, numbers change readability. Expect a table per count, not one formula.
4. **Check readability at the top count**: simultaneous tells and how many enemies are on screen (`feedback-and-readability`). More enemies is the scaling that most often hides the question.
5. **Decide what solo play keeps**: revives, team buffs, roles. If a mechanic needs a partner, give solo players a substitute or accept that the solo game is a different game.
6. **For adaptive pacing**, name the intensity estimate (which events raise it, how it falls), the cycle (build-up, peak, rest) with durations, what changes (frequency or strength), what is exempt (bosses, scripted beats), and where threats may appear (out of view, behind or ahead). Keep the estimate per player and decide how the team value is formed.
7. **Test each count** (`playtest-plan-and-report`, `telemetry-plan`): time to clear, downs and revives, and wipes per player count; for a Director, log its state over time against downs and quits. Ska Studios' James Silva notes that small teams replaying their own fights find difficulty hard to judge.

## Worked example: *Brinewatch*

Synthetic. *Brinewatch* is a 1 to 4 player co-op action game. Each player has 200 health and deals 40 damage per second after misses. An elite has 600 health and deals 10 damage per second to one target at a time. Assume the fight is lost when the whole team is down, with no revives: the team lasts 200N / 10 = 20N seconds for N players.

| Players | Health × N: clear time | margin | +75% above solo: clear time | margin |
|---|---|---|---|---|
| 1 | 15 s | 1.33 | 15 s | 1.33 |
| 2 | 15 s | 2.67 | 13.1 s | 3.05 |
| 3 | 15 s | 4.0 | 8.8 s | 6.86 |
| 4 | 15 s | 5.33 | 6.6 s | 12.2 |

**Finding 1 (calculation).** Scaling health by the player count keeps the fight's length but not its danger: the elite's damage is shared, so the margin grows with each player, to four times solo at four players, before revives. "The same fight at every size" holds for time only.

**Finding 2 (calculation).** A flat +75% above solo, the figure Ska Studios reported, makes four players clear in 6.6 s against 15 s alone, with about nine times the solo margin. That may suit a game where co-op is meant to be easier; if not, it needs a value per count.

**Finding 3 (calculation, then judgement).** Scaling damage by N as well holds the team margin at 1.33, but the elite then deals 40 per second to its target at four players, so one player falls in 5 s instead of 20. The danger moves from the team to whoever is targeted, which works only if a partner can reach them to revive, as *Salt and Sacrifice* relies on. A second elite instead would hold the margin through numbers but doubles the tells to read. Choose per count, then log clear time, downs and revives at each.

## Sources (paraphrased, not quoted)

- Michael Booth, "The AI Systems of Left 4 Dead", Valve, 2009 ([slides](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)). Read.
- Michael Booth, "Replayable Cooperative Game Design: Left 4 Dead", Valve, GDC 2009 ([slides](https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf)). Read.
- "Making a Better Single-player and Co-Op Experience", Game Developer, November 13, 2017 ([article](https://www.gamedeveloper.com/game-platforms/making-a-better-single-player-and-co-op-experience)), written by the developers of *Full Metal Furies*. Read.
- Bryant Francis, on adding co-op to *Salt and Sacrifice*, Game Developer, November 7, 2023 ([article](https://gamedeveloper.com/programming/the-highs-and-lows-of-just-adding-multiplayer-to-i-salt-and-sacrifice-i-)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
