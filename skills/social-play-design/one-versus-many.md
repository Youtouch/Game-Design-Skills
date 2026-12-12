# One versus many

How to check a game where one player faces a team (one hunter against four survivors, one monster against four hunters): the team size, what counts as winning, how a match changes as players fall, how to read balance data, and whether there are enough players for each side. Comparing what each role gets to do is step 3 of [social-play-design](SKILL.md); matchmaking and queues in general are `ranking-and-matchmaking`.

## What the sources support

Developer accounts in interviews. The kill-rate figures are studio statements reported by journalists; none comes with its method.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Graft 2014 (Game Developer; read) | an interview with Chris Ashton, cofounder and design director at Turtle Rock Studios, before *Evolve*'s release | fixed hunter classes replaced gear choice before a match, which confused players, to make co-op easier with strangers; each of the four roles was made essential, so losing one weakens the team; the monster grows through three stages and was tuned so a good team could win at each; mistakes were allowed on purpose so good and bad teams could be told apart; balance came from playtest interviews and telemetry together, with player perception treated as equally important | results after launch |
| Cork 2014 (Game Informer; read) | Ashton and Phil Robb of Turtle Rock on why teams have four | four came from *Left 4 Dead*, where Valve tried five or six and settled on four; Ashton says most people can track about three teammates' positions and health; four can split into two pairs, while a fifth tends to wander off alone; the monster often loses track of one of four hunters, and once one is out the remaining three are much easier; Robb calls the number partly a mystery | a tested reason for four |
| Kerr 2018 (Game Developer, quoting PC Gamer; read) | Mathieu Cote, game director on *Dead by Daylight* at Behaviour | first reactions to a new killer are split within minutes between "unplayable" and "overpowered"; a patch two days after one killer's release was, in Cote's view, a knee-jerk mistake; afterwards the team waited at least one to two weeks before balance changes, while fixing glaring bugs at once | how the waiting period was chosen |
| AUTOMATON 2026 (AUTOMATON WEST; read) | a roundtable with *Dead by Daylight* developers named only as Dave and José (Behaviour) and Tanaka of Freestyle (*Obakeidoro*) | there is no single definition of a win, so the share of survivors killed is one signal among several; about 60% is considered balanced and is the worldwide average, while Japan sits near 50%, which the developers link to more organised groups of friends playing survivor; sentiment can be negative while data looks fine; queues often have the wrong ratio of killers to survivors, varying by time of day, and a feature lets players queue as killer while playing a survivor match; time from deciding to play to starting a match is measured; new modes should not replace fixing the core game | how the 60% target was derived |

## Procedure

1. **Define the result**: what each side is trying to do, and the measure you will track (wins, share of the team eliminated, objectives completed). Decide the target range and who it should feel fair to.
2. **Set the team size** and what each member must track. Ashton's rule of thumb is about three teammates; treat it as one developer's view to test.
3. **Map the match over time**: how the lone player's power and the team's numbers change, and what happens after the first member falls. Check that the match is still worth playing for both sides at each stage.
4. **Make roles matter**: whether losing any one team member weakens the team, and whether the lone player can win by focusing one role.
5. **Count the queue**: the share of players who choose the lone role against the share each match needs, by time of day and region. A shortfall on one side is waiting time for the other.
6. **Split the data**: report results by skill, by grouped against solo team players, and by region, not only as one average.
7. **Plan how to change balance**: what you measure, how long you wait after a release before changing it, and how you will weigh player sentiment against data.
8. **Test** (`playtest-plan-and-report`, `telemetry-plan`): interviews from both sides alongside the numbers, since each side's sense of fairness matters to whether they keep playing.

## Worked example: *Lanternfall*

Synthetic. *Lanternfall* pits one Warden against four Runners. The team tracks the share of Runners caught per match and aims for about 60%. In evening play, 15% of players in queue choose Warden.

**Finding 1 (calculation).** Each match needs one Warden for four Runners, so 20% of players must choose Warden. Per 1,000 players queued in the evening, 150 Wardens can fill 150 matches, using 600 Runners and leaving 250, about 29% of Runners, waiting. Options include rewards for choosing Warden at busy times or letting Runners queue for both roles.

**Finding 2 (calculation).** Suppose grouped Runners are caught 45% of the time and solo Runners 65% (assumed for illustration). If 15% of Runners play in groups, the average is 0.15 × 45 + 0.85 × 65 = 62%; if 40% do, it is 57%. The game hasn't changed, only the mix of players. Report the two groups separately before changing the Warden.

**Finding 3 (judgement).** After a new Warden is released, wait at least one to two weeks, as Behaviour describes, and look at the split figures before deciding, and interview players from both sides, since a 60% average can hide one side that is unhappy.

## Sources (paraphrased, not quoted)

- Kris Graft, "4 vs. 1: Designing for co-op, designing for competition in *Evolve*", Game Developer, May 20, 2014 ([article](https://gamedeveloper.com/design/4-vs-1-designing-for-co-op-designing-for-competition-in-i-evolve-i-)). Read.
- Jeff Cork, "Why Four Versus One? Evolve's Creators Share The Reason", Game Informer, January 24, 2014 ([article](https://gameinformer.com/b/features/archive/2014/01/24/evolve-creators-share-the-reason-for-four-person-teams)). Read.
- Chris Kerr, "Why the Dead by Daylight devs balance multiplayer by avoiding 'knee-jerk' reactions", Game Developer, August 24, 2018 ([article](https://gamedeveloper.com/programming/why-the-i-dead-by-daylight-i-devs-balance-multiplayer-by-avoiding-knee-jerk-reactions)). Read; the PC Gamer interview it quotes was not read.
- AUTOMATON WEST, "Dead by Daylight devs advise the Obakeidoro team: Should developers trust data or user sentiment?" (headline continues with a second question), AUTOMATON, August 6, 2026 ([article](https://automaton-media.com/en/news/dead-by-daylight-devs-advise-the-obakeidoro-team-should-developers-trust-data-or-user-sentiment-why-is-the-japanese-player-base-so-unique/)). Part 2 of a roundtable; read; part 1 not read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
