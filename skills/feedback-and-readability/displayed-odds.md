# Displayed odds

What a shown chance of success tells players, and what to do when the shown number and the felt experience disagree: hit chances, combat odds, skill checks, success estimates. Paid random rewards are different: their shown odds must be the real odds (see [monetization-review references](../monetization-review/references.md) and `loot-table-design`).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Solomon (*Game Developer* report, 2016) | a lead designer's account of *XCOM* | players read a high percentage as nearly certain; at lower difficulties the game tilted shots in the player's favour, so a shown 85% was often nearer 95%; cutting bad luck also cuts good luck | how the adjustment worked in detail; any measured effect |
| Meier (Shacknews and *Game Developer* reports, GDC 2010) | a designer's account of playtesting *Civilization Revolution* | testers at 3 to 1 expected to win every time, though they would lose a quarter of such battles; they read 20 against 10 as better than 2 against 1; the team adjusted the odds using earlier battles; players blame the game for losses and credit themselves for wins | numbers from a study; the reports are journalists' summaries of a talk |
| Pardo (Shacknews report, GDC 2010) | a designer's account of *World of Warcraft* | a quest drop chance that rose after each failure until certain, so long dry spells could not happen; the same rule felt better framed as a bonus than as a penalty | anything about shown percentages |
| Herman and Lenart (*PC Gamer* report, GDC 2026) | directors' account of *Dispatch* | a recent hidden rule: shown chances above 76% succeeded outright, the true odds returned after three such boosted wins until the player failed one, chances under 15% were raised to 15%, and the finale used true odds; players called it fair, if sometimes easy | whether players would accept it if told; the report calls it secret |
| Tversky & Kahneman 1992 (abstract read) | experiments on choices between gambles | people do not weigh probabilities in proportion: the reported pattern is risk-averse for likely gains and risk-seeking for unlikely ones, with gains and losses weighed differently | game-specific behaviour; the experiments used monetary gambles |

## Procedure

1. **List every chance the player sees**, and every hidden roll that changes an outcome they care about.
2. **Compute the streaks players will meet.** A fair 85% still misses three times in a row somewhere in a long campaign. Compute the chance of a run of misses over a mission and over the whole game, not only per shot (example below). Streaks happen in correct systems; decide whether the experience can absorb them.
3. **Choose the display.** Percentages, ratios, words ("likely") or bands. Meier's testers read larger numbers as a bigger edge at the same ratio, so a ratio display needs testing. Show what the number depends on, so a player can tell why it is what it is (step 3 of the main procedure: the reason matters).
4. **Decide whether the true odds match the shown odds.** Options, each with a cost:
   - **honest** odds, shown exactly: trust and readable streaks; misses at high chances will feel unfair to some players;
   - **tilted** odds in the player's favour (*XCOM*'s lower difficulties, *Dispatch*): fewer felt-unfair misses; the shown number no longer means what it says, and players who keep records may notice;
   - **streak protection** that reads recent results (Meier's history rule, Pardo's rising chance): bounds the worst runs; changes the average, so recompute the true rate;
   - **no roll**: show a deterministic outcome or a range, which removes the problem and the suspense together.
   Solomon's point applies to every option except honest odds: removing bad outcomes removes the stories good luck creates.
5. **Decide disclosure and symmetry.** If the true odds differ from the shown odds, decide whether to say so (a difficulty option's description, a setting, a codex entry) and whether the same rule applies to enemies. A tilt that only helps the player and is described in the difficulty option is a different design from a silent one; say which this is. Never apply a tilt to paid random rewards.
6. **Test.** Log shown chance against outcome to confirm the true rate. Ask players to estimate how often an 85% shot hits after a session, and record when they say "rigged" and what streak preceded it (`playtest-plan-and-report`, `telemetry-plan`).

## Worked example: *Ferrow Watch*

Synthetic. *Ferrow Watch* is a turn-based squad tactics game. The campaign has 12 missions; a player takes about 30 shots per mission at a shown 85%. Rolls are honest. Testers call the game "rigged".

Model (mine, for illustration): all shots at 85%, independent; chance of at least one run of consecutive misses, computed exactly by tracking the current run.

| Rule | Two misses in a row, one mission | Three in a row, one mission | Three in a row, whole campaign | Misses over the campaign |
|---|---|---|---|---|
| honest 85% | 44% | 8% | 65% | 54 |
| after a miss, the next shot's true chance is 95% | 17% | 1% | 11% | about 49 |

**Finding 1 (calculation).** With honest rolls, most players will see three straight misses at 85% at some point in the campaign. The "rigged" reports may be correct systems producing expected streaks; check the logs before changing the rate.

**Finding 2 (calculation).** The streak rule cuts campaign-long three-miss runs from 65% to 11%, but it also raises the true hit rate from 85% to about 86.4%, so the shown number is no longer exact. If the team adopts it, decide under step 5 whether to say so, for example in the difficulty option that enables it.

**Finding 3 (judgement, to test).** Whether players prefer the honest version with explained streaks (a hit log showing the 85% was real) or the protected version is a playtest question; *XCOM* and *Dispatch* chose protection, and neither report gives player data beyond the developers' account.

## Sources (paraphrased, not quoted)

- "Jake Solomon explains the careful use of randomness in *XCOM 2*", *Game Developer*, March 1, 2016 ([article](https://www.gamedeveloper.com/design/jake-solomon-explains-the-careful-use-of-randomness-in-i-xcom-2-i-)). Read: a report of an interview.
- Brian Leahy, "Sid Meier and Rob Pardo on Probability and Player Psychology", Shacknews, March 15, 2010 ([article](https://shacknews.com/article/62807/sid-meier-and-rob-pardo)). Read: a report of two GDC 2010 talks.
- Kris Graft, "GDC: Sid Meier's Lessons On Gamer Psychology", *Game Developer*, March 12, 2010 ([article](https://www.gamedeveloper.com/game-platforms/gdc-sid-meier-s-lessons-on-gamer-psychology)). Read: on players blaming the game for losses and crediting themselves for wins.
- Jody Macgregor, report on *Dispatch*'s hidden odds from GDC 2026, *PC Gamer*, March 11, 2026 ([article](https://www.pcgamer.com/games/strategy/just-like-xcom-superhero-comedy-dispatch-cheats-random-percentages-of-success-in-the-players-favor-anything-that-had-over-a-76-percent-success-chance-would-automatically-succeed)). Read.
- Amos Tversky & Daniel Kahneman, "Advances in Prospect Theory: Cumulative Representation of Uncertainty", *Journal of Risk and Uncertainty* 5(4), 297–323, 1992 ([record](https://ideas.repec.org/a/kap/jrisku/v5y1992i4p297-323.html)). Abstract read, not the full paper.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
