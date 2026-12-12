# Levels assembled from hand-made rooms

For generators that build levels from rooms or chunks that designers made by hand, as in *Spelunky*, *Dead Cells* and *Hades*: what stays fixed, how the guaranteed path is laid, how rooms are tagged and varied, and how enemies and pacing are budgeted. The purpose, guarantees, intent metrics and expressive range in [procedural-generation](SKILL.md) still apply; this reference expands its step 5. Room sizes and reach belong in `level-metrics-sheet`; how runs carry over in the [run-based reference](../progression-curve/run-based.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Bénard 2017 on *Dead Cells* (Game Developer; read, and the 2020 repost on the author's site) | Motion Twin's lead designer describing the game's generator | the island map, links between levels and key locations are hand-made and fixed for every seed; rooms are hand-made tiles tagged by entrances, exits, purpose (combat, treasure, merchant) and biome; each biome has a graph laid out entrance and exit first, then special rooms, then combat and exploration between, setting length, special-room count, how labyrinthine it is and the distance from entrance to nearest exit; the generator picks random tiles for each node until one fits; enemies are budgeted by combat-tile length (the example: one per five tiles, a dangerous enemy counting as ten) with per-type rules; loot comes last; purely generated levels felt illogical, and the hybrid kept variety with consistency | room counts per biome; a retry limit |
| Kazemi on *Spelunky*, parts 1 and 2 (the author's site, undated; read) | a walk-through of the original *Spelunky*'s generator with an interactive demo | a 4×4 grid of rooms; room types defined by guaranteed exits; a solution path laid first by a random walk (two in five sideways each way, one in five down, reversing at edges), with rooms on the path set to the types their moves need; rooms off the path have no guaranteed exits; aligned side rooms can become special structures (snake pits); each type has about 8 to 16 templates of 10×8 tiles; tiles can be fixed or chance-based (a 33% spike, a 50/50 block); 5×3 obstacle blocks with their own templates; random left-right mirroring; traps, enemies and treasure added after | how often players notice templates |
| Grayson 2020 on *Hades* (Kotaku; read) | posts by Supergiant designer Ed Gorinstein and writer-designer Greg Kasavin | each biome had its own design principles (in Tartarus, medium chambers almost always walled in, which helps players learn the Cast and adds wall-slam damage); smaller chambers come early in a biome and larger ones later as encounters grow; layout shaped enemy design, with each Asphodel enemy given its own way to cross lava; exploration through big rooms or hidden gold did not suit the game, so small discovery points were used; rooms recombine across runs | how rooms are chosen or rewards placed |

## Procedure

1. **Fix what must not change.** Decide which parts stay the same for every seed (world map, links between areas, key and lock order) and what each area is for, in a few design principles (*Dead Cells*; *Hades*). The generator varies what lies inside that frame.
2. **Lay the guaranteed path first.** Build the route from entrance to exit before anything else, by construction: a walk over a room grid whose rooms are typed by the exits they guarantee (*Spelunky*), or a graph with entrance, exit and special rooms placed first (*Dead Cells*). Then fill what is left. This is how the skill's step 2 guarantee "an exit exists" is enforced.
3. **Tag every room**: guaranteed exits, purpose, area, size, and anything placement needs (open floor for a large enemy). Count templates per tag. A tag with two templates repeats quickly; *Spelunky* keeps about 8 to 16 per room type.
4. **Layer variation inside rooms**: chance-based tiles, swappable obstacle blocks, mirroring (*Spelunky*). Each layer multiplies the combinations, but players notice layouts before tiles, so count variety at the level players perceive (skill step 7).
5. **Decide what side spaces are for.** Rooms off the path need no exits; use them for optional rewards, shortcuts or special structures, and say which (*Spelunky*'s snake pits).
6. **Populate by budget.** Set enemies by the length of combat space, weight dangerous types more, and write per-type rules: caps, spacing, the floor they need (*Dead Cells*). Place loot last, against what the level now holds.
7. **Shape pacing across the run**: room size and encounter weight growing through an area (*Hades*), quiet stretches between peaks. *Dead Cells* started from that idea, though Bénard says little of the original system remained.
8. **Handle failure and test the output.** Where the generator retries until a room fits, cap the retries and give a fallback (a known-good room, or regenerate the level). Then map expressive range across seeds (skill step 4) and reject or bias against outputs that break intent, such as paths far shorter than the area needs.

## Worked example: *Underkettle*

Synthetic. *Underkettle* is a 2D cave game. Each level is a 4×4 grid of rooms. The path starts in a random top-row room; each step it goes sideways with probability 4/5 (choosing left or right on the first sideways step and keeping that direction until it meets an edge, where it reverses and drops) and down with probability 1/5. Each room type has 12 templates with 2 obstacle slots of 6 variants each, mirrored at random. A run is 4 levels.

**Finding 1 (simulation).** Over 200,000 simulated levels, the path averages about 9.5 of the 16 rooms. About 3% of levels have a path of 5 rooms or fewer, and about 0.9% drop straight down in 4. Those levels are over almost at once. Either reject paths shorter than a set length after generation, or lower the drop chance in the first row (step 8).

**Finding 2 (calculation).** Each room type has 12 × 6 × 6 × 2 = 864 combinations, but players recognise the 12 templates. If about half the 38 path rooms in a run are of one type, each of its templates appears about 19 / 12 ≈ 1.6 times a run, about 16 times in 10 runs. Decide whether that familiarity is wanted, as rooms that recombine across runs let players learn hazards (*Hades*), or add templates where players report sameness.

**Finding 3 (calculation).** A level with 200 tiles of combat space at one enemy per 5 tiles has a budget of 40. If the hard brute counts as 10, three brutes leave room for 10 ordinary enemies. Cap brutes per level and require open floor for them (step 6), or the budget lets one level hold four brutes and nothing else.

**Finding 4 (judgement, to test).** Plot path length against enemy budget across seeds, look for piles of near-identical levels, and ask players to rank pairs of levels for variety and fairness (skill steps 4 and 7).

## Sources (paraphrased, not quoted)

- Sébastien Bénard, "Building the Level Design of a procedurally generated Metroidvania: a hybrid approach.", Game Developer, March 29, 2017 ([article](https://www.gamedeveloper.com/design/building-the-level-design-of-a-procedurally-generated-metroidvania-a-hybrid-approach-)). Read, with the repost "The Level Design of Dead Cells", Deepnight Games, February 15, 2020 ([repost](https://deepnight.net/tutorial/the-level-design-of-dead-cells-a-hybrid-approach/)).
- Darius Kazemi, "Spelunky Generator Lessons", parts 1 and 2, tinysubversions.com, undated ([part 1](https://tinysubversions.com/spelunkyGen/), [part 2](https://tinysubversions.com/spelunkyGen2/)). Read.
- Nathan Grayson, "*Hades*' Level Design Is Less Random Than It Seems", Kotaku, October 2, 2020 ([article](https://kotaku.com/hades-level-design-is-less-random-than-it-seems-1845254545)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
