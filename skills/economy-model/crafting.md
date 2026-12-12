# Crafting systems

How to check a crafting system: what it does in the core loop, how recipes reach the player, whether crafted items and their parts are priced consistently, and how much each station adds. Crafting is a converter in the [economy model](SKILL.md): check its loops with step 7 and its income with step 4. This file adds the design questions that the arithmetic does not answer.

## What the sources support

All are developer accounts. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Wawro 2015 (Game Developer; read) | a report of a GDC Europe talk by Matthew Steinke, senior gameplay designer at CD Projekt Red, on *The Witcher 3* | one value per item from what it does (protection, damage, healing), kept in spreadsheets and plotted against player level; location changes value (an herb is worth more where it does not grow); nearly every useful item could be crafted from things found in the world, so junk became upgrades; an item had to be worth what its dismantled parts were worth, or dismantling paid; pricing crafted items at their ingredients made them too cheap to buy, while pricing at their worth made craft-and-sell too profitable; merchants sell above value and buy below it, draining money; durability was a large money sink and hard to tune; weightless crafting materials solved over-encumbrance but confused players; change one thing at a time | the actual prices or rates (none given) |
| Coster 2015 (Game Developer blog; read) | the *Crashlands* developers' devlog | when a station unlocked all its recipes at once (one batch was 34), players were overwhelmed at the start and then rushed from station to station, skipping about 350 other recipes; the fix: stations start with a few key recipes and the rest are found in the world, mostly when breaking down resources, and many found recipes improve harvesting, so finding feeds building | playtest numbers for the fix |
| Kerr 2020 (Game Developer; read) | Aaron Biddlecom (technical designer) and Elijah O'Rear (gameplay programmer) at System Era on *Astroneer* | the mine, smelt, print loop felt flat after the first hour; added crafting stations had brought complexity without clear benefit; the disagreement turned out to be about how much there was to track, which can be too little as well as too much; the fix gave each existing station its own unique outputs instead of adding stations or deposits | measured results (none reported) |

## Procedure

1. **Place crafting in the core loop** (`core-loop-analysis`): what the player finds, what they make, and what making it lets them find next. Write which of these the crafting system is meant to drive, and check that stations, recipes and materials each have a job in it.
2. **Plan recipe access**: how many recipes are visible and makeable at each point, what unlocks the next ones (a station, a find, a level), and how many arrive at once. A large batch at once is a cost to weigh, not a reward by default.
3. **Price on one scale.** Give each item a value from what it does, by player level and by region. For each recipe, compare the crafted item's value with its ingredients' value, and each item's value with its dismantled parts.
4. **Close the loops** (step 7 of the [skill](SKILL.md)): buy ingredients, craft, sell; buy an item, dismantle, sell the parts; gather, craft, sell against selling raw. Include merchant prices on both sides. A profitable loop may be intended; write its rate per minute and compare it with the other income (step 4).
5. **Count what each station adds**: unique outputs, menus, travel. A station that only repeats what another does is extra tracking; give it its own outputs or merge it.
6. **Check carrying and finding**: where materials are kept, how much they weigh, whether a player can find a specific item when they need it.
7. **Measure in play** (`telemetry-plan`): recipes known against recipes made, time from unlocking a station to using it, items crafted then sold or dismantled, and money from crafting against other income.

## Worked example: *Fenhollow*

Synthetic. *Fenhollow* is a survival crafting game. Merchants buy at 0.6× an item's value and sell at 1.4×. A Fine Sword (value 120) is made from 3 iron bars (value 20 each) and 1 hide (value 10), so its ingredients are worth 70; dismantling it returns the same parts. Gathering and crafting one sword takes about 2 minutes. At hour 1 the Workbench unlocks 28 recipes at once; 6 can be made from materials in the first area. The Forge, at hour 3, makes 9 recipes, 7 of which the Workbench also makes.

**Finding 1 (calculation).** Buying the ingredients costs 1.4 × 70 = 98, and the sword sells for 0.6 × 120 = 72: a loss of 26, so buy-craft-sell does not pay. Buying a sword (168) and selling its parts (42) loses 126. The merchant spread closes both loops. But gathered materials sold raw bring 42, and crafted into a sword they bring 72: crafting adds 30 per sword over selling the materials raw, about 15 a minute. That is a faucet; compare it with quest income before deciding whether it is too much.

**Finding 2 (count).** 22 of the 28 Workbench recipes cannot be made yet, all shown at once in the first hour. *Crashlands*' developers saw a similar batch overwhelm players and then send them racing to the next station. **Lever:** start the Workbench with the 6 makeable recipes and place the rest as finds in later areas, each tied to the material it uses.

**Finding 3 (count, then judgement to test).** 7 of the Forge's 9 recipes repeat the Workbench, so for most of what it makes the Forge adds a menu and a trip without a new output. Log which station players use for each recipe; give the Forge outputs only it makes, as *Astroneer*'s fix did, or merge the two.

## Sources (paraphrased, not quoted)

- Alex Wawro, "How CD Projekt Red made crafting work with Witcher 3's dynamic economy", Game Developer, August 3, 2015 ([article](https://gamedeveloper.com/design/how-cd-projekt-red-made-crafting-work-with-i-witcher-3-i-s-dynamic-economy)). Read; the talk itself not watched.
- Samuel Coster, "How we unbroke our crafting system", Game Developer blog, January 15, 2015 ([post](https://gamedeveloper.com/design/how-we-unbroke-our-crafting-system)), reprinted from the *Crashlands* devlog. Read.
- Chris Kerr, "How System Era overcame creative paralysis to fix Astroneer's crafting system", Game Developer, August 4, 2020 ([article](https://gamedeveloper.com/design/how-system-era-overcame-creative-paralysis-to-fix-i-astroneer-s-i-crafting-system)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
