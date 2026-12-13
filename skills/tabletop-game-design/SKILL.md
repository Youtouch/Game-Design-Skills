---
name: tabletop-game-design
description: Design or review a board game or other tabletop game played with physical pieces, where the players themselves run the rules - the time budget per turn, the wait between turns at each player count, how the game scales from its smallest to its largest player count, the upkeep and bookkeeping players must carry out and remember, what the table shows, setup and teardown, and the first game. Use when designing a board game, when a game runs much longer than planned, when players wait too long between turns, when one player count plays badly, when players forget steps, or when setup puts groups off. Card draw odds and card complexity are card-game-design; the rulebook is game-design-doc (rules writing reference); roles and downtime in multiplayer in general are social-play-design.
---

# Tabletop Game Design

On a table, the players are the machine. Every rule they carry out, every number they track and every piece they place costs table time and memory, and nothing reminds them of a step they forget. This skill budgets that cost: time per turn, waiting between turns, scaling across player counts, upkeep, what the table shows, setup and the first game. Design only.

## Inputs

- Player count range and the count the game is built around; target length, including setup.
- Turn structure: rounds, turns per round, actions per turn, phases between rounds, and how the game ends.
- Components: boards, cards, tokens, and what each player places, tracks and reads.
- Playtest timings if any: setup, turns, phases, teardown, at each player count.

## Procedure

1. **Budget the time.** Divide the target length by the total number of turns taken by all players: a 90-minute game with 4 players taking 10 turns each gives 90 / (10 × 4) = 2.25 minutes per turn (Engelstein's turn time budget). Do the same for components, such as cards played or spaces moved per turn. Count phases between rounds, scoring and setup separately, since they come out of the same evening. Treat the budget as a starting estimate: Engelstein raised *Zheng He* from 18 to 22 turns because 18 felt rushed in testing, and the game ran longer than first planned.
2. **List what the players must run.** Write down every step that is not a decision: restocking, moving markers, paying upkeep, counting down durations, scoring, reshuffling. Each costs time, and a step with no physical prompt gets forgotten. For each, decide whether it can be done during the player's own turn or while others play (Pavlovich's example is cleanup during the next player's turn), moved into a step players already take (Magic's design team now prefers to put triggers at the start of the first main phase rather than in upkeep, as reported by Greene), tied to one shared end point instead of separate counters (Cook ended most effects at the player's next recovery instead of after a count of rounds), or cut. Exceptions players forget are a cost too (Stegmaier 2013). In a roleplaying game much of this falls on the game master, who also prepares, improvises and keeps track of the world: [tabletop roleplaying games](roleplaying.md).
3. **Compute the wait between turns** at each player count: (players − 1) × turn time, plus any phase in which only one player acts. Cutting a turn into shorter pieces spreads the wait without reducing it (Pavlovich). To keep waiting players involved: simultaneous actions, auctions, trading or reactions on others' turns, effects that trigger on others' turns, fewer open options, hiding information that matters little, and giving a player new information at the end of their turn rather than the start, so they can plan while others play (Pavlovich). Simultaneous play can create a new wait: in *Pendulum*, waiting on a sand timer was not fun either (Jones in Stegmaier 2020). For downtime in multiplayer in general, see `social-play-design` step 7.
4. **Check every player count.** Fill the output table for each count in the range: length, wait, how crowded the board is, and who can gang up on whom. Ways to keep the experience similar: scale the board or market to the count, change the start or end conditions, change how many items are available or what they cost, or add a dummy player (Pavlovich). Rollins shrank *Tasty Humans*' grid as player count rose; *Pendulum* has a board side with fewer spaces for 1 to 3 players. At 3 players, two can team up against the leader; Pavlovich suggests ending at a fixed turn rather than on a condition in the game state. Some games stay good at only part of their range; say which counts are best rather than claim all are. For games the players win or lose together (the game as opponent, one player deciding for all, win rate): [cooperative board games](cooperative.md). For games that change for good across a campaign of sessions: [legacy and campaign games](legacy.md).
5. **Make the state visible on the table.** List what each player needs to see to decide: scores, resources, what others can do, what comes next. Put it on tracks, mats and visible pieces, and reminders on components, so players recognise rather than recall; hide information only on purpose (Sunwall). Each reminder card costs money to print, so put the ones that remove the most questions first.
6. **Budget setup and teardown.** Count placements, shuffles, sorts and separate supplies for each player count, then time them. Weigh setup against length: a long setup can suit a deep game but not a light one (Davis). Ways to cut it: one tray per player that goes straight to the table, storage that keeps pieces sorted, board art that marks where each piece starts, supplies split so both ends of the table can reach them, and decks shipped already shuffled (Davis; Kinne). Treat storage as part of the design.
7. **Make the first game and the first turn work.** A player should be able to score or make progress from the first turn, and have a short-term goal to aim for; a first game that is clunky or long can lose a group before the game gets good, so consider a lighter first-game setup (Stegmaier 2013). For the rulebook, see the [rules writing reference](../game-design-doc/rules-writing.md).
8. **Test with a clock.** At each player count, time setup, each turn, each phase between rounds, and teardown. Log steps players forgot or did wrong and every rules question, and run blind tests where groups learn from the written rules alone (Stegmaier 2013; `playtest-plan-and-report`).

## Output

1. Time budget: `player count | turns per player | turn time budget | phases between rounds | setup | total`.
2. Steps players run: `step | when | time | reminder on the table | decision (own turn / others' turns / merge / shared end point / cut / keep)`.
3. Player count table: `count | length | wait between turns | board or market size | ganging up | best or weak`.
4. Visibility list: `what a player needs to decide | where it is shown | hidden on purpose?`.
5. Setup list: `placements | shuffles | sorts | supplies | time | change`.
6. First-turn check and test plan.

Worked example: [example.md](example.md).

## Pitfalls

- A length on the box that leaves out setup and the phases between rounds.
- Shortening each turn and calling the downtime fixed.
- Testing only at the favourite player count.
- Upkeep with a separate counter for every effect.
- A rule that lives only in the rulebook, with nothing on the table to prompt it.
- Fixing a dull wait with a timer and creating a new one.

## Sources (paraphrased, not quoted)

- Geoff Engelstein, "Slicing Time and Space: The Value of Game Design Budgets", GameTek (Substack), 8 March 2023 ([post](https://gametek.substack.com/p/slicing-time-and-space-the-value)). Read: turn time budget as length divided by all players' turns; the same per-turn budget for components and deck size; *Zheng He* planned at 18 turns and finished at 22 because 18 felt rushed, and ran 45 to 60 minutes against a 30 to 45 minute target. The author's practice; does not cover setup or table space.
- Matt Pavlovich, "Dimensions of Games – Downtime" ([post](https://www.gamesprecipice.com/downtime/)) and "Player Count & Scalability" ([post](https://www.gamesprecipice.com/player-count-scalability/)), Games Precipice. No date on either page. Read: causes of downtime and ways to reduce it with example games; shorter turns spread the wait but do not cut it; four ways to scale a game across player counts; ganging up at 3 players and a fixed end turn as a remedy; games that scale badly. A designer's analysis of published games, not measurements.
- Brandon Rollins, "Board Game Pacing: Keeping Your Game Interesting (Tasty Humans Pt. 5)", 22 July 2019 ([post](https://brandonthegamedev.com/board-game-pacing-keeping-your-game-interesting/)). Read: 30 to 60 minute target; a snake draft makes the first player wait about twice as long, which rarely caused trouble in testing; the game ends after the round in which one player finishes; the grid shrinks as player count rises.
- Jamey Stegmaier with Travis Jones, "Design Diary (Pendulum)", Stonemaier Games, July 2020 ([page](https://stonemaiergames.com/?p=15808)). Read: simultaneous timed rounds so players do not wait for turns; Jones found waiting on a timer was not fun either and tuned the timers; cards to use while waiting; an untimed variant; separate player colours so players move the right pieces.
- "The Top 10 Things I Learned About Game Design in 2013", Stonemaier Games, 29 December 2013 ([post](https://stonemaiergames.com/?p=2809)). No byline; written in the first person by Jamey Stegmaier, who replies in the comments. Read: progress from the first turn; a reason to watch every turn; remove exceptions players forget; blind playtests; short-term goals; the first game matters.
- Evan Sunwall, "Usability Heuristics Applied to Board Games", Nielsen Norman Group, 16 February 2024 ([article](https://www.nngroup.com/articles/usability-heuristics-board-games/)). Read: visible status, recognition rather than recall, reference aids and their printing cost, hidden information as a deliberate choice. Heuristics applied by example, not tested on games.
- Justin Davis, "Setup Time: Board Gaming's Secret Killer", Paperwave (Substack), 30 October 2022 ([post](https://paperwave.substack.com/p/setup-time-board-gamings-secret-killer)). Read: setup time is a barrier separate from rules complexity and length; weigh it against the game's depth; built-in storage and one tray per character as examples. A player's essay.
- Oliver Kinne, "Setup Pains", There Will Be Games ([article](https://therewillbe.games/articles-essays/7576-setup-pains)). No date on the page; its reader comments date from January 2020. Read: many small tokens, unclear placement spots, distant supplies and sorted returned cards slow setup; marked board spots, split supplies and inserts as remedies. A player's essay.
- Monte Cook, "Cypher Design Diaries: Taking Out What's Not Fun", Monte Cook Games, 19 August 2025 ([post](https://www.montecookgames.com/cypher-design-diaries-taking-out-not-fun/)). Read: tracking round-by-round durations is tedious; most effects now end at the player's next recovery, one shared end point. A tabletop roleplaying game, not a board game.
- Jules Chin Greene, "What do you think of the upkeep step in MTG?…", Popverse, 17 December 2025 ([article](https://www.thepopverse.com/gaming-magic-the-gathering-turn-phases-upkeep-mark-rosewater)). Read: reports a blog post by Mark Rosewater that Magic's design team prefers the start of the first main phase to upkeep for triggers; the author says the step is easy to forget. Second-hand; Rosewater's post itself was not read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
