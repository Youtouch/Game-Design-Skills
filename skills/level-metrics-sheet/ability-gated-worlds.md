# Ability-gated worlds

How to check an interconnected world where new abilities open new places (often called a metroidvania): the order abilities open areas, how many ways forward the player has at each point, how far they walk back to use a new ability, where shortcuts and checkpoints sit, and which sequence breaks to keep. It extends step 1 of the [skill](SKILL.md) (routes and returns) to worlds whose routes change as the player gains abilities.

## What the sources support

All are developer accounts. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Fenlon 2017 (PC Gamer; read) | an interview with Ari Gibson and William Pellen, co-directors of Team Cherry, on *Hollow Knight* | an early plan with a fixed ability order and one path, later split into sections with much of the hard gating removed, so many abilities became optional; as many connections between areas as possible, for navigation and backtracking; Gibson finds ending up near a destination with no way to reach it frustrating; unintended skips kept unless they could trap a player; a central hub with areas around it; a planned area cut because the world was getting too big to remember; rooms blocked out in simple tiles and checked by jumping through them | measured results |
| Serin 2025 (GamesRadar, quoting an ACMI interview; read, original not read) | Gibson and Pellen on *Hollow Knight: Silksong* | most such games follow a find-ability, open-next-area loop; *Silksong* plays that down, and Pellen says where the player goes is not set by their abilities, with three or four valid directions at a time, some leading to abilities and some to new places; a player stuck on a hard boss or section can turn and try another route | how players actually spread across routes |
| Yarwood 2019 (Game Developer; read) | an interview with Enrique Colinet, level designer at The Game Kitchen, on *Blasphemous* | the team wanted players who dislike backtracking to be able to avoid it; shortcuts opened by breakable objects after levers cluttered the screen; reusable teleports and lifts between distant districts; bosses placed near shortcuts so players can go straight on after a fight; a mostly linear opening, then a first branch with two valid routes of different difficulty, and a patch that made the easier route look safer after players struggled on the hard one; checkpoints about one per area and never more than seven screens apart; a separate map screen showing how areas connect | that seven screens suits other games |
| Harris 2020 (Game Developer; read) | an interview with Thomas Mahler, creative director at Moon Studios, on *Ori and the Will of the Wisps* | levels blocked out, playtested and revised until approved before art; physics-based movement allowed sequence breaks, handled by adjusting the world; the world as one large puzzle in which a change in one area can affect a distant one; two expert speedrunners hired to find sequence breaks | measured results |

## Procedure

1. **Draw the ability graph**: areas as nodes, connections as edges, and each edge's requirement (an ability, a key, a switch on the far side). Mark where each ability is found.
2. **Step through it.** Starting with no abilities, list what is reachable; add each ability in the intended order and list what opens. At each stage, count the valid ways forward. One way forward at every stage is a linear game in an interconnected map; decide whether that is the intent.
3. **Measure the walk back**: for each ability, the distance or time from where it is found to the next place it opens, with the shortcuts open by then. Long walks back with nothing new on the way are the backtracking that the *Blasphemous* team tried to make optional.
4. **Place shortcuts and travel**: one-way doors, lifts, teleports, and their unlock points. Put a shortcut where an ability or boss leaves the player far from where they go next.
5. **Space checkpoints**: screens or seconds between save or respawn points, and from each checkpoint to the hardest challenge it serves. Write your own maximum and the reason for it.
6. **Check for traps and breaks**: can the player reach a place they cannot leave without an ability they lack? Can they skip a gate with movement tricks? Keep breaks that cannot trap anyone, and give expert testers time to look for them.
7. **Check orientation**: a hub or landmarks, a map screen, and how the player tells which blocked paths they can open now. Use `feedback-and-readability` for how a gate shows what it needs.
8. **Measure in play** (`telemetry-plan`): time between abilities, time spent on paths already walked, where players turn back, deaths and quits by area, and the order players actually take.

## Worked example: *Lumen Hollow*

Synthetic. *Lumen Hollow* has a Hub and four areas. Crossing a screen takes about 6 seconds. The Forest is open from the start; the Dash is at its far end, 10 screens in. The Dash opens the Mines, whose gate is in the Hub. The Double Jump is 12 screens into the Mines and opens the Spire, whose gate is 4 screens into the Forest. Swim is 8 screens into the Spire and opens the Lake, whose gate is in the Hub. The Mines have one checkpoint, at the entrance, and the Mines boss guards the Double Jump.

**Finding 1 (count).** At each stage exactly one new area opens: Forest, then Mines, then Spire, then Lake. The map is interconnected but the order is fixed. If the intent is choice, give the Forest or the Hub a second ability or area reachable without the Dash.

**Finding 2 (calculation).** The walks back: Dash to the Mines gate is 10 screens (60 s); Double Jump to the Spire gate is 12 + 4 = 16 screens (96 s); Swim to the Lake gate is 8 + 4 = 12 screens (72 s). That is 38 screens and almost 4 minutes on paths already walked. A one-way door from the Double Jump room to the Hub cuts the second walk to 5 screens (30 s).

**Finding 3 (calculation, then judgement).** The Mines boss is 12 screens from the only checkpoint, so each failed attempt costs about 72 seconds of walking back. *Blasphemous* kept checkpoints within seven screens; that was the team's choice for their game, not a rule. Decide whether a 72-second return suits this boss, and consider a checkpoint or shortcut nearer it.

## Sources (paraphrased, not quoted)

- Wes Fenlon, "How to design a great Metroidvania map", PC Gamer, August 3, 2017 ([article](https://pcgamer.com/how-to-design-a-great-metroidvania-map)). Read.
- Kaan Serin, "Hollow Knight devs highlight a big difference between their sequel and most Metroidvanias: 'The player's choice about where to go in Silksong is not dictated by what power-ups you currently have'", GamesRadar, November 22, 2025 ([article](https://www.gamesradar.com/games/action/hollow-knight-devs-highlight-a-big-difference-between-their-sequel-and-most-metroidvanias-the-players-choice-about-where-to-go-in-silksong-is-not-dictated-by-what-power-ups-you-currently-have)), quoting an ACMI interview not read here. Read.
- Jack Yarwood, "How *Blasphemous*' level design iterates on classic Metroidvanias", Game Developer, November 6, 2019 ([article](https://gamedeveloper.com/design/how-i-blasphemous-i-level-design-iterates-on-classic-metroidvanias)). Read.
- John Harris, "Q&A: Designing the gorgeous metroidvania *Ori and the Will of the Wisps*", Game Developer, May 18, 2020 ([article](https://www.gamedeveloper.com/design/q-a-designing-the-gorgeous-metroidvania-i-ori-and-the-will-of-the-wisps-i-)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
