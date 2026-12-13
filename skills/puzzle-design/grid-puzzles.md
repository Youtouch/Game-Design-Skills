# Block-pushing and grid puzzles

Reference for puzzles played in turns on a grid, where the player moves pieces by fixed rules, as in *Sokoban*, *A Good Snowman Is Hard to Build*, *A Monster's Expedition* and *Baba Is You*: building a level around one interaction, keeping the number of pieces and rules small, hunting unintended solutions, estimating difficulty from measures that track how long people take, ordering levels, and undo. It extends steps 2, 3 and 4 of [puzzle-design](SKILL.md). Puzzles solved by reasoning about hidden facts are in [deduction](deduction.md); generators in general are in `procedural-generation`.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Jarušek and Pelánek 2010 (Masaryk University technical report; read) | about 294 people solving 35 *Sokoban* levels of similar size, all with four boxes, in a web portal: 2,071 solutions, median solving time as difficulty | median times ran from about 1 minute to almost 1 hour, over a 10-fold spread among similar-looking levels; state-space size did not predict difficulty; shortest solution length did moderately; moves that push boxes away from goals ("counterintuitive moves") and measures of how far the level splits into separate sub-problems predicted it best (rank correlation up to 0.82), as did a simple model of human search | other puzzle types or larger levels; the authors name the uncontrolled online setting, the 35 levels and a model tuned on the same data |
| Taylor and Parberry 2011 (University of North Texas technical report; read) | a *Sokoban* generator | searching backwards from the solved state, so every level found is solvable; rating candidates by "box lines" (pushes of one box in one direction counted once) rather than moves or pushes, which the authors found tedious rather than hard; run time grows fast with box count (about six boxes at most) | that its levels are good or hard for people: the report has no player evaluation and leaves box lines against box changes open |
| Couture 2021 (*Game Developer*; read) | the *A Monster's Expedition* team (Alan Hazelden, Ben Davis, Syrenne McNulty and others) | each puzzle starts from one intended interaction, then a rough draft is tested and unintended solutions blocked, which Hazelden calls whack-a-mole because a fix can make a level unsolvable; some bypasses were good enough to become puzzles; an open world so a stuck player can go elsewhere; the camera must keep each grid readable; one puzzle could take minutes or years to iterate, and of a dozen versions of an idea one or two shipped | measured results |
| Harris 2019 (*Game Developer*; read) | Arvi Teikari on *Baba Is You* | a new word gets its obvious levels first, later ones come from surprising interactions, each tested by building a level that needs it; levels cut when the intended interaction could not be made unavoidable or needed too many rules; more rules active at the start overwhelms players; tester bypasses became variant levels; hard levels in an area marked Extra, some moved after release | measured results |
| Dealessandri 2019 (*MCV/Develop*; read) | Teikari on *Baba Is You* | nearly every level had at least one unintended solution, reworked so alternatives still show the level's twist; as a solo developer Teikari became blind to difficulty, so levels thought easy proved very hard, and the ramp could have been slower; beta testers tuned difficulty | how difficulty was measured |
| Ww 2014 (*Game Developer* blog; read) | Hazelden and Davis on *A Good Snowman Is Hard to Build* | the mechanics prototyped in PuzzleScript before any code, to test whether they could carry interesting puzzles, and kept as the level editor; most early puzzles built in a few days once the prototype worked; many levels optional | measured results |
| Goodwin 2018 (Electron Dance; read) | a critic's essay on large puzzle levels, with readers' comments | larger grids allow situations small ones cannot, but very large levels lead players to brute force and abandon; move count measures complexity better than board size; large levels work when they split into sub-problems; commenters ask for undoable restart, clear undo and saved states when setup is long | anything beyond one critic's and some readers' views |

The one study is of one puzzle type at one size. The rest are developer accounts and one critic's essay.

## Procedure

1. **Build each level around one interaction.** Name the interaction the level exists to show, draft the smallest level that needs it, and test it (Couture; Harris). If the interaction cannot be made unavoidable, cut or rethink the level (Harris).
2. **Keep pieces and active rules few.** Count the pieces and the rules in force at the start. More rules active at once overwhelms players (Harris), and very large levels push players to brute force (Goodwin). Difficulty should come from the reasoning, not the size. Where a level must be large, make it split into sub-problems.
3. **Prototype the rules before building content.** Use a quick tool to learn whether the mechanics support interesting puzzles before writing the game (Ww). Expect a mechanic added late to bring new interactions and edge cases.
4. **Hunt unintended solutions and re-check after every fix.** Use testers and, where the state space allows, a solver. Block bypasses that skip the level's point, re-prove solvability after each fix (Couture), and keep good bypasses as variant levels (Harris; Dealessandri). This is the skill's steps 2 and 3 applied level by level.
5. **Estimate difficulty with measures that track solving time.** Don't rank levels by board size or state-space size, which did not predict human time in *Sokoban*. Count moves that work against the obvious goal and how far the level splits into separate parts, and measure solution length (Jarušek and Pelánek). A generator can search backwards from the goal to guarantee solvability and rate by box lines (Taylor and Parberry), but treat that rating as untested on players.
6. **Order levels by tester times, not the designer's sense.** The designer becomes blind to difficulty (Dealessandri), and similar-looking levels can differ tenfold (Jarušek and Pelánek). Log median solve time and quit rate per level, and reorder.
7. **Give stuck players somewhere else to go.** Mark the hardest levels optional and keep the required path short (Harris), or let players leave a level for another (Couture). Hints are in the skill's step 8.
8. **Make experiments cheap.** Offer undo, make restart itself undoable, and show clearly what undo changed; where a level needs a long setup before each test, consider saved states (Goodwin's commenters). Weigh this against how much trial and error the skill's step 4 allows.

## Worked example: *Cairnfold*

Synthetic. A box-pushing game with 30 levels in three areas of 10. Every level in area 1 is required. Testers' median solve times for levels 6 to 10 are 3, 4, 31, 6 and 9 minutes; the designer rated level 8 as easy. All figures are assumptions.

**Finding 1 (calculation, then judgement).** Level 8 takes 31 minutes against level 6's 3, about 10 times as long, though it has a smaller board and fewer boxes than level 10. Its solution needs three pushes away from the goals, where the levels around it need none or one. Move level 8 into area 2 or mark it optional, and check other levels for pushes away from the goals before ordering by size.

**Finding 2 (calculation, then judgement).** If each required level is finished by 90% of the players who try it, and the levels are independent, 0.9¹⁰ ≈ 35% of players reach area 2. With 7 required levels and 3 optional, 0.9⁷ ≈ 48% do. Making the three hardest levels optional keeps them for players who want them without blocking the rest.

**Finding 3 (judgement).** A tester finished level 17 by pushing a box the long way round, skipping the trick the level exists for. Add a wall to block that route, run the solver again in case the wall broke the intended solution, and keep the bypass as its own variant level.

**Finding 4 (calculation, then judgement).** Level 22 takes 40 moves of setup before the key decision. With restart only, five failed attempts cost 5 × 40 = 200 moves of repeated setup; with undo back to the decision, about 6 moves each, 30 in all. Add undo and make restart undoable, so a failed idea costs thinking rather than repeating moves.

## Sources (paraphrased, not quoted)

- Petr Jarušek and Radek Pelánek, "Human Problem Solving: Sokoban Case Study", FI MU Report Series FIMU-RS-2010-01, Masaryk University, April 2010 ([PDF](https://www.fi.muni.cz/adaptivelearning/documents/sokoban.pdf)).
- Joshua Taylor and Ian Parberry, "Procedural Generation of Sokoban Levels", Technical Report LARC-2011-01, Laboratory for Recreational Computing, University of North Texas, 2011 ([PDF](https://ianparberry.com/techreports/LARC-2011-01.pdf)).
- Joel Couture, "The relaxing, open-world puzzle design of *A Monster's Expedition*", *Game Developer*, July 8, 2021 ([article](https://www.gamedeveloper.com/game-platforms/the-relaxing-open-world-puzzle-design-of-i-a-monster-s-expedition-i-)).
- John Harris, "Designing *Baba is You*'s delightfully innovative rule-writing system", *Game Developer*, May 8, 2019 ([article](https://www.gamedeveloper.com/design/designing-i-baba-is-you-i-s-delightfully-innovative-rule-writing-system)).
- Marie Dealessandri, "When We Made… Baba is You", *MCV/Develop*, August 8, 2019 ([article](https://mcvuk.com/development-news/when-we-made-baba-is-you/)).
- Tim Ww (as the byline reads), "Q&A: A Good Snowman Is Hard To Build", *Game Developer* blog, May 7, 2014 ([post](https://gamedeveloper.com/design/q-a-a-good-snowman-is-hard-to-build)).
- Joel Goodwin, "Agoraphobia", Electron Dance, April 8, 2018 ([essay](https://www.electrondance.com/?p=12655)).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
