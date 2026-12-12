---
name: telemetry-plan
description: Plan what gameplay telemetry to log and how to read it - start from design questions, define each metric with its unit and denominator, specify the events and fields that produce it, plan the context that explains it (observation, questions), check who is and is not in the data, set what result would change which decision, and limit collection to what the question needs. Use when deciding what to instrument, when reading analytics or heatmaps, or when a dashboard number is about to drive a design change.
---

# Telemetry Plan

Telemetry is a record of what players did in the game, logged by the game itself. It shows what happened, where and how often, across many more players than a playtest can watch; it does not show why, or how it felt. This skill plans telemetry around design questions and guards the reading of it. It does not choose an analytics vendor or write logging code. For small-sample playtests, rating scales and interpreting a measured change, see `playtest-plan-and-report`.

## Inputs

- The design decisions coming up, and the questions behind them.
- The game's structure (levels, rooms, sessions, modes) and its core verbs.
- Who will play the instrumented build: internal testers, a closed test, early access, all players.
- Privacy constraints: the studio's policy, platform rules, and the laws that apply to its players.

## Procedure

1. **Write the questions first.** Each question names the decision it informs. Mark it as hypothesis-driven (a suspicion to check) or exploratory (looking for where problems are). Drachen, Canossa & Sørensen describe both kinds of study; a question with no decision attached is a candidate to drop.
2. **Define each metric exactly.** Numerator, denominator and unit: per player, per attempt, per session, per minute played. "Average deaths" is undefined until you say per what, among whom.
3. **Specify the events.** For each metric, the events that produce it: name, when it fires, and the fields it carries (time, place, the player's state, the cause of an outcome). Decide which values are logged when something happens and which are sampled at a fixed interval. Log the cause at the moment it is known; reconstructing it later is often impossible.
4. **Plan the "why".** For each question, how you will learn why the numbers look as they do: playtest observation, a short in-game question, interviews, recordings. Telemetry alone cannot separate "players found it too hard" from "players did not understand what to do". Kim et al.'s TRUE system at Microsoft was built on that premise, combining logged behaviour with other user research methods.
5. **Check who is in the data.** Which players send data (build, platform, opt-in), and who leaves it: players who quit stop producing events, so averages over those who finished hide the hardest experiences. Report counts with their denominators, and count drop-outs as an outcome. For how far players get through a game with an end, where they stop and what that means for its length: [completion-funnels.md](completion-funnels.md).
6. **Decide before looking.** For each metric, write what result would change which decision, and what would not. A threshold chosen after seeing the data fits the data, not the decision.
7. **Collect only what the questions need.** Keep each field tied to a question, prefer data that does not identify a person, set how long it is kept, and say what players are told. The EU's GDPR names these ideas (purpose limitation, data minimisation, storage limitation); which laws apply to a game is a question for the studio's legal advice, not this skill.
8. **Verify the logging.** Play a scripted session and compare what happened with what was logged: missing events, double counts, wrong causes. Plan this before any number is trusted.
9. **Report with context.** Each number with its denominator, population, build and time range. Treat heatmaps and charts as prompts for questions, not conclusions; they persuade more than they prove.

## Output

1. Question table: `question | decision it informs | hypothesis or exploratory | metric | denominator | result that would change the decision | how we learn why`.
2. Event table: `event | fires when | fields | question(s) served | logged or sampled`.
3. Population and drop-out notes, privacy notes (purpose, retention, identifiability), and the verification plan.

Worked example: [example.md](example.md).

## Pitfalls

- Logging everything "in case". It costs privacy, storage and attention, and the question still has to be asked later.
- Averages over finishers only.
- Reading a high failure count as "too hard" without knowing the cause of each failure.
- A heatmap of deaths that does not say how many players passed that place without dying.
- Changing a threshold after seeing the result.

## Sources (paraphrased, not quoted)

- Anders Drachen, Alessandro Canossa & Janus Rau Møller Sørensen, "Gameplay Metrics in Game User Research: Examples from the Trenches", ch. 14 in Magy Seif El-Nasr, Anders Drachen & Alessandro Canossa (eds.), *Game Analytics: Maximizing the Value of Player Data*, Springer, 2013, pp. 285–319 ([chapter pdf](https://cmps-people.ok.ubc.ca/bowenhui/game/readings/gameAnalyticsCh14.pdf)): exploratory and hypothesis-driven studies, logged and sampled data, pairing metrics with qualitative methods, the persuasive risk of heatmaps; four studio case studies.
- Kim, Gunn, Schuh, Phillips, Pagulayan & Wixon, "Tracking Real-Time User Experience (TRUE): A Comprehensive Instrumentation Solution for Complex Systems", CHI 2008 ([doi:10.1145/1357054.1357126](https://doi.org/10.1145/1357054.1357126)): only the abstract was read; it argues that behaviour logs alone cannot explain behaviour and combines them with other methods.
- European Commission, "Principles of the GDPR" ([page](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en)): the seven processing principles, summarised. Not legal advice.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
