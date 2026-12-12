# Time loops

How to design a game in which a stretch of time repeats and the player starts again with what they learned: what carries over, how long a loop is and how time moves in it, whether the world runs on a fixed schedule, how long it takes to get back to the point of a new experiment, how already-solved steps are cut, what points the player to the next loop, and how state and memory are tracked. Working out facts from clues, and listing what the player must learn, are in [deduction games](deduction.md); the dependency chart and hint ladder are in [puzzle design](SKILL.md); runs that reset with permanent unlocks are in [run-based progression](../progression-curve/run-based.md).

## What the sources support

All are developer interviews or talks reported by journalists. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Francis 2021 (Game Developer; read) | Luis Antonio, director of *Twelve Minutes* | accumulated knowledge as the mechanic, with no objectives, hints or saves; a loop short enough, in a small space with few objects and people, that players can map every variation; players must see quickly how their actions changed things and get back fast to the point before a failure; enough clues to plan the next move, not so many that players are overwhelmed | any loop length for other games |
| Graft 2019 (Game Developer; read) | Alex Beachum and Loan Verneau, designers of *Outer Wilds* | a 22-minute loop where only knowledge carries over, with collectibles and upgrades removed so curiosity is the motive; everything in the solar system runs on its own clock whether the player is there or not; an opening that failed because players had no baseline to notice change; thousands of hours of playtesting | measured effects |
| Palumbo 2021 (Wccftech; read) | Dinga Bakaba, game director of *Deathloop* | a day in four periods, with time advancing when the player leaves an area and the option to skip ahead; four districts and leads whose steps can be done in any order; a deterministic, hand-made world, so the same actions give the same results and can be learned; not escalating like a roguelike; failed attempts retried from the start of a period | what carries over in detail |
| Wood 2021 (GamesRadar+; read) | Dana Nightingale, Dinga Bakaba and Sébastien Mitton of Arkane, via an Edge interview | four areas × four periods give 16 variants; time is the resource each period spends; a code found in one area in the morning used in another later can take half the day, and codes reset overnight but a player who remembers where they are can go straight to them next loop; some routes open only at certain times | numbers beyond these |
| Francis 2022 (Game Developer; read) | Pawel Kroenke, lead narrative designer of *Deathloop*, at GDC 2022 | who remembers the loop decided per character; the player character starts without memory so the player learns alongside; about 70 to 75 radio conversations as information choke points triggered by meaningful actions; messages from earlier loops made reactive after playtesting | measured effects |
| Siuty 2021 (Game Developer; read) | Nick Pearce, writer of *The Forgotten City* | the player remembers characters but they forget the player; gold carries over; dialogue can be cut to the gist on later loops; a helper finishes tasks solved in earlier loops; over 60,000 lines of branching dialogue and hundreds of tracked variables | the share of players using these |
| Nelson 2021 (Xbox Wire; read) | Pearce | avoiding the feeling of repetition named as the main challenge, which film solves by editing and games cannot; handing solved tasks to helpers, several at once, as the answer | measured effects |

## Procedure

1. **Write what carries over.** Knowledge only (*Outer Wilds*, *Twelve Minutes*), some resources (gold in *The Forgotten City*), or powers and gear. Each thing that carries over is a reason to loop other than learning; decide whether you want that.
2. **Choose how time moves.** A running clock (22 minutes in *Outer Wilds*) or periods that advance when the player leaves an area (*Deathloop*). Keep the loop small enough that players can map what happens in it (Antonio). For periods, count variants: areas × periods is the content to author.
3. **Put the world on a fixed schedule.** List what happens where and when, and keep it the same each loop unless the player changes it; knowledge only works if the same actions give the same results (Bakaba). Anything random that a plan depends on breaks the plan.
4. **Count the time back to a new experiment.** For each key moment, write the steps a player must repeat to reach it with what they need, and the minutes those take. Compare with the loop length and the number of attempts you expect. Ways to shorten it: skipping ahead in time, a quick return before a failure, and knowledge that lets the player go straight to a thing (the remembered code).
5. **Cut what is already solved.** Let solved steps collapse: hand them to a helper, shorten known conversations to their gist, or let a learned password stand in for a persuasion. Keep the first time in full; cut only what the player has shown they know.
6. **Point to the next loop.** Each loop should end with something to try next. Give enough clues to plan, not so many that they overwhelm (Antonio); put story beats behind meaningful actions rather than time (Kroenke). List every open lead after each loop; a loop that ends with none is a stall. For mapping each fact and its routes, use [deduction games](deduction.md) step 7.
7. **Track state and memory.** List the variables that persist and reset, and for each character whether they remember the player or the loop. Trace the dialogue each state combination reaches; *The Forgotten City* tracked hundreds of variables.
8. **Playtest the first loops and the stalls** (`playtest-plan-and-report`). Check players notice change (the *Outer Wilds* opening failed without a baseline), log time per loop spent repeating against trying something new, and note where players end a loop with nothing to try.

## Worked example: *Bellhollow*

Synthetic. A mystery in a village that resets every 20 minutes; only knowledge carries over. The final scene happens at the bell tower at minute 16. No numbers here were measured.

**Finding 1 (calculation).** To reach the tower with what they need, a player fetches a key (3 minutes), persuades a guard (4 minutes of dialogue), takes a lantern (2 minutes) and walks (3 minutes): 12 minutes each loop. If players need about 6 attempts at the final scene, that is 72 of 120 minutes, 60%, spent repeating known steps.

**Finding 2 (calculation, then judgement).** Revision: once the player has heard the guard's password, saying it takes 30 seconds; knowing where the key is cuts fetching it to 1 minute; a helper brings the lantern once the player has fetched it once. Repeated steps fall to 4.5 minutes a loop, 27 of 120 minutes, about 22%. The first loop through each step stays in full.

**Finding 3 (judgement).** The guard's patrol is random, so a plan to slip past at minute 10 works some loops and not others. Fix the patrol to a schedule players can learn.

**Finding 4 (judgement).** After loop 1, players hold one lead, which points to a scene they cannot reach until loop 3. Add a second lead reachable in loop 2, so no loop ends with nothing to try.

**Finding 5 (judgement).** The baker remembers the player's earlier visits in one line of dialogue but not in another. List each character's memory rule and check every line against it.

## Sources (paraphrased, not quoted)

- Bryant Francis, "Using 'accumulated player knowledge' to drive design decisions in Twelve Minutes", Game Developer, September 9, 2021 ([article](https://gamedeveloper.com/design/q-a-i-twelve-minutes-i-director-luis-antonio-on-making-good-time-loop-games)). Read.
- Kris Graft, "Live, die, repeat: How Outer Wilds piques curiosity in an ambivalent solar system", Game Developer, June 18, 2019 ([article](https://www.gamedeveloper.com/design/live-die-repeat-how-i-outer-wilds-i-piques-curiosity-in-an-ambivalent-solar-system)). Read.
- Alessio Palumbo, "Deathloop Q&A – Arkane on How Time Passes in the Game, Why It's Not a Roguelike and Much More", Wccftech, May 19, 2021 ([article](https://wccftech.com/deathloop-qa-arkane-on-how-time-passes-in-the-game-whether-its-a-roguelike-and-more/)). Read.
- Austin Wood, "How Deathloop's 'murder puzzle' turns 4 levels into 16 using secrets you might not even find", GamesRadar+, April 15, 2021 ([article](https://www.gamesradar.com/amp/how-deathloops-murder-puzzle-turns-4-levels-into-16-using-secrets-you-might-not-even-find/)). Read; reports an Edge interview.
- Bryant Francis, "Using time loop logic to shape Deathloop's narrative", Game Developer, March 28, 2022 ([article](https://www.gamedeveloper.com/gdc2022/using-time-loop-logic-to-shape-deathloop-s-narrative)). Read; the talk itself not watched.
- Luke Siuty, "Depth, direction, agency: The looping narrative structure of The Forgotten City", Game Developer, October 12, 2021 ([article](https://www.gamedeveloper.com/design/delving-into-the-narrative-structure-of-the-forgotten-city)). Read.
- Mike Nelson, "The Forgotten City: Interview with Creator Nick Pearce", Xbox Wire, November 8, 2021 ([article](https://news.xbox.com/en-us/2021/11/08/the-forgotten-city-interview/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
