# Crowd control: stuns, fears, roots and slows

How to plan and check effects that take control away from a player or an enemy: which effects remove control and which only limit it, how much control time one target can lose, how repeated effects are limited (shared categories, diminishing returns, resistance that builds up), what happens at immunity, counters, and what to measure. Whether a single ability leaves its target any response is [ability-kit-design](SKILL.md) step 4; frame-level stun in fighting games is in [combat timing](../game-feel/combat-timing.md).

## What the sources support

Developer statements from Blizzard about three games and one designer's opinion piece. None reports a measured effect of a change on enjoyment or retention.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Lewis-Evans 2010 (Game Developer community blog; read) | Ben Lewis-Evans, opinion with no original data | argues that losing control is why players call stuns and fears broken, whatever the numbers; hard control works like a forced skipped turn; unlike death, it settles nothing while the player waits; immunity abilities are the reverse, stopping opponents from playing; alternatives include slows and silences, resistances, and effects that punish the attacker instead | anything measured |
| Petitte 2012 (PC Gamer; read), with Kolev (GosuGamers; undated, read) | Wyatt Cheng, senior technical designer on *Diablo III*, on patch 1.0.5 | endless chains of control make players feel strong briefly but make the game trivial and boring; each monster gains 10% resistance per second it is controlled and loses 10% per second it is free, starting at 0; elites are capped at 35%, 50% or 65% by difficulty; resistance shortens new effects (Kolev's example: a 4 s fear lasts 2.8 s at 30%); monsters never become immune and no "Immune" message appears; the team preferred this to halving durations followed by immunity | how players' use of control changed after the patch |
| Grace 2013 (Engadget; read) | Brian Holinka, senior PvP designer on *World of Warcraft*, and community manager Lore | control needed toning back in how many effects exist and how often they can be used; Holinka: not being able to play your character is bad, and so is casting a spell and seeing "Immune"; the published list of which effects share diminishing returns ran to 117 abilities in 13 categories, and Lore called the system confusing | the author's own proposals, which are opinion |
| Rossi 2014 (Engadget; read) | a report of Blizzard's "Pruning the Gardens of War" post for *Warlords of Draenor* | Blizzard judged there was too much control, especially in player-versus-player; silences were removed from interrupts, all disarms removed, many control spells cut or given longer cooldowns, long fears shortened in PvP, and diminishing-return categories merged (all stuns in one, all roots in one, incapacitates merged with horrors) | how many abilities were cut; results |
| Keller 2024 (Blizzard "Director's Take"; read) | *Overwatch 2* game director Aaron Keller | in six-player teams, chains of control could keep one player out of the game for long stretches, and tanks took much of it, which hurt their experience; five-player teams were meant partly to reduce control and shields | numbers |

## Procedure

1. **List every control effect in the game** for players and enemies, with its duration, cooldown, range and tell. Sort each into: removes control (stun, fear, sleep), removes some actions (silence, disarm), limits movement (root, slow, knockback), or changes targeting (taunt). Effects that remove control cost the target the most and need the most counterplay (`SKILL.md` step 4).
2. **Compute control time per target.** For one target, add up what every opponent who can reach it can apply in a minute, assuming they focus it, and the share of the minute the target cannot act. Do this for the worst realistic team, not only one ability.
3. **Decide how repeats are limited.** Options in the sources: shared categories with diminishing returns ending in immunity (*World of Warcraft*), resistance that builds while controlled and fades while free and never reaches immunity (*Diablo III*), fewer and longer-cooldown effects, or shorter durations. Keep the rules few enough that players can tell which effects share a limit; 117 abilities in 13 categories was too many to follow.
4. **Model the limit over a fight.** For resistance that builds and fades, simulate the casts the group can make; with equal build and fade rates, keeping a target controlled more than half the time builds resistance until durations shrink, unless a cap stops it first. Check the cap against the share you want, and check whether elites and bosses need different rules from ordinary enemies.
5. **Handle immunity on purpose.** A cast that does nothing feels bad for the caster; decide whether effects should be shortened instead of refused, and show what happened in either case (`feedback-and-readability`).
6. **Give the controlled player something to do or watch**, and a way out: a counter that breaks control on a long cooldown, a resistance, or control that leaves some actions (a slow instead of a stun). Check what each counter does to the kits built around control.
7. **Check who absorbs it.** Count control time by role and by enemy type. A role that is the main target of control loses the most play (Keller's tanks); spread it or shorten it.
8. **Measure.** Log seconds without control per player per minute, chains longer than a set length, casts refused by immunity, counter use, and reports or quits after heavy control; compare roles and difficulty levels (`telemetry-plan`).

## Worked example: *Gorsehold*

Synthetic. A co-op action role-playing game for 4 players. Each player has a 2 s stun on a 12 s cooldown, and parties stagger them 3 s apart. Elite enemies currently have no limit on control. Bosses stun the player they are attacking for 3 s every 10 s. Testers say elites "never get to do anything" and that the player holding the boss "barely plays".

**Finding 1 (calculation).** Four stuns of 2 s every 12 s keep an elite stunned 8 of every 12 s, 67% of the fight, and the party can extend that with any other control.

**Finding 2 (calculation).** A simulation with *Diablo III*'s rule (10% resistance gained per second stunned, 10% lost per second free, resistance shortening new stuns) gives about 53% stunned with a 35% cap and about 50% with a 50% or 65% cap. Because gain and fade are equal, uptime above half keeps building resistance, so raising the cap from 50% to 65% changes nothing for this party; only a low cap lets the party stay above half.

**Finding 3 (calculation, then judgement).** The player holding a boss cannot act for 3 of every 10 s, 30% of the fight, every fight. Shorten the boss stun, replace it with a knockback that leaves the player in control, or give that player a counter. Keller's account of tanks absorbing control describes the same problem.

**Finding 4 (judgement).** Do not make elites immune after a set number of stuns; shorten effects instead and show the shortened duration, so a stun cast late in a chain still does something visible. Check in the next test the seconds without control per player and per elite, by role.

## Sources (paraphrased, not quoted)

- Ben Lewis-Evans, "An issue of feelings and not mechanical balance? - Fears, Stuns, and Armor Lock", Game Developer (community blog), December 21, 2010 ([page](https://www.gamedeveloper.com/design/an-issue-of-feelings-and-not-mechanical-balance-fears-stuns-and-armor-lock)). Read in full; opinion.
- Omri Petitte, "Blizzard discusses incoming crowd control changes in Diablo 3 patch 1.0.5", PC Gamer, September 5, 2012 ([page](https://www.pcgamer.com/diablo-3-crowd-control-changes)). Read in full. Radoslav Kolev, "Developer's Journal: Crowd control in Patch 1.0.5", GosuGamers, undated ([page](https://www.gosugamers.net/diablo/features/37048-developer-s-journal-crowd-control-in-patch-1-0-5)), read in full for how resistance shortens effects.
- Olivia Grace, "The future of CC and Diminishing Returns", Engadget, October 16, 2013 ([page](https://www.engadget.com/2013-10-16-the-future-of-cc-and-diminishing-returns.html)). Read in full.
- Matthew Rossi, "Dev Watercooler: Pruning the Gardens of War", Engadget, February 27, 2014 ([page](https://www.engadget.com/2014-02-27-dev-watercooler-pruning-the-gardens-of-war.html)). Read in full.
- Aaron Keller, "Director's Take: Opening up the conversation on 5v5 and 6v6", Blizzard ([page](https://news.blizzard.com/en-us/article/24104605/director-s-take-opening-up-the-conversation-on-5v5-and-6v6)). Undated; read in full; published July 25, 2024 per Kotaku (see [team roles](../social-play-design/team-roles.md)).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
