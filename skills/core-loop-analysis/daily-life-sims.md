# Farming and daily-life sims

How to check a game built on days: a farm, a village or an island where each day (in-game or real) brings small jobs, things that grow, and people to see. This file adds the daily time budget, what gives each day something new, how much of the day is chores, and what a real-time clock asks of the player. Timer check-ins and session length are in [sessions and timers](sessions-and-timers.md); goods and prices are stocks and flows in the [economy model](../economy-model/SKILL.md).

## What the sources support

Developer talks and interviews about *Harvest Moon* and *Animal Crossing*. None reports measured player outcomes or numbers on day length or crop value.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Nutt 2012 (Game Developer; read) | a report of Yasuhiro Wada's GDC 2012 talk on making the first *Harvest Moon* | the first cattle-raising concept risked being dull if every care action was calm, and too much work stressed the player; repeated villager interactions were dropped as too simple; farming was chosen as the core, and once the first sprout appeared Wada judged it worked, because players wanted to go back and see; cutting much of the content made the core clearer | any rule for how much work is too much |
| Sheffield 2006 (Game Developer; read) | a report of Katsuya Eguchi's GDC 2006 talk on *Animal Crossing: Wild World* | a game like this needs elements that bring players back every day: store stock that changes daily, closing hours, animals and fish that appear only at certain times, mail, fossils, design tools; nothing is compulsory and players go at their own pace; the clock lets players share moments and visit at different times of day; communication between players is the core, in a loop of wanting, getting, sharing and new wanting; dungeons, bosses, the story and the ending were removed early to focus on communication | how often players actually returned |
| Nutt 2013 (Game Developer; read) | an interview with Eguchi on *Animal Crossing: New Leaf* | the town goes on day after day with no ending; daily tasks should be "good stress" rather than real-world stress; watered flowers sparkle so players need not remember which they watered; villagers default to liking the player; money comes from work; the town reflects the player's values and is meant to be shown to friends | that these choices raised play time |
| McAloon 2020 (Game Developer; read) | a report of a Launcher interview with Aya Kyogoku, director of *Animal Crossing: New Horizons* | because the game follows the real clock, some players play late at night or early in the morning, and crafting gives them a way to play and get items then; the article (not a developer) notes that big changes in the series usually take a real day or two, and that crafting and terraforming allow instant change | how many players play at those hours |
| Sheridan 2020 (GamesRadar+; read) | a report of a Washington Post interview with Kyogoku and producer Hisashi Nogami | Nogami thinks playing without changing the console clock is the ideal way, for long-term play and sharing with friends and family; Kyogoku said seasonal events arriving by online update were not meant to stop clock changes | any effect of the update schedule on clock changes |

## Procedure

1. **Write the day.** In-game day length in real seconds (or, for a real-time clock, the hours the player is likely to play), and when each place opens and closes. Mark the stretch of each day when nothing but chores is available.
2. **List what is new each day**: stock, weather, visitors, requests, things that grew, mail. Eguchi treats these as what brings players back. A day with nothing new is a day the player can skip; decide whether that is intended.
3. **Write the chore budget.** Seconds of routine work (watering, feeding, collecting) per day, at the start and at the size players are expected to reach before the next labour-saving unlock. Compare it with the day length. Wada found too much work stressful; name the share of the day you intend chores to take.
4. **Check the reason to come back**: what grows, matures or changes overnight, and whether the player sees the change next day. Wada's first sprout is the model: work now, a visible result later.
5. **Compute value per plot per day** for each crop or animal: (sale price − cost) ÷ days to grow, and for crops that regrow, the days until the first sale repays the seed. Add the work per day each needs. Look for options that are better on every count, and options no one would pick.
6. **Check what is compulsory.** For each daily task, what happens if the player skips it for a day or a week? Eguchi's rule is that nothing is compulsory; a game can choose otherwise, but should choose on purpose. Check that the player can see which tasks are done without remembering (Eguchi's sparkling flowers).
7. **For a real-time clock**, check play at odd hours (what is open at 2 a.m.), how long the main changes take in real days, and what changing the console clock breaks. Decide what instant actions exist for players who cannot wait, as *New Horizons* did with crafting.
8. **Playtest across days** (`playtest-plan-and-report`): watch for the day when chores fill most of the time, and for the first day a tester logs off early because nothing is new.

## Worked example: *Hollowmere*

Synthetic. An in-game day lasts 600 real seconds; the shops close after 330 s. Watering takes 1.5 s per plot by hand; the first sprinkler unlocks on day 28. New players plant 15 plots on day 1; testers who invest their profits reach about 200 plots by day 20. Turnips cost 20, grow in 4 days and sell for 60, and must be replanted. Berry bushes cost 100, give their first berries on day 10 and then every 3 days, and sell for 40 a harvest. A season is 28 days.

**Finding 1 (calculation).** On day 1, watering 15 plots takes 22.5 s, about 4% of the day. At 200 plots it takes 300 s, half the day, for the eight days before the sprinkler. Players who did best with money spend the most time on chores.

**Finding 2 (calculation).** Turnips: 7 crops in 28 days, (60 − 20) × 7 = 280, or 10 per plot per day, with replanting every 4 days. Berries planted on day 1: harvests on days 10, 13, 16, 19, 22, 25 and 28, 7 × 40 − 100 = 180, or about 6.4 per plot per day; the bush repays its cost at the third harvest, on day 16. Berries earn less but need no replanting.

**Finding 3 (calculation, then judgement).** After the shops close at 330 s, 270 s of each day hold only chores. With 200 plots the whole evening is watering. Give the evening its own activities, as *New Horizons* gave crafting to night players, or bring the sprinkler forward.

**Finding 4 (judgement).** If berries are meant as the premium crop, they lose to turnips on money; that is fine only if saving work is the intended pull. Decide which, then tune.

## Sources (paraphrased, not quoted)

- Christian Nutt, "GDC 2012: How Harvest Moon almost didn't happen", Game Developer, March 8, 2012 ([article](https://www.gamedeveloper.com/business/gdc-2012-how-i-harvest-moon-i-almost-didn-t-happen)). Read.
- Brandon Sheffield, "GDC: Is That a Franchise in Your Pocket? An Animal Crossing: Wild World Case Study", Game Developer, March 31, 2006 ([article](https://www.gamedeveloper.com/design/gdc-is-that-a-franchise-in-your-pocket-an-i-animal-crossing-wild-world-i-case-study)). Read.
- Christian Nutt, "An Inviting Mini-World: How Nintendo Made Animal Crossing", Game Developer, June 20, 2013 ([article](https://gamedeveloper.com/design/an-inviting-mini-world-how-nintendo-made-i-animal-crossing-i-)). Read.
- Alissa McAloon, "Why Nintendo's new Animal Crossing features allow instant change in the real-time game", Game Developer, March 24, 2020 ([article](https://gamedeveloper.com/design/why-nintendo-s-new-i-animal-crossing-i-features-allow-instant-change-in-the-real-time-game)). Read.
- Connor Sheridan, "Animal Crossing: New Horizons developers think playing without time travel is the best in the long run", GamesRadar+, March 24, 2020 ([article](https://www.gamesradar.com/au/animal-crossing-new-horizons-developers-think-playing-without-time-travels-best-in-the-long-run/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
