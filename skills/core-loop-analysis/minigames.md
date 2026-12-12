# Minigames and side activities

How to plan and review the activities a larger game holds beside its main loops: a card game in a role-playing game, fishing, haggling, a photo game on a slow ride, a racing or rhythm challenge. This file adds what each activity is for, how it relates to the main game, what it pays, whether anyone is forced to play it, and what the slate costs. Side quests as a slate are in [side quests](../quest-design/side-quests.md); a card game's own rules are in `card-game-design`; where activities sit on an open-world map is in [open worlds](../level-beat-chart/open-worlds.md).

## What the sources support

Developer accounts, interviews and one blogger's analysis. None reports measured player behaviour.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| DellaFave 2014 (Game Developer, first published on Tuts+; read) | a blogger's analysis of role-playing game minigames | four kinds by how they relate to the main game: a separate game inside it, a test of the main game's own skills, a challenge the player must pass to go on, and one whose failure has consequences; an activity should fit the setting even when its mechanics differ; rewards from optional games inside the game should be small steps that can also be earned another way; force a player to try such a game at most once, and make one required only when it is also a skill used elsewhere, offers other ways through, or is needed to progress; a required challenge needs a first instance that teaches and enough clues to avoid trial and error; minigames are costly, often cut when a project runs late, and should be left out if they cannot be done well | how often any of this holds; the cost figures are the author's estimates by kind |
| Francis 2016 (Game Developer; read) | an interview with Damien Monnier and Rafał Jaki on *The Witcher 3*'s card game Gwent | a non-combat way to relax that also gives characters depth; opponents from major story characters to shopkeepers across the world; the game is both a quest reward and a reason for quests; players buy and win cards across the world; a working prototype was demanded within days; a confusing board layout gave way to clear lanes; a rule that let players steal from an opponent's hand was cut as unfair; staff from many roles built it | how players used it; difficulty tuning |
| Greenbaum 2018 (Twinfinite; read) | a report of Jaki's interview with GameSpot | early prototypes were not fun and the card game was nearly cut; simplifying it over a weekend saved it | it gives a different manager and deadline (two days) from Francis 2016 (three days); this file uses neither detail |
| Koepp 2024 (Prima Games; read) | an interview with Naoki Hamaguchi, director of *Final Fantasy VII Rebirth* | the total number of minigames was set early; filler was avoided and each was meant to be distinct; all are optional and can be started any time; the card game Queen's Blood was chosen because card games recur in the series, designed by a small group of card game enthusiasts on the team, prototyped on paper and in a simple program over about a year | difficulty; how many players played them |
| Sato 2024 (Automaton; read) | an interview with Ryosuke Horii, director, and a lead planner of *Like a Dragon: Infinite Wealth* | the photo game Sicko Snap was added because slow trolley rides had nothing to do; whether to make many small or a few large activities depends on setting, budget and staff; the island-building activity was kept small enough not to stall the main story; side content should reward without being too hard; costly content was made a one-time event while Sicko Snap reused existing motions and assets; side story counts were planned early by theme and adjusted | play data |
| Couture 2018 (Game Developer; read) | an interview with the developers of *Legrand Legacy* | activities chosen by what people in each region would plausibly do (fishing in a coastal city); a break from a long main story; lore and characters players can explore or skip; rare items and currency as rewards | cost or scope |
| Couture 2023 (Game Developer; read) | an interview with Jaeho Hwang, director of *Dave the Diver* | side activities meant to support the main diving and restaurant loop: special guests ask for particular ingredients, and serving them unlocks mechanics for the main loop; short timed goals against repetition; a prototype that mixed diving and restaurant management at once felt unfocused, and separate phases let players concentrate on each | anything beyond this one game |

## Procedure

1. **List every activity with its job**: a break from the main mood, a place or culture, a character, filling time that would otherwise be empty (a ride, a wait), a test of the main game's skills, or a route to a reward. An activity with no job but its reward is a chore; one that only repeats another game's minigame is filler.
2. **Classify how it relates to the main game** (DellaFave's four kinds) and mark whether it is required, required once, or optional.
3. **Check fit**: does it belong to the place and the people there, and to the game's pace? Note any activity that would fit any game.
4. **Trace what it pays into the main loops** (step 3 of the [skill](SKILL.md)). Compute what an hour of the activity earns against an hour of the main loop, and check whether any reward exists only there. An optional activity should not become the best way to progress, and should not hold a reward the main game depends on. An activity that feeds new options back into the main loop, as in *Dave the Diver*, ties the two together. For the economy itself, use `economy-model`.
5. **Make required activities fair to people who dislike them**: force at most one attempt where possible, make the first instance teach, give clues, and offer another way through. Compute the chance a first-time player passes; for accessibility options, use `accessibility-review`.
6. **Make each activity quick to read**: a clear layout, few rules, and no unfair rule a first-time player cannot see coming. If an activity mixes with the main loop at the same moment and feels unfocused, try separating them in time.
7. **Budget the slate**: set the number and size of activities early, estimate each one's cost, prefer activities that reuse existing systems and assets, make the costliest ones single events, and prototype each one cheaply first. Plan to cut the ones that cannot be polished rather than ship them rough.
8. **Playtest the slate** (`playtest-plan-and-report`, `telemetry-plan`): who tries each activity, who returns to it, whether it stalls the main story, whether its rewards change main-game balance, and where required ones block players. Do not claim an activity raised enjoyment or play time without a comparison.

## Worked example: *Cinder Road*

Synthetic. *Cinder Road* is a 30-hour action role-playing game: a caravan crosses an ash desert. The team has 60 person-weeks for side activities. Planned:

| Activity | Kind | Required? | Cost (person-weeks) |
|---|---|---|---|
| card game "Ashes", 40 opponents | game inside the game | optional | 20 + 0.5 per opponent = 40 |
| caravan haggling | challenge to pass | once, at a gate in chapter 2 | 8 |
| fishing at rivers | game inside the game | optional | 12 |
| wagon rides between towns, 20 rides of 90 s | not an activity | — | 0 |
| rhythm dance in the capital | game inside the game | optional | 20 |

The best weapon upgrade (+15% damage) is the prize of the card tournament and is not available any other way. Card matches pay 50 coins a win, can be replayed without limit, and last about 4 minutes; the main questing loop earns about 400 coins an hour. Haggling at the gate needs three won rounds in a row; a first-time player is assumed to win a round 60% of the time.

**Finding 1 (calculation).** The slate costs 40 + 8 + 12 + 0 + 20 = 84 person-weeks against 60, 24 over.

**Finding 2 (calculation, then judgement).** Card games earn 50 × 60 / 4 = 750 coins an hour against 400 from questing, so the optional activity is the best way to earn money, and the weapon upgrade makes it close to required for anyone who wants the strongest build. Pay coins only for the first win against each opponent: 40 × 50 = 2,000 coins in all, about 5 hours of questing. Move the weapon upgrade to a smithing quest and give the tournament a unique card back and a title instead.

**Finding 3 (calculation, then judgement).** Three wins in a row at 60% each: 0.6³ ≈ 0.22, so a first-timer needs about 4.6 attempts on average, at a gate everyone must pass. Change the gate to best two of three (0.648), make the first haggle in chapter 1 an easy tutorial merchant, and offer two other ways through: pay a 200-coin toll, or take the night road past the guards.

**Finding 4 (judgement).** Fishing at rivers fits few places in an ash desert and repeats a minigame players have met in many games; cut it. The wagon rides add 20 × 90 s = 30 minutes of nothing over the game. Add a sketching activity on the wagon that reuses the photo mode camera, about 4 person-weeks.

**Finding 5 (calculation, then judgement).** Two ways to fit the budget, both after cutting fishing and adding sketching:

| Option | Slate | Cost | Slack |
|---|---|---|---|
| A: cut the dance | cards (40 opponents), haggling, sketching | 40 + 8 + 4 = 52 | 8 |
| B: keep the dance, trim cards to 16 opponents | cards 20 + 8 = 28, haggling, sketching, dance | 28 + 8 + 4 + 20 = 60 | 0 |

Option A leaves time to polish and to absorb overruns, which matters because activities are often what gets cut late. Option B keeps more variety with no slack. Recommend A, unless the dance carries a story moment in the capital that nothing else covers.

## Sources (paraphrased, not quoted)

- Robert DellaFave, "Designing RPG Mini-Games (and Getting Them Right)", Game Developer, March 3, 2014, first published on Tuts+ ([article](https://www.gamedeveloper.com/design/designing-rpg-mini-games-and-getting-them-right-)). Read.
- Bryant Francis, "How The Witcher 3's card game within a game was brought to life", Game Developer, April 26, 2016 ([article](https://gamedeveloper.com/design/how-i-the-witcher-3-s-i-card-game-within-a-game-was-brought-to-life)). Read.
- Aaron Greenbaum, "Gwent: The Witcher 3 Mini-Game That Almost Wasn't", Twinfinite, July 3, 2018 ([article](https://twinfinite.net/2018/07/gwent-witcher-3-almost-wasnt/)). Read; reports an interview by GameSpot, which was not read.
- Meg Bethany Koepp, "Final Fantasy VII Rebirth Interview: Naoki Hamaguchi Talks Minigames, Queen's Blood and Heartbreak", Prima Games, February 29, 2024 ([article](https://primagames.com/featured/final-fantasy-vii-rebirth-interview-naoki-hamaguchi-talks-minigames-queens-blood-and-heartbreak)). Read.
- Koutaro Sato (Automaton), "Like a Dragon: Infinite Wealth's Sicko Snap was created to solve a very real problem during development", Automaton, September 6, 2024 ([article](https://automaton-media.com/en/interviews/like-a-dragon-infinite-wealths-sicko-snap-was-created-to-solve-a-very-real-problem-during-development/)). Read.
- Joel Couture, "Designing great minigames and sidequests for indie JRPG Legrand Legacy", Game Developer, March 14, 2018 ([article](https://gamedeveloper.com/design/designing-great-minigames-and-sidequests-for-indie-jrpg-i-legrand-legacy-i-)). Read.
- Joel Couture, "Into the depths of genre-bending restaurant and fishing sim Dave the Diver", Game Developer, August 24, 2023 ([article](https://gamedeveloper.com/design/dave-the-diver)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
