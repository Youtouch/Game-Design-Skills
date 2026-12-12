# Hidden roles and social deduction

How to check a game where an informed hidden minority works against an uninformed majority (werewolf, mafia, impostor games): the team sizes, how often the majority would win by guessing, how much information it needs to do better, what eliminated players do, and how the discussion works. Information flow and downtime in general are steps 4 and 7 of the [skill](SKILL.md); this file adds the arithmetic and choices particular to hidden teams.

## What the sources support

The sources are a designer's post, a studio's account reported secondhand, an interview with unnamed developers, and an indie developer's post. None reports measured player outcomes beyond the one win rate noted.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Medway 2024 (Blood on the Clocktower site; read) | the designer of *Blood on the Clocktower* comparing it with *Werewolf* | in *Werewolf* the evil team is outnumbered and eliminated players are out of play; in *Clocktower* dead players lose their ability but keep talking and keep a vote, and still win or lose with their team; *Werewolf* play rests on reading people (who voted for whom), *Clocktower* on information: with nine Townsfolk the good team typically gets about eight pieces of information, some deliberately false; *Werewolf* works best with about 9 to 21 players, *Clocktower* was designed for 5 to 9 and extended to 20; *Clocktower* needs a 5 to 7 minute explanation and about half a game before players understand it | team ratios for *Clocktower*; measured results |
| Levine 2022 (80.lv, from a Noclip documentary; read, documentary not watched) | Innersloth developers, including co-founder Marcus Bromander, on *Among Us* | in the first version tasks were so demanding that players were too busy keeping the ship running to look for bodies or notice anything | how the later design fixed it (not described) |
| *Killer Inn* developers (AUTOMATON, 2025; read) | unnamed developers at Square Enix and TBS GAMES | 8 killers against 16 others gave the most enjoyable balance in their testing, with the larger team winning about 60% of matches on average; clues such as hair and fingerprints found at scenes; identifying a killer starts a fight rather than ending the match | how the 60% was measured |
| Social deduction online (Game Developer featured blog, 2021; read) | an indie developer's post on *Republic of Jungle*; the author is named on the page only by a handle | the core question is whether an informed minority can manipulate an uninformed majority; a public discussion phase in natural language is essential; designers must think about how each event will be described in discussion; *Among Us*'s simple map keeps discussion shorter than the action, giving disruptive players fewer openings; strangers online lack trust, so public lobbies struggle | any measured effect |

## Procedure

1. **Write the teams and the win rules**: player count, hidden team size, how each side wins (all hidden players out, the hidden team reaching parity, a task total, a timer), and the order of eliminations each round.
2. **Compute the guessing baseline.** Assume the majority votes out a random living player each round. Work out how often it wins; it is the floor that information has to lift. Small changes in team size move it a lot.
3. **Set a target and the information to reach it**: the win rate you want for each side, and how often per vote the majority must pick a hidden player to get there. Then list what gives the majority that information (clues, role abilities, observed actions, votes) and how much of it can be false.
4. **Budget attention**: what each player must do during the action phase, and whether it leaves room to watch others. Too much to do leaves nothing to discuss.
5. **Decide what eliminated players do**: out of play, watching, talking and voting, or a new job. Estimate how long the first player out waits (downtime, step 7 of the skill).
6. **Shape the discussion**: how long it is, how events are reported, how the vote works (majority, skip, ties), and how it works between strangers and in text as well as voice.
7. **Count the learning load**: roles, abilities and rules a new player must know to take part, and how long the explanation takes.
8. **Measure in play** (`telemetry-plan`, `playtest-plan-and-report`): win rate by side and player count, how often each vote hits a hidden player, discussion length, and time spent eliminated.

## Worked example: *Lantern Quay*

Synthetic. *Lantern Quay* is an online impostor game for 10 players, 2 of them hidden. Each round the hidden team removes one player, then everyone discusses and votes one player out (no skipping). The majority wins when both hidden players are out; the hidden team wins when it equals or outnumbers the rest. A round takes about 3 minutes.

**Finding 1 (calculation).** If the majority voted at random, it would win about 30% of games, working through every branch of kills and votes. With 3 hidden players out of 10, random voting wins only about 11%.

**Finding 2 (calculation).** To win half the time, the majority needs to pick a hidden player with about 40% of its votes; random picks hit 2 in 9, about 22%, on the first vote. Holding a hit rate steady at 40% gives about 52%, at 50% about 69%, at 60% about 82% (a simple model: the same hit rate on every vote). So clues and abilities must nearly double the hit rate over guessing to bring the game near even, and small gains in information move the result a lot. The *Killer Inn* team settled on about 60% for the larger side in their game; the target is your choice.

**Finding 3 (calculation, then judgement).** Each round removes up to two players, so a game lasts at most 4 rounds, about 12 minutes. The first player removed can wait most of the game, up to about 12 minutes, with nothing to do if eliminated players are out of play. *Clocktower*'s answer is to let them keep talking and voting; another is a job for the eliminated. Decide which fits, and check it does not give them information they could leak.

## Sources (paraphrased, not quoted)

- Steven Medway, "Behind the Curtain #4: Werewolf & Clocktower… How they are different. How they are the same.", Blood on the Clocktower news, August 15, 2024 ([post](https://bloodontheclocktower.com/news/behind-the-curtain-4-werewolf-clocktower-how-they-are-different-how-they-are-the-same)). Read.
- Gloria Levine, "InnerSloth Shared How Among Us was Made", 80.lv, April 20, 2022 ([article](https://80.lv/articles/innersloth-shared-how-among-us-was-made)), drawing on a Noclip documentary not watched here. Read.
- AUTOMATON WEST, article on *Killer Inn* asking why it pits 8 wolves against 16 lambs, AUTOMATON, August 2025 ([article](https://automaton-media.com/en/news/square-enixs-spot-the-impostor-game-killer-inn-blends-third-person-action-with-murder-mystery-we-ask-the-devs-why-its-8-wolves-vs-16-lambs/)). Read.
- "From Mafia to Among Us: Can social deduction evolve as online multiplayer?", Game Developer featured blog, August 12, 2021 ([post](https://www.gamedeveloper.com/design/from-mafia-to-among-us-can-social-deduction-evolve-as-online-multiplayer-)). Read; author named on the page only by a handle.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
