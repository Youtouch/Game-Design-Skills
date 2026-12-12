# Factory and automation games

How to check a game where the player builds machines that turn resources into products automatically: how many machines a target rate needs, what recipes with more than one output do to a line, how far and how fast goods can be moved, and how quickly a new player reaches automation. Recipes are converters in the [economy model](SKILL.md) (steps 2, 3 and 7); settlements that rely on workers and hauling are in [colony builders](colony-builders.md); hand crafting is in [crafting](crafting.md).

## What the sources support

Developer blog posts and one interview. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Rseding and V453000 2019 (Factorio Friday Facts #305; read) | Wube Software's notes on changing *Factorio*'s oil processing | oil gave new players many new things to learn at once, and the rule that every product of a refinery must be used or stored was confusing; byproducts with few uses were a problem; players could research a whole tier before building a refinery, meeting many new items at once; the first oil recipe was changed to make only one product, so that a working refinery could be proved before the harder multi-product recipe; players commonly kept the basic recipe instead of the advanced one, and the advanced recipe was then given more of one product; a robot technology that sat in one tier but needed items from the next was moved, as it had been a confusing trap | measured effects of the changes |
| V453000, Abregado and Twinsen 2018 (Factorio Friday Facts #241; read) | Wube's review of the tutorial, drawing in part on Abregado's experience teaching new players | the tutorial took about 30 to 45 minutes to reach automation, and the first mission felt like hand mining and crafting; a task with no clear purpose was done only because it was asked for; tight constraints taught players to solve the tutorial rather than the concepts; information was scattered; the plan was to bring in machines and power early, give goals through research, and teach by experiment | tester counts |
| kovarex 2016 (Factorio Friday Facts #160; read) | a full single-player game by kovarex of Wube Software, about 46 hours, by a player who had finished the game several times | the playthrough produced concrete changes, such as larger stacks of belts and walls that ran short in late building, smaller machines to walk between, and shorter crafting times; kovarex judged that adding much more content would make the game too big for newcomers | anything beyond one experienced player's run |
| Twinsen and others 2019 (Factorio Friday Facts #309; read) | developers' personal opinions; the post says none will be added to the game | that inserters should have constant throughput; that robots are too strong because they pick up and drop items instantly; that in playtests almost every person connected the steam engine to the boiler's water output instead of its steam output | that any of these were adopted |
| Unreal Engine 2019 (developer interview, no author named; read) | an interview with Jace Varlet, programmer and community manager at Coffee Stain Studios, on *Satisfactory* | a vehicle recording its route is far cheaper to build than a very long conveyor to distant resources; onboarding should start simple and grow more complex one step at a time; making the conveyor behave correctly was one of the hardest programming problems | production chain balance |

## Procedure

1. **Write every recipe** with inputs, outputs, crafting time and the machines that make it. Note recipes with more than one output.
2. **Compute machines per target rate.** Machines needed = target output per second × crafting time ÷ (output per craft × machine speed). Work back from the final product through every intermediate. Round up, and note how much each line idles after rounding.
3. **Check every recipe with more than one output.** For each product, where is it used, and at what point in the game? A product with no use yet will fill its storage and stop the machine. Give it an early use, a way to dispose of it, or keep multi-output recipes until the player can handle them.
4. **Check transport limits**: items per second a belt, pipe or vehicle can carry, against the rate each line needs, and the cost of building it over the distance.
5. **Compare alternative recipes** for the same product: output per input, machines, space and complexity. If players keep using the simpler option, compare what each actually gives.
6. **Count what each research step brings in**: new items, recipes and machines. Look for a step that brings in many at once, and for technologies placed in a tier that need items from a later one.
7. **Time the first automation**: how long from the start until a machine makes something without the player's hands, and what the player does before that.
8. **Playtest a full game** (`playtest-plan-and-report`): watch new players for confusion in the first hour, and play to the end yourself to find late shortages and tedium.

## Worked example: *Cogspire*

Synthetic. The first research goal needs 2 circuit boards per second. A circuit takes 1 plate and 3 wires and 0.5 s; wire takes 1 copper and 0.5 s and makes 2. Assemblers run at speed 1. A belt carries 15 items per second. The next tier adds a refinery: each 5 s craft turns crude into 3 fuel gas and 1 tar. Fuel gas powers the base; tar is used only by a recipe two tiers later. Four refineries share a tar tank that holds 2,000. Testers in the first session hand-craft for 25 minutes before the first assembler.

**Finding 1 (calculation).** Circuits: 2 × 0.5 ÷ 1 = 1 assembler. Wire: 6 per second × 0.5 ÷ 2 = 1.5, so 2 assemblers, idle a quarter of the time. The line needs 2 plates and 3 copper per second, 5 items in all: one belt carries the inputs easily.

**Finding 2 (calculation).** Four refineries make 4 × 1 ÷ 5 = 0.8 tar per second. The tank fills in 2,000 ÷ 0.8 = 2,500 s, about 42 minutes, and then the refineries stop, which stops the fuel gas that powers the base. The failure appears long after the player built the line, with no obvious cause.

**Finding 3 (judgement).** Give tar a use in the same tier, add a way to burn it, or start the tier with a fuel recipe that makes only fuel gas, as *Factorio*'s team did with its first oil recipe, and bring in tar with the later recipe.

**Finding 4 (judgement).** Twenty-five minutes of hand crafting before the first assembler is close to the *Factorio* tutorial's 30 to 45 minutes that its team set out to shorten. Bring the first assembler and power earlier, and give the first goal through research.

## Sources (paraphrased, not quoted)

- Rseding and V453000, "Friday Facts #305 - The Oil Changes", Factorio blog, July 26, 2019 ([post](https://www.factorio.com/blog/post/fff-305)). Read.
- V453000, Abregado and Twinsen, "Friday Facts #241 - New player experience", Factorio blog, May 4, 2018 ([post](https://factorio.com/blog/post/fff-241)). Read.
- kovarex, "Friday Facts #160 - Playtesting", Factorio blog, October 14, 2016 ([post](https://cf-www.factorio.com/blog/post/fff-160)). Read.
- Twinsen, wheybags, TOGoS, posila and Rseding, "Friday Facts #309 - Controversial opinions", Factorio blog, August 23, 2019 ([post](https://cf-www.factorio.com/blog/post/fff-309)). Read.
- "How Satisfactory is combining crafting, gunplay, and vehicles into one ambitious building simulator", Unreal Engine developer interviews, March 22, 2019 ([article](https://www.unrealengine.com/developer-interviews/how-satisfactory-is-combining-crafting-gunplay-and-vehicles-into-one-ambitious-building-simulator)). Read; no author named on the page.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
