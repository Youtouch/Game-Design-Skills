# Fog of war, scouting and shown enemy intent

How to decide what each side knows in a strategy or tactics game: which enemy positions, plans and next moves are shown, which are hidden until scouted, and what it costs to find out. This file adds fog states, scouting roles, sight against threat range, and how much shown intent a player can read. Map layout and turn structure are in [tactics maps](tactics-maps.md); making a shown signal readable is in `feedback-and-readability`.

## What the sources support

Developer interviews and reports, and two designers' opinion pieces. None compares versions of a game with player data.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Wiltshire 2018 (Game Developer; read) | an account of *Into the Breach* by Subset Games (Justin Ma, artist and co-designer; Matthew Davis, co-designer and programmer) | players always see where each enemy will strike next and act to stop it, which became the core mechanic; the team avoided crowding the board with enemies because it became too complex to read; maps were made by hand to avoid unfun layouts; the aim was real choices rather than one obvious move | that shown intent suits other games |
| Wawro 2018 (Game Developer, summarising a Rock Paper Shotgun interview; read) | Ma and Davis on *Into the Breach*'s interface | keeping shown actions clear took much trial and error; ideas were cut when they could not be shown clearly, including weapons playtesters could not grasp; a version with damage markers covering the map was clear to the team but not to a new player; animated tooltips showing a weapon's effect worked better than text | measured comprehension |
| Joscelyne 2012 (Spong; read) | an interview with Pete Murray of Firaxis on *XCOM: Enemy Unknown* | the team needed fog of war, with three states: never revealed, revealed but not currently seen, and seen; walking through a building does not reveal all of it; a grenade gives temporary sight around a corner; Jake Solomon, lead designer, tried showing lines between soldiers and the enemies they could see and dropped it as information the player did not need | Murray's exact role (only the page description gives one: associate producer) |
| Francis 2018 (Game Developer; read) | an interview with Mike McCain, game director of *Battletech* at Harebrained Schemes | how far units see and sensor ranges were hard to balance and were tuned back and forth, tighter in the backer beta; light mechs were given scouting roles because players otherwise raced for the heaviest mechs; enemies detected on sensors are kept apart from enemies in line of sight; some pilots can lock a distant sensor contact to shoot it; the team wants players to scout before committing; the interviewer notes fog of war has fallen out of favour since the 1990s | results of the tuning |
| Shafer 2012 (Game Developer blog; read) | Jon Shafer, then at Stardock and formerly lead designer of *Civilization V*, giving opinion with examples | players need enough information to care about a decision, and confusing choices frustrate; full information can let a game be solved, and some hidden information and randomness keep strategies open; fog of war makes exploring necessary | evidence beyond the examples |
| Casteel 2015 (Wayward Strategy blog; read) | Brandon Casteel, a strategy game designer, giving opinion with examples | uncertainty about the opponent, unlike dice, makes knowledge a resource to gain or deny, with scouting, bluffing and reading intent; fog with two layers (unexplored, then terrain only once units leave); sight blocked by buildings and foliage; radar that can be jammed; games with no fog or with private statistics instead; scouting costs units and attention; hidden feedback can frustrate | data |

## Procedure

1. **List what could be known.** Terrain, enemy positions, enemy forces, what each enemy will do next, odds, the opponent's economy and plans. For each, decide: always shown, shown once scouted, or never shown. Hidden information gives reading and bluffing; shown intent, as in *Into the Breach*, turns each turn into a puzzle about preventing what you can see coming. Decide which the game is about before tuning anything.
2. **Define fog states.** Never seen, seen before but not now, seen now (XCOM's three states). For the middle state, decide what stays: terrain, buildings, the last known position of units, and how old it is allowed to be.
3. **Compare sight with threat range.** For each enemy, threat range is movement plus attack range. Where threat range exceeds the sight of the player's units, enemies can attack from fog; decide whether that is a feature (ambush) or a hole, and what warns the player.
4. **Give scouting a carrier and a cost.** Name which units or tools reveal (light units, scanners, radar) and what taking them costs: a squad slot, a turn, attention. Check that a scout is worth its slot; *Battletech* gave light mechs scouting jobs because players otherwise took only heavy ones.
5. **Separate detection from targeting.** Knowing something is there (a sensor contact) can differ from being able to shoot it (line of sight), with abilities that bridge them, such as *Battletech*'s sensor lock.
6. **Add reveal tools and their answers.** Temporary sight (XCOM's scanner grenade), radar, and the counters: jamming, stealth, decoys (Casteel). Decide whether anything can remove fog for good, and when.
7. **Show only what the player needs, and test it on newcomers.** Each shown intent or preview adds reading load; count markers on a busy turn and remove what does not change a decision, as Solomon dropped sight lines. Check with players outside the team, since *Into the Breach*'s own team read a cluttered version easily.
8. **Measure** (`telemetry-plan`): losses to attackers that were not visible at the start of the turn, turns or units spent on scouting, use of reveal tools, how often scouts are picked, and, in tests, whether players can say what the enemy will do next.

## Worked example: *Ashveil Front*

Synthetic. A turn-based mech tactics game. Heavy mechs see 4 tiles, scouts see 6. Enemy artillery moves 3 tiles and fires 6. Each squad has four slots. In 30 playtest missions, the player lost 85 units, and 34 of those losses came from attackers that were not visible at the start of the player's turn. Only 2 of 30 squads included a scout. A plan under discussion shows every enemy's target with an arrow; late missions have 14 enemies on the map.

**Finding 1 (calculation).** Artillery threat range is 3 + 6 = 9 tiles. That is 5 tiles beyond a heavy mech's sight and 3 beyond a scout's, so artillery within 9 tiles can fire from fog without being seen first.

**Finding 2 (calculation, then judgement).** 34 / 85 = 40% of losses came from unseen attackers. If ambush is meant to be rare, make artillery reveal itself for a turn when it fires, or mark its possible firing area, and check whether that share falls.

**Finding 3 (calculation, then judgement).** Scouts were in 2 / 30 = 7% of squads. Give scouts something the heavy mechs cannot do, such as locking a sensor contact so another mech can fire at it, before raising their sight.

**Finding 4 (judgement).** Fourteen arrows on one map is the crowding the *Into the Breach* team avoided. Either show intent only for enemies in sight, or keep late missions to fewer enemies, and test which one new players read correctly.

## Sources (paraphrased, not quoted)

- Alex Wiltshire, "Reimagining failure in strategy game design in Into the Breach", Game Developer, February 28, 2018 ([article](https://www.gamedeveloper.com/design/reimagining-failure-in-strategy-game-design-in-i-into-the-breach-i-)). Read.
- Alex Wawro, "Into the Breach dev on UI design: 'Sacrifice cool ideas for the sake of clarity every time'", Game Developer, March 5, 2018 ([article](https://gamedeveloper.com/design/-i-into-the-breach-i-dev-on-ui-design-sacrifice-cool-ideas-for-the-sake-of-clarity-every-time-)). Read; the Rock Paper Shotgun interview itself not read.
- Svend Joscelyne, "Firaxis on XCOM: Enemy Unknown - Interview", Spong, March 20, 2012 ([page 2](https://spong.com/feature/10110647/Interview-Firaxis-on-XCOM-Enemy-Unknown/2)). Page 2 read.
- Bryant Francis, "Inside the Harebrained task of reviving Battletech", Game Developer, January 18, 2018 ([article](https://gamedeveloper.com/design/inside-the-harebrained-task-of-reviving-i-battletech-i-)). Read.
- Jon Shafer, "The More You Know: Making Decisions Interesting in Games", Game Developer blog, July 27, 2012 ([post](https://www.gamedeveloper.com/design/the-more-you-know-making-decisions-interesting-in-games)). Read.
- Brandon Casteel, "Battlefield uncertainty and fog of war", Wayward Strategy, January 30, 2015 ([post](https://waywardstrategy.com/2015/01/30/battlefield-uncertainty-and-fog-of-war/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
