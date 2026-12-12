# Asynchronous play

How to check multiplayer where players are not online at the same time: turns taken hours apart, ghosts and traces left by other players, shared structures, leaderboards, and worlds that move on while a player is away. This file adds what developers of such games reported. The relationship between players, negative interactions and pacing per role are in the [main procedure](SKILL.md); score and rank systems are in `ranking-and-matchmaking`.

## What the sources support

A developer's design analysis and developer interviews. None reports measured outcomes for a design change.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Johnson 2009 (Game Developer; read) | a design analysis by Soren Johnson, then at Maxis, earlier a *Civilization IV* designer | synchronous play is a design choice, not a given; games where players move one after another crawl when played asynchronously, while *Diplomacy*'s simultaneous orders give every player a decision every turn; *Civilization IV*'s PitBoss mode let up to 32 players log on at any time, with simultaneous moves and a 24-hour turn timer; zero-sum raiding works badly when the victim is offline, and protecting resources undoes the raid, so the author prefers parallel competition or results resolved without the defender; *Parking Wars* turns the time players are offline into the game; the author argues for rules made for asynchronous play rather than adapted from synchronous ones | how many players finished games; any measured comparison |
| Bruneau 2012 (Game Developer; read) | a feature by Derek Bruneau, developer of the asynchronous RPG *Conclave* | a fixed turn order for more than two players caused frustration from waiting; the team let players take one turn per round in any order, which cut waiting and let players set up each other's actions; two players can then submit at almost the same time, so one action may become wasted or invalid, which the team judged worth the extra work | turn timers, notifications or players who stop playing; any numbers |
| Juba 2019 (Game Informer; read) | answers from Hideo Kojima on *Death Stranding* | players never see each other but see the tracks and traces others leave; likes are given freely, with no thumbs down, because negative ratings feel like attacks; objects with few likes may disappear; communication is indirect, so players have to think about how others will read what they leave | how disappearance is decided |
| Gerblick 2019 (GamesRadar+; read) | a report of a Kojima interview with PlayStation Access | Kojima: all connections between players are based on positive intent and feedback; Kojima was worried whether that would work and was pleased by players saying they had become kinder | measured behaviour |
| Maxwell 2021 (ScreenHub; read) | an interview with Ben Marrinan, creative director of *Phantom Abyss* | players see ghostly replays of earlier players' failed attempts, which act as clues; finished temples vanish; players need not schedule play together; the team wanted to avoid players feeling like a burden or being judged by others | how many ghosts are shown or how they are chosen |
| Turi 2022 (PlayStation Blog; read) | an interview with Hidetaka Miyazaki on *Elden Ring* | signs placed by players are gathered into a pool of players available to summon; the barrier to multiplayer was lowered, with fewer steps before players can get help from others | whether more players used help |

## Procedure

1. **Name what crosses between players, and when.** Turns, traces (ghosts, messages, structures), results (scores, leaderboards), or a shared world that changes. Write how long each takes to reach the other player.
2. **Count the waiting.** With a fixed turn order, a player's wait between turns is the other players' reply times added together. Multiply by the number of rounds for the length of a match. Johnson's point about sequential games is this sum.
3. **Choose the turn structure.** Fixed order, free order within a round (Bruneau), or simultaneous orders resolved together with a timer (*Diplomacy*, PitBoss). Free order and simultaneous orders need a rule for actions that arrive together or conflict.
4. **Decide what happens to the absent player.** For bases that other players attack while their builder is away, see [build and raid](build-and-raid.md). List every way an action can cost an offline player something. Johnson's options: parallel competition, protection, or results resolved without the defender. Name who carries the cost when a player stops replying (`telemetry-plan` for how often it happens).
5. **Choose which traces to show, and how many.** Ghosts, markers and structures help and teach (Marrinan's failed runs as clues), but many in one place hide the level and give away its answers. Decide a limit per place and how traces leave (Kojima: objects with few likes may disappear).
6. **Choose the feedback channel.** Positive only (likes, no thumbs down, as in *Death Stranding*) or with negative ratings. Any free text needs moderation; decide whether players write text at all.
7. **Use the time players are away.** Decide what changes while a player is offline: a world that moves on, structures built by others, results to read on return. Johnson's model is a game whose offline time is its content.
8. **Lower the steps to help.** Count the steps between a player wanting help and getting it (Miyazaki's summon pool cut them). Avoid making a player feel they are holding others up (Marrinan).

## Worked example: *Lantern Post*

Synthetic. A four-player asynchronous tactics game with a fixed turn order and 30 rounds. Testers take a median of 3 hours to reply. Players share a map and leave route markers for each other on bridges.

**Finding 1 (calculation).** A player waits for three others: 3 × 3 = 9 hours between their own turns. A round takes 4 × 3 = 12 hours, and a match 30 × 12 = 360 hours, 15 days.

**Finding 2 (calculation, then judgement).** With free order within a round, a round ends when the slowest of the four has acted. If the slowest typically replies in 5 hours, a match takes 30 × 5 = 150 hours, about 6 days. That assumption needs testing data. Two players can now move onto the same tile within the same minute, so the rules need an order for that case (for example, the first received moves and the second's action is refunded).

**Finding 3 (calculation).** A popular bridge collects 200 markers in a week. Showing 5, chosen by likes, covers 2.5% of them. Removing markers with fewer than 3 likes after a week keeps the bridge readable without a thumbs down.

**Finding 4 (judgement).** Players can capture an offline player's outpost. That player learns of it only on return, with no chance to defend. Either resolve the attack with the defender's standing orders or change it to a race for the same objective.

## Sources (paraphrased, not quoted)

- Soren Johnson, "Analysis: Asynchronicity In Game Design", Game Developer, July 7, 2009 ([article](https://www.gamedeveloper.com/game-platforms/analysis-asynchronicity-in-game-design)). Read.
- Derek Bruneau, "Making asynchronous gameplay work for more than two players", Game Developer, October 18, 2012 ([article](https://gamedeveloper.com/design/making-asynchronous-gameplay-work-for-more-than-two-players)). Read.
- Joe Juba, "Hideo Kojima Answers Our Questions About Death Stranding", Game Informer, September 16, 2019 ([article](https://gameinformer.com/interview/2019/09/16/hideo-kojima-answers-our-questions-about-death-stranding)). Read.
- Jordan Gerblick, "Kojima is most proud of Death Stranding's "positive" shared-world multiplayer approach", GamesRadar+, November 8, 2019 ([article](https://gamesradar.com/kojima-is-most-proud-of-death-strandings-positive-shared-world-multiplayer-approach)). Read.
- Jini Maxwell, "Phantom Abyss is online multiplayer without the scheduling nightmare", ScreenHub, July 30, 2021 ([article](https://www.screenhub.com.au/2021/07/30/phantom-abyss-is-a-social-game-without-the-scheduling-nightmare/)). Read.
- Tim Turi, "An interview with FromSoftware's Hidetaka Miyazaki", PlayStation Blog, January 28, 2022 ([article](https://blog.playstation.com/2022/01/28/an-interview-with-fromsoftwares-hidetaka-miyazki/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
