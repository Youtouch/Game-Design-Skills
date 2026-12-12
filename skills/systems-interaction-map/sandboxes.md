# Physics and chemistry sandboxes

How to check a game whose challenges are meant to be solved many ways through general physical and elemental rules: structure the rules so the matrix stays small, keep exceptions out of the simulation, build challenges as situations rather than single-answer puzzles, and keep a challenge when the player can change the world. The general method (properties, matrix, chains, loops, forbidden outcomes) is in the [systems interaction map](SKILL.md); this file adds what the *Zelda* and *Teardown* teams reported about building such games. Unintended solutions in authored puzzles are in `puzzle-design`.

## What the sources support

Reports of developer talks and one interview. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Minotti 2017 (GamesBeat; read) | a report of Takuhiro Dohta's GDC 2017 talk on *Breath of the Wild* | a physics engine governs how objects move each other; a chemistry engine governs how they change each other's state; three rules as reported: elements (such as fire and water) can change the state of materials, elements can change each other, and materials cannot change each other; the logic is the game's own, not realistic, and players learn it (fanning a leaf to push a sail) | how the rules were tested |
| Fingas 2017 (Engadget; read) | a report of the same GDC talk (Fujibayashi, Takizawa and Dohta); no claim is attributed to a single speaker | "multiplicative" play, where physics and chemistry give many solutions; situations and goals instead of puzzles with one right answer; the concepts were tested first in a pseudo-2D prototype | team size or test data |
| Francis 2024 (Game Developer; read) | a report of the GDC 2024 talk by Dohta, physics lead Takahiro Takayama and sound lead Junya Osada on *Tears of the Kingdom* | moving objects animated by hand behaved as if they had infinite mass and broke under the physics, with gears and gates breaking regularly, so everything that moves was made physics-driven, which also let a puzzle be solved several ways; a joint added so a cooking pot would not spill was used by players for suspension, robot arms and aiming; material weights computed from shape felt too heavy and were tuned by feel; Dohta said such systems affect every area of development, such as naming player-made objects in the inventory | limits on what players can build, or exploit handling |
| Mejia 2024 (Shacknews; read) | a report of the same GDC 2024 panel | objects not driven by physics clashed with the freedom of the Ultrahand tool every day in development; after the switch, a gate held open by a block on a switch can also be held open by the player standing on it; the change removed rubber-banding problems | testing methods |
| Couture 2021 (Game Developer; read) | a Road to the IGF interview with Dennis Gustafsson, creator of *Teardown* | the destruction came first and the heist setting was fitted to it; destruction had to matter for play, not only look good; a six-month concept failed because full destruction gave the player too much freedom; restricting access or resources made the game less fun; the answer was a calm planning phase and a timed execution phase where the challenge is making shortcuts; with full destruction the only real obstacles are height, water and distance | that the timer structure suits other sandboxes |

## Procedure

1. **Split the rule set.** Sort causes into a few active elements and many passive materials, and decide which pairs interact. *Breath of the Wild*'s reported rule that materials do not change each other cuts the matrix from every pair of things to elements against materials plus elements against elements. Record the split and every exception to it.
2. **Keep one simulation for everything that moves.** List objects that move by script or animation rather than by the physics rules. Each one is a place where the player's tools stop working or break; *Tears of the Kingdom*'s team made all moving objects physics-driven for this reason. Keep a scripted mover only where players cannot reach it, and say so.
3. **Write challenges as situations.** For each challenge, state the goal and the state of the world, not a solution. List the solutions the team can find by tracing the matrix (step 4 of the [main procedure](SKILL.md)), and the cheapest one. A challenge with one solution is an authored puzzle; review it with `puzzle-design`.
4. **Find where the challenge comes from** once the player can change the world: time, distance, height, scarce materials, or a risk. Gustafsson found that limiting access or resources made *Teardown* less fun; decide which limit you use and test whether players feel it as a fair constraint or as a wall.
5. **Check player-made combinations.** For each joint, attachment or building rule, list combinations the team did not plan. Classify them as in the main procedure (keep, decide, fix). Expect unplanned uses, as with *Tears of the Kingdom*'s pot joint, and check the physics stays stable under them.
6. **Tune by feel against a real reference.** Computed values (mass from volume, drag) can feel wrong; adjust and record why, as the *Tears of the Kingdom* team did with board thickness and water resistance.
7. **Prototype the rules small.** Test the rule set in a reduced prototype before full content, as the *Breath of the Wild* team did in pseudo-2D. List what the prototype proved and what it could not.
8. **Playtest for the solutions players find** (`playtest-plan-and-report`): count distinct solutions per challenge across testers, and note challenges where everyone used the same one.

## Worked example: *Scrapwright*

Synthetic. A building sandbox has 4 elements (fire, water, wind, electricity) and 10 materials (wood, metal, rope, cloth, stone, ice, grass, oil, glass, rubber). A heist mode gives the player 60 seconds after the alarm to collect 4 targets; the shortest walking route takes 95 seconds. Doors and lifts are animated by script.

**Finding 1 (calculation).** Treating all 14 kinds as able to change each other gives 14 × 13 ÷ 2 = 91 pairs to decide. With the element and material split, the rules to decide are 4 × 10 = 40 element-on-material cells plus 4 × 3 ÷ 2 = 6 element pairs, 46 in all, about half.

**Finding 2 (calculation).** The route is 35 seconds over the limit. A shortcut through one wall saves 20 seconds and a ramp to the roof saves 18, so either alone fails and both together give 95 − 38 = 57 seconds, 3 under the limit. If the intended challenge is "make two shortcuts", this works; if it should allow different plans, add a third route so that at least two different pairs of shortcuts succeed.

**Finding 3 (judgement).** The scripted doors and lifts are where player builds will break or be ignored. Make them physics-driven, or keep them out of reach of player tools and say so in the rules the player sees.

**Finding 4 (judgement).** Count the solutions testers find per heist. If nearly all use the same two shortcuts, the level is an authored puzzle in disguise; that may be fine, but it is not the brief.

## Sources (paraphrased, not quoted)

- Mike Minotti, "The Legend of Zelda: Breath of the Wild makes chemistry just as important as physics", GamesBeat, March 3, 2017 ([article](https://gamesbeat.com/the-legend-of-zelda-breath-of-the-wild-makes-chemistry-just-as-important-as-physics/)). Read.
- Jon Fingas, "'Breath of the Wild' creators explain how they bucked tradition", Engadget, March 12, 2017 ([article](https://www.engadget.com/2017/03/12/breath-of-the-wild-gdc-talk/)). Read.
- Bryant Francis, "How Nintendo did the impossible with Tears of the Kingdom's physics system", Game Developer, April 3, 2024 ([article](https://gamedeveloper.com/programming/how-nintendo-did-the-impossible-with-tears-of-the-kingdom-s-physics-system)). Read.
- Ozzie Mejia, "How Breath of the Wild's cogs shaped The Legend of Zelda: Tears of the Kingdom", Shacknews, March 20, 2024 ([article](https://shacknews.com/article/139210/zelda-totk-gdc-2024-panel-recap)). Read.
- Joel Couture, "Combining bombastic heists with a fully destructible voxel world in Teardown", Game Developer, July 21, 2021 ([article](https://gamedeveloper.com/design/combining-bombastic-heists-with-a-fully-destructible-voxel-world-in-i-teardown-i-)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
