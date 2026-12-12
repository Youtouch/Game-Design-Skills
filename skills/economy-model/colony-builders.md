# Colony and city builders

How to check a settlement game: production chains that need workers and hauling, how much the player controls the inhabitants, how much the player has to watch, and how a session or run is paced. Chains are converters in the [economy model](SKILL.md) (steps 2 to 4 and 7); inhabitants' needs use the [survival needs](survival-needs.md) reference; event pacing by a director uses the [co-op and pacing](../encounter-design/coop-and-pacing.md) reference. This file adds what changes when the people doing the work are simulated.

## What the sources support

All are developer accounts from interviews. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Lane 2017 (PC Gamer, republished 2026; read) | interviews with Tarn Adams (*Dwarf Fortress*), Tynan Sylvester (Ludeon Studios, *RimWorld*) and Simon Roth (*Maia*) | the player shapes the settlement while inhabitants run on simulated needs; Adams calls the player the fort's official will, with dwarves able to disobey in extremes; *Maia*'s colonists have about 50 needs; Adams argues players watch named inhabitants closely; *RimWorld*'s storyteller watches the game state and triggers incidents along a pacing curve, easing off struggling players but still sending harsh raids; Sylvester names overwhelming players with complexity and micromanagement as the main risk, and treats player attention and learning as scarce, so mechanics should be optional, situational or introduced gradually; Roth calls showing players what colonists are doing *Maia*'s hardest problem, with animations for obvious states and colonists proposing actions for subtler ones | agent counts or performance limits; measured effects |
| Harris 2019 (Game Developer; read) | an interview with Martiño Figueroa, co-founder of Madruga Works, on *Dawn of Man* | autonomous villagers making their own decisions, with orders at different precisions, from an area-wide limit to one villager and one item; Figueroa argues that following individuals engages more than hidden spreadsheet maths, at the cost of building each interaction; eras as pacing: food that decays limits early population, storable grain lets it grow, and larger settlements draw raiders who advance on their own schedule | measured results |
| Couture 2023 (Game Developer; read) | an interview with Michał Ogłoziński (designer and programmer, Eremite Games) on *Against the Storm* | the town itself as the player's avatar; runs of about two hours, with seasons and events disturbing stability so runs end before they turn tedious; different species with different needs in each run; six planned routes to victory cut to three, one of which (exploration events) keeps a player from being stuck; an open problem of players taking the easiest part of every route instead of committing to one; a fictional ruler presented as two bars made the pressure feel far more engaging | the numbers behind any of these |

## Procedure

1. **Write each chain with rates**: buildings, inputs and outputs per minute, workers per building, and what the chain feeds (a need, a trade good, a build cost).
2. **Balance the chain**: from the demand at the end, work back to the number of each building. `buildings = demand per minute / output per building per minute`, rounded up.
3. **Add hauling.** For each link that a carrier walks, `carrier rate = load / round-trip time`, and `carriers = flow / carrier rate`. Distance and walking speed often matter more than building output; check the placement the player is likely to choose, not only the best one.
4. **Count people per need**: producers plus carriers for each chain, against the population. Write what share of the settlement works to keep itself alive, and how that share changes as it grows.
5. **Decide the control model**: what the player orders directly, what they set as a rule or limit, and what inhabitants decide. Write when inhabitants may refuse and how the player finds out why.
6. **Budget attention**: list what the player must watch or act on per minute at each stage, which mechanics are optional or arrive later, and how the game shows what inhabitants are doing and why (`feedback-and-readability`).
7. **Pace the session or run**: what disturbs a stable settlement (seasons, events, raids, eras), how often, and how a run ends. If a director sends events, use the co-op and pacing reference. Check every route to winning can be finished from a weak position, and that mixing routes is not always best unless you want it to be.
8. **Measure in play** (`telemetry-plan`): idle and hauling time per inhabitant, stock levels of each good over time, causes of death or unrest, and what players look at or pause on.

## Worked example: *Reedmere*

Synthetic. *Reedmere* is a village builder where carriers walk goods between buildings. Each villager eats one bread every 10 minutes, so 60 villagers need 6 bread a minute. A farm makes 4 wheat a minute with 2 workers. A mill turns wheat into flour one to one, up to 10 a minute, with 1 worker. A bakery turns 2 flour into 1 bread, up to 3 bread a minute, with 2 workers. Carriers hold 5 units, walk 1.5 m/s, and return empty; loading time is ignored and carrier counts are rounded up. The default layout puts the mill 200 m from the fields and 100 m from the bakeries.

**Finding 1 (calculation).** 6 bread a minute needs 2 bakeries (12 flour a minute), 2 mills (12 wheat a minute, 1.2 mills rounded up) and 3 farms: 6 + 2 + 4 = 12 workers.

**Finding 2 (calculation).** Fields to mill is 400 m there and back, 267 seconds, so one carrier moves 5 wheat every 4.4 minutes, about 1.1 a minute. 12 wheat a minute needs 11 carriers. Mill to bakery takes 133 seconds, 2.25 flour a minute per carrier, so 12 flour a minute needs 6. Bread takes 12 producers and 17 carriers: 29 of 60 villagers, before bread is carried to homes. Hauling, not baking, sets the cost.

**Finding 3 (calculation).** With the mill 40 m from the fields, a round trip takes 53 seconds and wheat needs 3 carriers instead of 11. Placement is worth 8 villagers here. Decide whether players should discover that, be shown it, or not face it (with carriers removed or faster).

**Finding 4 (judgement).** If half the village feeds itself, growth mostly adds more bread workers, and the player's attention goes to hauling routes. Whether that is the game you want is a design choice; Sylvester's point about scarce attention suggests checking it in early playtests.

## Sources (paraphrased, not quoted)

- Rick Lane, "The challenges of developing the colony sim, from Dungeon Keeper to Dwarf Fortress and beyond", PC Gamer, July 23, 2026 ([article](https://www.pcgamer.com/games/strategy/the-challenges-of-developing-the-colony-sim-from-dungeon-keeper-to-dwarf-fortress-and-beyond/)), first printed in PC Gamer UK issue 305, June 2017. Read.
- John Harris, "Behind Dawn of Man's style of 'ant colony' city-building", Game Developer, April 22, 2019 ([article](https://gamedeveloper.com/design/behind-i-dawn-of-man-i-s-style-of-ant-colony-city-building)). Read.
- Joel Couture, "How Against the Storm managed to mix city-building and roguelite play", Game Developer, February 28, 2023 ([article](https://www.gamedeveloper.com/road-to-igf-2023/how-against-the-storm-managed-to-mix-city-building-and-roguelite-play)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
