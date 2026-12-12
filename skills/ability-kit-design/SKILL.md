---
name: ability-kit-design
description: Design or review the set of abilities that belongs to one player character, class, hero, faction or loadout - its identity and job, how it wins and the weakness it is meant to have, each ability's cost, tell and counterplay, how the abilities combine, what it adds to the roster, its skill floor and ceiling, and how its strength will be judged. Use when creating a hero or class, when a character feels unfair, useless or samey, when one pick dominates or is never chosen, or when a kit has abilities nobody uses. Enemy behaviour is enemy-design; stat tables alone are balance-table-check.
---

# Ability Kit Design

A kit is the bundle of actions a player gets by picking a character, class, faction, deck or loadout. A good kit has a clear job, a way to win, a weakness the opponent can find, and abilities that each earn their place. This skill specifies or reviews one kit against its roster. It applies to versus, co-op and single-player games; the counterplay steps matter most where the opponent is another player. Design only.

## Inputs

- The game's shared verbs and numbers: health, movement, the actions everyone has, match or session length (`game-feel`, `level-metrics-sheet`).
- The roster: existing kits, their jobs, and known strong or weak matchups.
- Whether the pick is locked for the whole match or can change, and team size.
- The proposed kit: fantasy, abilities, numbers.

## Procedure

1. **State the identity** in four lines: the fantasy, the job in a team or match (the role it fills), how it wins, and the situation where it should lose. The last line is a design decision: a kit whose weakness was not chosen still has one, only not a designed one.
2. **List the abilities as a table:** effect, cost or cooldown, range, cast time and tell, what it enables, and what answers it. One row per ability, including passives.
3. **Check each ability earns its place.** Does it serve the identity, the way to win or the weakness? An ability that is never the right choice is clutter; an ability that is always the right choice makes the others clutter. Name which abilities combine, in what order, and whether the combination is the point of the kit or an accident.
4. **Check counterplay for each ability**, using the attack timeline from `enemy-design`: how long from the first visible tell to the effect, what the opponent can do in that time (dodge, block, interrupt, move out of range), and what they can do after it lands. Flag any effect that, once it lands, leaves the target no response; that is a choice to make on purpose, not a default. For stuns, fears, roots and slows across the whole game (control time per target, diminishing returns or resistance, immunity, counters): [crowd-control.md](crowd-control.md). Tells must be readable in a crowded scene (`feedback-and-readability`, `audio-design`).
5. **Check combinations across the roster**, not only inside the kit. Use `systems-interaction-map` for ability-on-ability rules. Compute what happens when this kit's strongest effect meets the roster's strongest damage: a disable that is fair alone can be decisive next to a burst ally. For poison, burning, curses and other lasting effects (reapplying the same effect, effects that cancel or combine, worth in short fights and against bosses, scaling): [status-effects.md](status-effects.md).
6. **Place it in the roster.** Compare jobs, ways to win and weaknesses with every existing kit. If another kit already does the same job the same way, decide what sets the new one apart, or do not add it. Where the pick is locked for a whole match, a lopsided matchup is a bigger problem than where players can switch. For a one-on-one fighting game's cast, use [fighting-game rosters](fighting-rosters.md).
7. **Set skill floor and ceiling:** what a new player can do with the kit on day one, and what an expert can do that a new player cannot. A roster benefits from a mix; say where this kit sits.
8. **Plan how strength will be judged.** Use `balance-table-check` for cost-efficiency of the numbers. In testing, record matchups and which abilities are used, not only win rates; expert and newer testers may rate the same kit very differently, so keep their reports apart (`playtest-plan-and-report`, `telemetry-plan`).

## Output

1. Identity card: fantasy, job, how it wins, intended weakness.
2. Ability table: `ability | effect | cost / cooldown | range | tell and time to effect | enables | answered by`.
3. Counterplay and combination findings, each with evidence type (rule trace, calculation, observation, prediction).
4. Roster comparison: `kit | job | how it wins | weakness | overlap with the new kit`.
5. Floor and ceiling, and the testing plan.

Worked example: [example.md](example.md).

## Pitfalls

- Designing abilities one at a time and calling the list a kit. The identity should decide what is in it.
- A weakness that exists only in the description. If the rules do not make the kit worse in its losing situation, the weakness is not there.
- Judging counterplay by the ability alone. The answer the opponent had before the hit can vanish once the target's allies or the attacker's allies join in.
- Adding a kit that does an existing kit's job with bigger numbers.
- Reading one win rate as the verdict. Matchups, skill levels and team compositions can hide behind an average.

## Sources (paraphrased, not quoted)

These are practitioner accounts and essays, not studies. Use them as experienced designers' positions.

- David Sirlin, "Balancing Multiplayer Games, Part 2: Viable Options" and "Part 3: Fairness", Sirlin.net, August 2014 ([part 2](https://www.sirlin.net/articles/balancing-multiplayer-games-part-2-viable-options), [part 3](https://sirlin.net/articles/balancing-multiplayer-games-part-3-fairness)). Both read: avoiding dominant options and cutting options that are never useful; every strong move needing an answer, and an answer to that answer; asymmetric options can be fair if their overall power is comparable; bad matchups matter more when the pick is locked for the match; a kit can look overpowered yet be fair through built-in weaknesses; experts and newer players may rate the same kit differently; reducing extreme tiers before fine ranking.
- Ryan "Morello" Scott, "Dev Blog: The Design Values of League of Legends", May 28, 2014 ([archived copy](https://archive.runeterra.net/na/riot-official/m1tKGoHQ)). Read via a third-party archive of the official post: meaningful choices with real tradeoffs; counterplay, meaning fights stay two-sided and abilities that allow no response are avoided; distinct roles for teamplay; clarity of information.
- Shaun Prescott, "What does it take to build a League of Legends champion?", *PC Gamer*, September 16, 2015 ([article](https://pcgamer.com/what-does-it-take-to-build-a-league-of-legends-champion)). Interview with a Riot designer, read in full: starting from theme or mechanics; knowing the roster so a new champion does not duplicate one; mixing skill floors and ceilings across the roster; deliberate weaknesses judged against intended goals. A journalist's report of one designer's views.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
