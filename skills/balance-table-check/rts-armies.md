# Armies in real-time strategy games

How to check a real-time strategy game's units and opening: how many units each side has, how hard each counter is, how upgrades and terrain move matchups, when the first attack can land against the first defense, whether units can be read on screen, how new players learn counters, and how to read win and pick data. The general table checks, including the matchup matrix, are in [the balance table check](SKILL.md); fights against computer-controlled enemies are in [encounter-design](../encounter-design/SKILL.md); grid tactics are in [tactics maps](../encounter-design/tactics-maps.md); what to log is in [telemetry-plan](../telemetry-plan/SKILL.md). Multiplayer online battle arenas (lanes, heroes, last hits) are not covered here: no developer account of their design was read for this file.

## What the sources support

Developer interviews and talks reported by journalists, plus two designer blogs. None publishes the data behind its decisions.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Remo 2009 (Game Developer; read) | interview with Dustin Browder, lead designer of *StarCraft II* | multiplayer units kept few enough that players can track both sides and plan ahead; adding a unit means removing one; a unit stays if it is central to a race's identity, not because fans like it; removals tried in play through the data editor; the campaign can use more units | a roster size for other games |
| McWhertor 2011 (Kotaku; read) | Browder's GDC 2011 talk | three races, 45 units, about 12 to 15 per race, against other games with far more; unit size capped so a large unit does not hide up to 20 small ones; cut units moved to the campaign; upgrades (Stim Pack, Baneling speed, creep) swing the Marine and Baneling matchup back and forth; the early Zergling rush kept for tension from the start | that 12 to 15 suits other games |
| Reeves 2011 (Game Informer; read) | the same talk | unit size and effects limited so players and viewers can follow the action; a planned Terran unit cut because it did not fit | measurements of readability |
| Remo 2010 (Game Developer; read) | interview with Browder during the *StarCraft II* beta | carriers built in 12% of Protoss-versus-Terran games, which Protoss won 70% of, does not show carriers are too strong, since players with spare resources late would often win anyway; four inputs checked against each other (stats, forums, top-level play, the team's own play), with a claim no other input backs put on a watch list; campaign and multiplayer balance split after one multiplayer change broke four missions; counter challenges and hotkey challenges, with launch and load screens steering players to them instead of locks; a regional gap (Zerg stronger in Korea) left alone to see how play settled; a cover system dropped because it stalled movement | the effect of any of these |
| Casteel 2021a (Game Developer blog; read) | Brandon Casteel, a blogger who studies strategy game design | definitions: a hard counter is a matchup one side practically cannot win; a soft counter has a cost-efficiency ratio below roughly 2 to 1 and depends on control; hard counters split health and damage into categories so one general unit cannot dominate; downsides are one-sided early fights, units that cannot hurt each other, and dense bonus tables that are hard to read; Casteel's suggestion of softer counters early and harder ones later | that the 2 to 1 line is more than Casteel's definition |
| Casteel 2021b (Game Developer blog; read) | the same author on the opening phase | the opening is for scouting, committing to a plan and setting up, and should be stable enough that nobody loses before they can react; scouting at known checkpoints; rushes should be risky and depend on skill, not a coin flip, with partial success and failure; starting defenses that matter less later; doubling starting workers in *StarCraft II: Legacy of the Void* shortened the opening | measured opening lengths beyond Casteel's estimates |
| Jolicoeur 2021 (Game Developer blog; read) | Draven Jolicoeur, blogger | broad unit classes keep a large roster understandable; traits can flip a matchup; cover, high ground, upgrades and terrain shift counters; tiers manage how strong a counter becomes | any numbers |
| Senior 2016 (PC Gamer; read) | Quinn Duffy, Ian Thomson and Alun Bjorksten of Relic on *Company of Heroes* | directional cover and flanking; short-range fights ending much faster than long-range ones to reward ambushes; rifles should not wear down a tank; an unclear spreading territory system replaced by fixed regions players could read; a tank with many optional upgrades confused players and was simplified | data on the changes |
| Nelson 2021 (Xbox Wire; read) | Philippe Boulle of Relic on *Age of Empires IV* | players must be able to see their units and understand what each can do; campaigns introduce mechanics step by step | how this was tested |
| Walker 2021 (Kotaku; read) | Adam Isgreen and Quinn Duffy on *Age of Empires IV* | eight civilizations, each with its own units, multiply what a player must remember; occasional tooltips that suggest actions and the Art of War challenges shipped; a post-match screen showing where a player lost ground and a tooltip suggesting a counter to a selected enemy unit were future ideas, not shipped | that the future ideas work |
| Carpenter 2024 (PC Gamer; read) | Tim Morten and Tim Campbell of Frost Giant on *Stormgate* | an optional helper that runs worker management, expansion and army production, with each task handed over separately; the stated aim of lowering the skill floor without lowering the ceiling | whether it worked |

## Procedure

1. **Count what a player must hold in their head.** Units per side, then units per matchup (yours plus the opponent's). *StarCraft II* kept about 12 to 15 per race and removed one unit for each one added; *Age of Empires IV*'s developers called eight civilizations a lot to remember. For each unit, write the job no other unit does and whether the side loses its identity without it. A unit that fails both is a candidate to cut or move to the campaign.
2. **Price each counter at equal spend.** For each pair, take the same budget of each unit and compute the time each side needs to destroy the other, using damage after bonuses and health. This ignores losses during the fight, range, speed and control, so it screens; it does not predict. Ratios of 2 or more are hard counters by Casteel's line and below 2 soft; near 1 is no counter at all. Put the ratios in the matchup matrix of step 6 of [the parent skill](SKILL.md) and check every intended counter is where you meant it.
3. **Choose how hard each counter should be.** Hard counters stop one all-round unit from dominating, but they make small early fights one-sided and pairs that cannot hurt each other dull (Casteel). Decide per phase: Casteel suggests softer counters early and harder ones later. Keep the bonus table short enough that a player can say what beats what; broad classes help (Jolicoeur).
4. **Move the matchup through the game.** List upgrades, terrain, cover and range bands that change a ratio, and recompute at each. In *StarCraft II* upgrades swing one matchup back and forth; in *Company of Heroes* short-range fights end much faster than long-range ones, which rewards flanking. A matchup that one upgrade settles for good is worth a second look.
5. **Time the opening.** On one timeline per side write: when the scout can first see the opponent's plan, when the earliest attack can land, and when the earliest answer to it can be ready. If the attack lands before the answer exists and before the scout could see it, the opening is a coin flip. Levers are a starting defense that matters less later, an earlier scout, a later or costlier attack, or a richer start (Casteel). Keep early aggression if it fits; *StarCraft II* kept its rush for tension. Give it partial success and failure, not win or lose.
6. **Check what the screen shows.** Unit size against what it can hide, effects against what they cover, and whether territory and ownership can be read at a glance. *StarCraft II* shrank a unit that would hide up to 20 small ones; *Company of Heroes* replaced spreading territory with fixed regions. Simplify units whose options players cannot follow.
7. **Plan how players learn counters.** Counter challenges and speed challenges, a campaign that adds mechanics step by step, prompts that steer players toward practice rather than locks, and optional automation of upkeep tasks handed over one at a time. Keep campaign balance separate from multiplayer balance so a change to one cannot break the other.
8. **Read balance data with its confounds.** A unit's win rate when built mixes its power with who builds it and when: split by state at the time it becomes available (resources, workers, game length). Check stats against feedback, top-level play and your own games; put a claim no other input supports on a watch list instead of patching. Expect differences between regions and skill bands and decide in advance which ones you act on.

## Worked example: *Thornwall*

Synthetic. A two-player strategy game with mirrored early armies. No numbers here were measured.

| Unit | Cost | Health | Damage per second | Bonus |
|---|---|---|---|---|
| Spear | 60 | 100 | 10 | ×3 against Riders |
| Archer | 60 | 60 | 12 | ×1.5 against Spears |
| Rider | 100 | 160 | 16 | ×2 against Archers |

Intended triangle: Spears beat Riders, Riders beat Archers, Archers beat Spears. Spears and Archers come early; Riders unlock at minute 6.

**Finding 1 (calculation).** At 600 resources a side, seconds each side needs to destroy the other, ignoring losses during the fight:

| Pair | First needs | Second needs | Ratio |
|---|---|---|---|
| Spears against Riders | 3.2 | 10.4 | 3.25, Spears |
| Riders against Archers | 3.1 | 8.0 | 2.6, Riders |
| Archers against Spears | 5.6 | 6.0 | 1.08, Archers |

Two edges are hard counters and the third is close to even, so the triangle has a missing side: Spears have no early answer that clearly beats them.

**Finding 2 (calculation, then judgement).** Raising the Archer bonus to ×2.5 makes Archers need 3.3 s against Spears' 6.0, a ratio of 1.8: a soft counter, which suits the early phase by Casteel's suggestion. The two hard counters involve Riders, which arrive later. Range and speed are not in this model; the Archers' range may widen the gap, so test before tuning further.

**Finding 3 (calculation).** The opening: six Spears are ready at 2:00 and walk 40 s, landing at 2:40. The defender's scout first sees the barracks at 2:20. A tower costs 150 and takes 30 s; at 2:20 the defender has 120 and earns 2 a second, so the tower is done at 3:05, 25 s after the rush lands. Unless the defender guessed, the rush wins. Revision: the starting hall shoots for 20 damage a second, killing a Spear every 5 s. Over the 30 s it takes to kill all six, the Spears deal 10 × 5 × (6 + 5 + 4 + 3 + 2 + 1) = 1,050 damage, less than the hall's 1,500 health. The rush can now kill workers and trade, a partial success, but cannot end the game.

**Finding 4 (judgement).** Each side has 22 units. Apply the identity and unique-job test of step 1 to each; move units that fail it to the campaign. The siege engine's footprint hides about 12 Spears behind it; shrink it or make it translucent when units stand behind it.

**Finding 5 (calculation, then judgement).** Playtest data: Riders appear in 150 of 1,000 games (15%) and those games are won 68% of the time. Split by who leads in workers at minute 6: 120 by the leader, who won 75%, and 30 by the player behind, who won 40%. Across all games the worker leader at minute 6 wins 72% and the player behind 28%. Riders add about 3 points for the leader and 12 for the player behind, from only 30 games. Put the second number on the watch list and look again with more games; do not cut Riders on the 68%.

**Finding 6 (judgement).** Add a counter challenge for each edge of the triangle and offer optional automation of worker production; keep the campaign's unit numbers in their own table.

## Sources (paraphrased, not quoted)

- Chris Remo, "The Design of StarCraft II", Game Developer, October 26, 2009 ([article](https://www.gamedeveloper.com/business/the-design-of-i-starcraft-ii-i-)). Read.
- Chris Remo, "StarCraft II: Building On The Beta", Game Developer, June 4, 2010 ([article](https://www.gamedeveloper.com/business/-i-starcraft-ii-i-building-on-the-beta)). Read.
- Michael McWhertor, "The Sacrifices of StarCraft II Made In The Name of Sports", Kotaku, March 4, 2011 ([article](https://kotaku.com/the-sacrifices-of-starcraft-ii-made-in-the-name-of-spor-5777029)). Read.
- Ben Reeves, "Creating Starcraft II Was Like Creating A New Sport", Game Informer, March 4, 2011 ([article](https://gameinformer.com/b/news/archive/2011/03/04/creating-starcraft-ii-was-like-creating-a-new-sport.aspx)). Read.
- Brandon Casteel, "In Defense of Hard Counters in Real Time Strategy Games", Game Developer, August 1, 2021 ([post](https://www.gamedeveloper.com/design/in-defense-of-hard-counters-in-real-time-strategy-games)). Read; a blog post.
- Brandon Casteel, "Some thoughts about the 'early game' phase of RTS", Game Developer, June 21, 2021 ([post](https://gamedeveloper.com/design/some-thoughts-about-the-early-game-phase-of-rts)). Read; a blog post.
- Draven Jolicoeur, "Rock, Paper, Scissors Design in Strategy Games", Game Developer, January 6, 2021 ([post](https://www.gamedeveloper.com/design/rock-paper-scissors-design-in-strategy-games)). Read; a blog post.
- Tom Senior, "The making of Company of Heroes: prototypes, design and the 'Donkeyschreck'", PC Gamer, October 13, 2016 ([article](https://pcgamer.com/the-making-of-company-of-heroes-design-prototypes-and-the-donkeyschreck)). Read.
- Mike Nelson, "Castles, Kings, and Community: An Interview with the Team Behind Age of Empires IV", Xbox Wire, April 10, 2021 ([article](https://news.xbox.com/en-us/2021/04/10/age-of-empires-4-interview/)). Read.
- Alex Walker, "Age Of Empires 4 Has Some Killer Future Ideas For Newer RTS Players", Kotaku, August 30, 2021 ([article](https://kotaku.com/age-of-empires-4-has-some-killer-future-ideas-for-newer-1847583062)). Read.
- Lincoln Carpenter, "Stormgate developers say they want to lower the RTS skill floor, not the skill ceiling", PC Gamer, July 24, 2024 ([article](https://pcgamer.com/games/rts/stormgate-developers-say-they-want-to-lower-the-rts-skill-floor-not-the-skill-ceiling-its-okay-to-be-a-high-skill-game)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
