# Simplified control schemes

How to design and check a second, simpler way to perform the same actions (one button instead of a motion input, assisted attacks), alongside the standard controls, so new players can compete without making either scheme the obvious choice. Written from fighting games, where the sources are; the arithmetic applies to any game with two input schemes in the same match. Attack frames and cancels are in [combat timing](combat-timing.md); remapping, hold-to-toggle and other input options for players with disabilities are in `accessibility-review`.

## What the sources support

Interviews and one developer statement. None reports usage data or win rates by scheme.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Thang 2020 (Unreal Engine developer interview; read) | an interview with Cygames and Arc System Works staff on *Granblue Fantasy: Versus* | inputs were split into two types from the start; lead planner Kazutoshi Sekine said the team tried to keep the technical input from being too advantageous and put reading the opponent ahead of technical execution; the article says single-button specials came at the cost of longer cooldowns; creative director Tetsuya Fukuhara said staff found the two most common problems were that commands were too hard and that they could not block, and that people avoid fighting games because they do not want to lose; a story mode used boss fights to teach guarding and jumping | how the cooldown gap played out |
| Romano 2023 (Gematsu; read) | Fukuhara's statement on *Granblue Fantasy Versus: Rising*, first posted on the game's official account | simple and technical inputs were changed to give identical results, removing the earlier disadvantage; reasons given: accurate inputs are a large barrier to newcomers, unifying them slows the growth of complexity as the roster grows, and inputs can misfire under pressure; the most common reaction asked for some disadvantage to stay; technical inputs can be turned off in settings; Fukuhara expected veterans to keep using technical inputs | that the change was right; how players responded in data |
| Shea 2022 (Game Informer; read) | a visit to Capcom with director Takayuki Nakayama and producer Shuhei Matsumoto on *Street Fighter 6* | Modern controls need fewer buttons and inputs, and Capcom worked to balance Modern against Classic so both are competitive; Nakayama thought top competitive players might use Modern; a third scheme, Dynamic, has the game choose the attack from the situation when a button is pressed, and is limited to local play; Nakayama wanted pressing buttons at random to still make a difference | the size of any trade-off |
| Weber 2022 (GamesRadar+; read) | an interview with Nakayama and chief producer Kazuhiro Tsuchiya | Nakayama wanted to lower the bar a little for players new to fighting games; Tsuchiya described a stigma that fighting games are for hardcore players and the challenge of serving long-time fans and newcomers at once | any detail of how Modern was balanced |

## Procedure

1. **List what each scheme can do.** For every action, how it is performed in each scheme, and anything one scheme cannot do at all. A scheme that loses actions loses options, not only speed.
2. **Choose the trade-off on purpose**: none (identical results), less damage, a cooldown, fewer moves, or limited to some modes. The *Granblue* team used cooldowns, then removed every disadvantage in the sequel; *Street Fighter 6* limits its most automatic scheme to local play. Write down which you chose and why.
3. **Compute what the trade-off costs in a match**: damage per typical combo, combos to win a round, uses of a cooldown move per exchange. A penalty that never changes the number of hits to win may not matter; a cooldown that cuts a key move's use by two-thirds may decide matches.
4. **Check what the technical scheme still gives**, if results are identical: finer choice of move, no cooldown, fewer misfires. If nothing, veterans have no reason to keep it beyond habit, which may be fine.
5. **Check misfires.** Motion inputs and assisted buttons can both produce the wrong move under pressure. Note where each scheme misfires and offer a way to turn off what players do not use, as *Rising* does for technical inputs.
6. **Decide where each scheme is allowed**: ranked, tournaments, local play only. State it to players, so the simple scheme is not read as an easy mode they will be judged for.
7. **Teach the rest of the game too.** Fukuhara's staff could not block, not only perform moves. List what a new player still has to learn after inputs (blocking, reading the opponent), and how the game teaches it.
8. **Test both schemes against each other** (`playtest-plan-and-report`, `telemetry-plan`): track scheme use and win rate by skill band, and ask players which scheme they think is stronger and why.

## Worked example: *Brasskite*

Synthetic. A fighting game with 1,000 health per round. Technical controls use motion inputs; Simple controls use one special button and a direction. A typical combo ends in a special move: 180 from normal hits plus 120 from the special, 300 in all. Simple specials do 20% less damage. A key anti-air special recovers in 1.5 seconds on Technical and has a 6-second cooldown on Simple.

**Finding 1 (calculation).** Simple combos do 180 + 96 = 276. Combos to win a round: 1,000 ÷ 300 = 3.3, so 4, and 1,000 ÷ 276 = 3.6, still 4. The damage penalty rarely changes how many combos win a round; it matters only when a round ends on a close margin.

**Finding 2 (calculation).** In a 10-second exchange the Technical player can use the anti-air up to 7 times (at 0, 1.5, 3 and so on up to 9 seconds), the Simple player twice (at 0 and 6 seconds), about 70% fewer. Against a player who jumps a lot, the cooldown, not the damage, is the real trade-off.

**Finding 3 (judgement).** Decide which gap is intended. If Simple is meant to compete at all levels, the cooldown is the thing to tune; the damage penalty can go or stay with little effect.

**Finding 4 (judgement).** Track win rate by scheme and skill band before and after any change, and say in the game where Simple is allowed, so it is not read as an easy mode.

## Sources (paraphrased, not quoted)

- Jimmy Thang, "Inventive combat in 'Granblue Fantasy: Versus' combines accessibility with new layers of depth", Unreal Engine developer interviews, June 8, 2020 ([article](https://www.unrealengine.com/en-US/developer-interviews/inventive-combat-in-granblue-fantasy-versus-combines-accessibility-with-new-layers-of-depth)). Read.
- Sal Romano, "Granblue Fantasy Versus: Rising creative director addresses simple input system changes", Gematsu, July 26, 2023 ([article](https://gematsu.com/2023/07/granblue-fantasy-versus-rising-creative-director-addresses-simple-input-system-changes)). Read.
- Brian Shea, "Street Fighter 6: Exclusive First Look At New Dynamic Control Scheme Meant To Help Button Mashers Excel", Game Informer, November 8, 2022 ([article](https://www.gameinformer.com/exclusive/2022/11/08/street-fighter-6-exclusive-first-look-at-new-dynamic-control-scheme-meant-to)). Read.
- Rachel Weber, "Street Fighter 6's biggest changes explained by game director Takayuki Nakayama", GamesRadar+, updated July 20, 2022 ([article](https://gamesradar.com/street-fighter-6s-biggest-changes-explained-by-game-director-takayuki-nakayama)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
