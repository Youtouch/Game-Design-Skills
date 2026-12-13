---
name: enemy-design
description: Design or review an individual enemy or an enemy roster - the pressure each enemy adds, what it can perceive and remember, its behaviour states, each attack's tell, active and recovery phases with the player's counter and punish window, the mistakes it is designed to make, how it shows its intent, group attack rules and difficulty levers. Use when creating an enemy or boss, when players call enemies dumb, cheap or repetitive, or when a roster has overlapping or missing roles. Composing enemies into a fight is encounter-design.
---

# Enemy Design

An enemy is a behaviour the player learns to read and beat. This skill specifies one enemy, or a roster, in design terms: what it does, when, how the player can tell, and what the player can do about it. It does not design fights (`encounter-design` composes enemies, arenas and waves) or write AI code.

## Inputs

- Player toolkit and metrics: movement, attacks, defences (dodge, block, cover), damage output, effective HP (`game-feel`, `level-metrics-sheet`).
- The existing roster, if any, and the encounters it must serve.
- Pillars and the intended combat experience.
- Reports of how players describe current enemies, if any.

## Procedure

1. **Place it in the roster.** Write the pressure the enemy adds and the player skill it tests, using the roles in `encounter-design` (anchor, flanker, ranged, swarm, support, elite). Fill a roster matrix (below): a pressure no enemy applies is a gap; two enemies testing the same thing in the same way is an overlap.
2. **Define what it knows.** Senses (sight range and arc, hearing), memory (last known position and for how long), and whether it shares information with allies. An enemy that can be wrong about the player can be surprised, evaded and outsmarted; one that always knows cannot. For stealth (detection build-up, alert ladders, what the player is told, grace windows): [stealth.md](stealth.md).
3. **List its states and the visible change between them**, for example unaware, alerted, searching, engaging, retreating. For each, the trigger and the sign the player sees or hears. A state the player cannot tell apart from another does not exist for them.
4. **Specify each attack as a timeline.** Trigger (range, line of sight, cooldown); tell (what the player sees and hears, and for how long); active phase (when it can hit); recovery (when it cannot act). Then the player's counters and the punish window: how much damage the player can safely deal before the next threat. For frame counts, advantage and safety arithmetic, see [game-feel/combat-timing.md](../game-feel/combat-timing.md). For a boss (phases, distinct reads, openings, staging, retry cost): [bosses.md](bosses.md). Compute how many attack cycles it takes to defeat the enemy with safe damage only; very many cycles is a sponge, one may be trivial.
5. **Design its mistakes.** List the openings it gives on purpose (long recoveries, overcommitting to a charge, hitting allies, losing track of a hidden player) and the failures it must never show (walking into walls, getting stuck, ignoring a player in plain view). Isla's account of Halo's AI draws this line between mistakes that hand the player a chance and mistakes that break belief.
6. **Make intent legible.** Decide how it announces decisions (moving to flank, calling for help, retreating) and explains failures ("nowhere to go"), through animation, sound or dialogue lines. Orkin's account of F.E.A.R. reports that players read coordination into lines and movement that the code did not plan; treat that as a practitioner's observation, not a measured effect.
7. **Set group rules.** How many of this enemy may attack at once, and how it spaces itself among allies. A per-attack limit (an attack "token" an enemy must hold before attacking, as reported for DOOM 2016) separates crowd size from incoming damage. Specific caps per fight belong to `encounter-design` ([crowd combat](../encounter-design/crowd-combat.md)).
8. **Choose difficulty levers.** Which parameters change with difficulty (attackers at once, perception range, damage, aggression) and which stay fixed because the counter depends on them, such as tell length and its look and sound.
9. **Plan observations** (`playtest-plan-and-report`): when players get hit, did the hit come during or after a tell they could see? What do players say the enemy is doing, and is it what the design says?

## Output

1. Roster matrix: rows are enemies, columns are pressures (forces movement, punishes standing still, demands priority, demands reading a tell, area control, punishes hiding, ...), cells say how.
2. Behaviour sheet per enemy: role, senses and memory, states with signs, group rules, designed mistakes, banned failures, intent signals, difficulty levers.
3. Attack table: `attack | trigger | tell (look, sound, duration) | active | recovery | damage | player counter | punish window | cycles to defeat`.

Worked example: [example.md](example.md).

## Pitfalls

- Making an enemy harder by adding health, damage or accuracy when players called it dumb or repetitive. Those complaints are about legibility, mistakes or a single solved pattern.
- An enemy that always knows where the player is.
- A tell that differs between attacks only in a detail the player cannot see at combat distance.
- Shortening tells on higher difficulty, which removes the counter rather than testing it.
- Adding a new enemy that tests the same skill as an existing one in the same way.

## Sources (paraphrased, not quoted)

- Mathew Kumar, "In-Depth: Bungie on Eight Years of Halo AI", Game Developer, August 6, 2008 ([article](https://www.gamedeveloper.com/game-platforms/in-depth-bungie-on-eight-years-of-i-halo-i-ai)): report of Damian Isla's Develop 2008 talk; territories that make enemy reactions predictable, enemies with outdated knowledge of the player, mistakes that open a window versus mistakes that break belief. A conference report, not the talk itself.
- Jeff Orkin, "Three States and a Plan: The A.I. of F.E.A.R.", GDC 2006 ([paper](https://pages.cs.wisc.edu/~dyer/cs540/handouts/gdc2006_orkin_jeff_fear.pdf)): a planning architecture, simple squad behaviours, and dialogue used to make coordination visible and explain failures; the observation that much apparent intelligence comes from the player's interpretation.
- Tommy Thompson, "Cyber Demons: The AI of DOOM (2016)", Game Developer, August 6, 2018 ([article](https://www.gamedeveloper.com/design/cyber-demons-the-ai-of-doom-2016-)): commentary describing per-attack-type tokens that demons request before attacking, varying by difficulty. Secondary; it cites Loudy & Campbell's GDC 2018 talk, which was not watched for this pass.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
