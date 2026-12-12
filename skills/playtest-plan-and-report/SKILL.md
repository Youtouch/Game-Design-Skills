---
name: playtest-plan-and-report
description: Plan a playtest (goals, hypotheses, tasks, what to observe, questions to ask) and turn raw playtest notes, recordings summaries, or survey answers into a prioritized findings report. Use when preparing a playtest session or synthesizing results from one.
---

# Playtest Plan and Report

A playtest addresses a decision or exploratory question. Use hypotheses when specific competing explanations are available; open discovery can also be useful.

## Mode A: Plan

1. **Goal**: one sentence linking the test to a pillar or player experience goal (PXG).
2. **Questions**: use a small set of falsifiable hypotheses for competing explanations, or open exploratory questions when the uncertainty is not yet framed. Choose any threshold for the actual decision, not to satisfy a template.
3. **Build and scope**: which build, which section, known limitations and whether they invalidate the question. Document necessary instructions; asking participants to ignore a problem does not remove its effects.
4. **Testers**: profile and count; note whether they are new, returning, or genre-experienced. Choose a feasible sample for the question and record coverage limits; no fixed count guarantees the major issues will surface. A problem that one player in ten meets goes unseen in five sessions more often than not; see [measurement](measurement.md#1-what-a-small-sample-can-and-cannot-show). Include relevant access needs and accommodations.
5. **Tasks**: use goal tasks for unaided discovery. For instructed or facilitated play, supply and record the intended assistance; do not infer unaided discovery from that condition.
6. **Observation sheet**: for each hypothesis, the observable behaviour and neutral follow-up that could support or weaken it, including rival explanations (hesitation, wrong path, repeated failure, verbal reaction, time to complete).
7. **Questions**: a short post-session interview. Open questions first ("What were you trying to do there?"), ratings last. Avoid leading questions. Add a rating only if it can change the decision; then use a validated instrument as published and record its name, version, items, and timing ([measurement](measurement.md#3-rating-scales-and-questionnaires)).
8. **Protocol**: choose think-aloud for mental-model questions when suitable; consider uninterrupted play and retrospective questions for timing, comedy, or tension. Declare assistance rules, preserve facilitation that belongs to normal play, and record interventions, prior exposure, and accommodations. To fix obvious usability faults between sessions and verify each fix with later participants, consider RITE; it gives up comparability across sessions ([measurement](measurement.md#2-iterating-between-sessions-rite)).

Template: [templates.md](templates.md). Worked example: [example.md](example.md) (plan, synthetic notes, report). For interpreting measured outcomes and randomized comparisons, read [outcome interpretation](outcome-interpretation.md).

## Mode B: Report

1. **Normalize notes**: one line per observation: tester, timestamp or location, what happened (observed) versus what they said (reported).
2. **Cluster** observations into findings. Count how many testers hit each. Report an issue nobody hit as "not observed in N sessions", not as absent. If the build changed between sessions, keep counts per build.
3. **Diagnose** each finding with a cause hypothesis, using Rational Game Design framing where useful: a sign not perceived, a sign misunderstood, missing feedback, a skill not yet taught, or a difficulty spike.
4. **Prioritize** by consequence, evidence, affected context, and frequency with its denominator. Frequency is not a veto on a serious access blocker; do not multiply ordinal labels into a falsely precise priority.
5. **Check hypotheses**: supported, contradicted, or unresolved within these conditions. Separate changed outcomes from causal attribution, especially after bundled changes or repeated exposure.

Report structure:

1. Summary: top three findings and hypothesis results.
2. Findings table:

| # | Priority | Finding | Testers (n/N) | Evidence | Likely cause | Suggested direction |
|---|---|---|---|---|---|---|

3. What worked (protect it).
4. Open questions and what the next test should check.

## Rules

- Keep behavior, participant reports, and interpretation distinct. Neither behavior nor a preference directly establishes its cause; assess proposed solutions on their mechanism. Collect private responses before group discussion when peer influence matters.
- Never invent counts or quotes. Mark inferences as inferences.
- One tester's issue is a signal to watch, not a fix order, unless it is a blocker.

## Sources

- Tracy Fullerton, *Game Design Workshop*, chapter on playtesting.
- Steve Krug, *Rocket Surgery Made Easy* (small-sample usability testing, think-aloud protocol).
- Celia Hodent, *The Gamer's Brain*, chapters on usability and playtesting.
- Reviewed research on sample size, RITE, and player-experience questionnaires (Faulkner 2003; Medlock et al. 2002; Johnson, Gardner & Perry 2018; Vanden Abeele et al. 2020; Keebler et al. 2020): see [measurement](measurement.md#sources-paraphrased-not-quoted).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md). Bibliography entries outside that review are background references, not re-verified claims.
