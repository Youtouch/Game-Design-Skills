# Inventory limits, bags and stashes

How to design what players can carry and keep: slots, weight, spatial grids, soft limits, stashes, and the trips and choices they cause. Treat an inventory limit as a cap on stock in the economy model (step 9 of [SKILL.md](SKILL.md)); this file adds where the cap bites, when its decisions happen, and how to measure it. How many items drop and how good they are is in `loot-table-design`; the layout of the inventory screen is in `ui-and-hud`.

## What the sources support

Two developers' accounts of their own inventory designs, statements by *Diablo IV* developers reported by the press, and two opinion pieces by developers. None compares designs with measured player data.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Mason 2022 (Game Developer; read) | Joel Mason, programmer, writer and co-designer of *Dredge*, on the game's grid inventory | the first prototype, where a catch only added "+1 Fish", was dull, so the inventory became part of the core loop; a 7 by 9 grid with blocked corners and cells reserved for engines, rods and lights, while cargo can go anywhere; choices between carrying equipment and carrying catch; damage takes up cells, so the grid is also the boat's health; upgrades add cells; shops refuse goods that do not fit; playtesters called packing well fun; the game never places items for the player, so pickups need time to arrange; quest items need dialogue for refusing them and can be damaged; problems with swapping, closing the screen while holding an item, players missing rotation, tooltips covering the grid; spatial inventories need calm pauses and would not suit constant danger | measured results |
| Dormans 2022 (Game Developer blog; read) | Joris Dormans on changing the inventory of *Unexplored 2* after launch | the original limit of 18 slots for bulky items, with small items unlimited, was meant to make players prepare in towns; players in playtests and in the first two weeks after launch found it frustrating, worst when a good find meant dropping something; big decisions came up in the middle of dungeons; adding 21 or 24 slots was rejected, since players fill any space; slots added by items such as backpacks raised awkward questions; the fix let players overfill into encumbrance slots, with small penalties in the dungeon and fatigue after the journey, which moved the decision to preparation and let skills and gear change the limit; players seemed to welcome it a week in; players ask for size when the need is a way to handle the limit | numbers on complaints or play |
| Wolens 2023 (PC Gamer; read) | Joseph Piepiora, associate game director of *Diablo IV*, in a post reported by GameSpot | the stash was limited by memory, not storage, because the game loaded a player's whole stash when another player came into view; one tab was added while performance work went on | the size of the cost; the post itself not read |
| Newman 2023 (PC Gamer; read) | Joe Shely, game director, and Brent Gibson, associate game director, on *Diablo IV* at BlizzCon | managing bag space is a constant chore in a loot-heavy action game; the expansion was to ease it, including moving collected item powers out of the bag into a separate collection; a loot filter looked simple but depended on planned item changes | how much the changes helped |
| Sztajer 2010 (Kotaku, republished from the author's blog; read) | Paul Sztajer, a developer and researcher, giving opinion with examples | an inventory holds two things with different pacing: what the player carries to use, and loot kept for its value; selling loot means trips back to town that break pacing, made worse in *Diablo* and *Diablo II* by respawning enemies; carry limits are chosen to control clutter and pacing, not realism; a slow, click-heavy selling screen makes this worse | data |
| Dandeneau 2020 (Game Developer blog; read) | a blogger's analysis of examples from several series | a designer can limit what players carry so they choose, or reward gathering everything; collecting works when items have a clear use, and junk turns it into a chore; limits are easier to accept when what is kept is worth it | evidence beyond the examples |

## Procedure

1. **Name what each store holds**: things carried to use (weapons, tools, consumables), loot kept for value, keys and quest items, collectibles, and long-term storage. Each needs its own answer; a limit meant for loot also squeezes the tools.
2. **Choose the form of the limit.** Slots, weight, a spatial grid, or none. Decide whether it is hard (cannot pick up) or soft (can overfill at a cost, as *Unexplored 2*'s encumbrance does). Decide how it grows, and check what happens when the item that grants space is lost or stacked.
3. **Put the decision where it belongs.** Write when players will have to choose what to keep: while preparing, at a pause, or in the middle of danger. Big choices in the middle of a dungeon were what *Unexplored 2* moved; a grid that needs time to pack needs calm moments to pack in.
4. **Count fill time and trips.** Items kept per minute against free space gives minutes until the bag is full; full bags per session times the length of each trip back gives the share of play spent emptying it. A larger bag only moves the moment; Dormans expected players to fill any space.
5. **Cut what need not be carried.** Turn value-only loot into currency on pickup, move keys and collectibles into their own record (as *Diablo IV* moved item powers), filter loot, and auto-sell junk. Keep the choice where it is interesting: which tools, which risks.
6. **Give the inventory more jobs only on purpose.** In *Dredge* the grid is storage, health, loadout, upgrade track, shop limit and puzzle. Each extra job makes the limit matter more; check that losing space to damage or upgrades never leaves the player unable to progress (the *Dredge* team had to make sure enough engines fit to reach the speeds needed before dangerous encounters).
7. **Design the handling.** Swapping, moving items between grids, rotation and how it is taught, what happens when the screen closes with an item held, tooltips that hide the grid, controller shortcuts, and what is placed automatically (*Dredge* places nothing).
8. **Check the technical budget, then measure.** Ask engineering what stored items cost in memory, saves and network traffic before promising a larger stash. Log full-bag events and where they happen, items dropped or left behind, time on inventory screens, trips to sell, and requests for space (`telemetry-plan`).

## Worked example: *Mirewood Delve*

Synthetic. An action role-playing game with 40-minute dungeon runs and a hard 24-slot bag. Potions and 8 keys always fill 8 slots. Enemies drop 3 items a minute: 70% are junk worth only gold, 30% gear. Players keep all junk to sell and half the gear. A trip to town and back takes 3 minutes. The shared town shows up to 20 other players, and each player has a 500-slot stash.

**Finding 1 (calculation).** Items kept per minute: 3 × 0.7 + 3 × 0.3 × 0.5 = 2.1 + 0.45 = 2.55. Free space is 24 − 8 = 16 slots, full after 16 / 2.55 ≈ 6.3 minutes, about 6 times a run. Six trips of 3 minutes are 18 of 40 minutes, 45% of the run.

**Finding 2 (calculation, then judgement).** If junk turns into gold on pickup, kept items fall to 0.45 a minute and the bag fills after 16 / 0.45 ≈ 36 minutes, at most once a run. Moving the 8 keys to a key ring gives 24 / 0.45 ≈ 53 minutes, longer than a run. Do both before adding slots; the choices left are about gear.

**Finding 3 (judgement).** The one full bag that remains comes late, deep in the dungeon. Let players overfill at a cost, such as a slower dodge until they leave, so the choice moves to the return, as *Unexplored 2* did.

**Finding 4 (calculation).** If the game loads each visible player's whole stash, as *Diablo IV* did, a full town loads 20 × 500 = 10,000 stored items. Load a stash only for its owner, or check the cost with engineering before offering more stash space.

## Sources (paraphrased, not quoted)

- Joel Mason, "Deep Dive: The surprising depth of spatial inventories in Dredge", Game Developer, March 2, 2022 ([article](https://www.gamedeveloper.com/design/deep-dive-the-surprising-depth-of-spatial-inventories-in-dredge)). Read.
- Joris Dormans, "Never Enough Space! Redesigning the inventory system for Unexplored 2", Game Developer blog, June 23, 2022 ([post](https://www.gamedeveloper.com/game-platforms/never-enough-space-redesigning-the-inventory-system-for-unexplored-2)). Read.
- Joshua Wolens, "Your Diablo 4 stash is tiny because a bigger one would fry your PC: 'This isn't a storage concern, it's a performance concern'", PC Gamer, July 25, 2023 ([article](https://pcgamer.com/your-diablo-4-stash-is-tiny-because-a-bigger-one-would-fry-your-pc-this-isnt-a-storage-concern-its-a-performance-concern)). Read; the original post not read.
- Heather Newman, "Why Diablo 4's loot filter isn't ready yet: 'Every perceivably simple decision has some kind of crazy cause and effect'", PC Gamer, November 8, 2023 ([article](https://pcgamer.com/why-diablo-4s-loot-filter-isnt-ready-yet-every-perceivably-simple-decision-has-some-kind-of-crazy-cause-and-effect)). Read.
- Paul Sztajer, "Mechanical Breakdown: The Inventory", Kotaku, August 13, 2010 ([article](https://kotaku.com/mechanical-breakdown-the-inventory-5612149)). Read.
- Jeremy Dandeneau, "Pack-Ratting in Video Games: Do Players Have to Have It All?", Game Developer blog, February 3, 2020 ([post](https://gamedeveloper.com/design/pack-ratting-in-video-games-do-players-have-to-have-it-all-)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
