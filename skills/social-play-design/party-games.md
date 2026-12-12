# Party games

How to check a game played by a group in one room, often with people who rarely play games: how many players it works for, how much it asks of each player at once, how to keep scoring fair across group sizes, and why the team's own playtests mislead. This file adds what party and couch co-op developers reported. The relationship between players, interdependence and griefing are in the [main procedure](SKILL.md); audiences who watch or vote from a stream are in [spectators, streams and audiences](spectators.md).

## What the sources support

Developer interviews. None reports measured outcomes for a design change.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Koss 2020 (Built In; read) | interviews with Jackbox Games staff: chief creative officer Allard Laban and senior engineer Chase McClure | each player joins on their own phone with a room code; private screens make secret roles possible (McClure: one game only works on a phone); players only draw, pick an answer or type text, to keep games quick to learn; the studio's design principles, written by founder Harry Gottlieb, say to give players one task at a time; Laban's test is whether a non-gamer relative would find it hard; ideas are paper-tested first; playtests run with small and large groups (three or eight) so games work at different sizes; designers watch streams for laughter and frustration and look for the problem behind feedback rather than taking it literally | round lengths or timer values |
| Wagner and Litchfield 2026 (PC Gamer; read) | an interview with Mike Bilder, CEO of Jackbox Games | the studio's own funny staff produce many false positives in playtests, because they make games shine, and it can be unclear whether the game or one funny host is responsible; after a game is approved, the studio tests with outside groups to avoid its own bias | how outside results differ |
| Kerr 2017 (Game Developer; read) | a Road to the IGF interview with Phil Duncan, co-designer of *Overcooked* | all players share responsibility for the team's success; levels were designed backwards from the intended experience; players could make too many mistakes on orders, so restrictions were added to stop frustration, but too many would make players less attached; score targets are set separately for 1, 2, 3 and 4 players; small tuning changes such as movement or chopping speed forced every level's targets to be redone, several times late in development; the test of success was friends wanting to play again without being bribed | how the targets were chosen |
| Cameron 2016 (Game Developer; read) | interviews with Bennett Foddy, Phil Duncan and Henry Smith (*Spaceteam*) on local multiplayer | Duncan aimed to let people who rarely play games have fun with others of different ages and abilities; *Spaceteam*'s separate phone screens are central to its confusion and shouting; local play lets players see and talk to each other without chat moderation; Foddy: a local game can be tested with a friend as soon as the basics work; Foddy thinks the best local games also have deep competitive play | how often families played |

## Procedure

1. **Name the group.** Smallest and largest player count, how many are likely to be non-players, and the setting: one shared screen, phones, a mix. Write the sentence the host says to start the game, and how long the rules take to explain.
2. **Count what each player must do at once.** For every moment, list the inputs and the information each player must handle. Jackbox's rule is one task at a time; *Overcooked*'s pressure comes from several tasks shared by the team. Decide which you want.
3. **Limit the kinds of input.** List every kind of action a player must learn. Fewer kinds make a new game faster to pick up between rounds, as Jackbox does with draw, pick and type.
4. **Decide where hidden information lives.** Secret roles and private choices need private screens (phones) or another way to hide them. Separate screens also stop players seeing each other's tasks, which *Spaceteam* uses to cause shouting on purpose.
5. **Set scoring per group size.** For co-op score targets or timers, compute what each player count can do, and set targets per count, as *Overcooked* does. Redo the targets after every change to speed or task time.
6. **Restrict frustrating mistakes, not all mistakes.** List mistakes that ruin a round for the whole group with no fun in them, and block those; keep mistakes that make the group laugh. Duncan warns that too many restrictions make players feel less attached.
7. **Test at both ends of the group size** (`playtest-plan-and-report`), with people outside the team. The team's own sessions give false positives (Bilder). Paper-test ideas first, and watch for laughter, frustration and players who stop taking part.
8. **Watch for players left out**: who waits longest, who scores least, who stops talking. A party game works when the quiet player at the end of the couch still has something to do.

## Worked example: *Soup Rush*

Synthetic. A co-op kitchen game for 1 to 4 players. Each level lasts 180 seconds. Testing gives the time per order: 40 s with 1 player, 22 s with 2, 15 s with 3 and 12 s with 4, since players share stations. The current level asks for 10 orders for any group size.

**Finding 1 (calculation).** Orders in 180 s: 1 player 4 (180 ÷ 40 = 4.5), 2 players 8, 3 players 12, 4 players 15. A single target of 10 cannot be met by one or two players and is easy for four.

**Finding 2 (calculation).** Targets at 80% of each count's rate, rounded up, give 4, 7, 10 and 12. If chopping becomes 25% faster and that cuts each order time by 10%, each count completes one more order (5, 9, 13 and 16), and every target must be redone.

**Finding 3 (judgement).** Burning a dish should stay: groups laugh at it and recover. A dropped plate that blocks the only serving hatch until the level ends should go: it ruins the round for everyone.

**Finding 4 (judgement).** Testers so far are the team. Test with outside groups of 1 and 4 players, including people who rarely play, before trusting the targets.

## Sources (paraphrased, not quoted)

- Hal Koss, "These Design Principles Made Jackbox a Party Game Phenomenon", Built In, June 19, 2020 ([article](https://builtin.com/media-gaming/jackbox-games-design-party-pack)). Read.
- Justin Wagner with Ted Litchfield, "Is the game funny, or just the players? Jackbox CEO says they get 'a lot of false positives' with a staff of comedy writers", PC Gamer, November 14, 2026 ([article](https://www.pcgamer.com/games/is-the-game-funny-or-just-the-players-jackbox-ceo-says-they-get-a-lot-of-false-positives-with-a-staff-of-comedy-writers/)). Read.
- Chris Kerr, "Road to the IGF: Ghost Town Games' Overcooked", Game Developer, February 10, 2017 ([article](https://gamedeveloper.com/design/road-to-the-igf-ghost-town-games-i-overcooked-i-)). Read.
- Phill Cameron, "The challenges and rewards of designing local multiplayer games", Game Developer, November 23, 2016 ([article](https://gamedeveloper.com/design/the-challenges-and-rewards-of-designing-local-multiplayer-games)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
