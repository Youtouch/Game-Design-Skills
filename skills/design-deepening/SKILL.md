---
name: design-deepening
description: Make an existing design deeper without making it bigger. Inventory the decisions a mechanic or system already asks for, map its skill ladder, diagnose why it feels shallow (solved, uninformed, inconsequential or isolated choices, flat context, capped mastery), then propose the smallest changes that add depth, each costed against pillars, readability, balance and audience. Use when a mechanic "gets old", a system feels solved, a design needs a second act, or the team wants to expand a game without piling on content.
---

# Design Deepening

Depth here means how much a design keeps rewarding attention and learning: more to notice, plan and master the longer someone plays. It is not the number of rules, items or levels. This skill works on a design that already exists and looks for the least that must change to deepen it. Design only.

Not every design should be deeper. A calm or short game may be complete as it is; check the pillars and audience before treating shallowness as a defect.

## Inputs

- The design as it stands: mechanic or system description, current tuning, and where it is used.
- Pillars, audience, and how long players spend with it.
- What prompted the request: observation ("testers stopped using X after level 3"), a prediction, or a feeling. Keep these apart.

## Procedure

1. **Inventory the recurring decisions.** For each moment where the player must choose, write the options and test it against properties that tend to make a decision interesting (from Sid Meier's GDC 2012 talk, as reported): a real trade-off, relevance to the current situation, room for personal play style, risk against reward, short-term against long-term effect, and enough information to choose well. Mark whether each finding is a rule trace, a calculation, an observation or a prediction.
2. **Map the skill ladder.** Describe what a novice, a practised and an expert player does differently with the same rules, and what each rung has to learn or notice. Where the rules make the next rung impossible or pointless, the ladder is capped. Treating depth as room for continued learning follows Lantz et al.'s framing; it is a lens, not a measurement.
3. **Diagnose** with the table below. Name the shallowness type, the evidence, and a rival explanation (a readability problem can look like a solved choice). Where chance is involved (input or output randomness, how often luck decides, players blaming luck), see [randomness, luck and skill](randomness.md).
4. **Generate extensions, smallest first.** Before adding anything, ask how little would do (Mark Rosewater's lesson that small changes can transform a design). Prefer, in order: retuning a parameter; changing where and how the existing mechanic appears (context); letting two existing elements interact; adding a new use for something already learned; and only then a new rule or element. Reusing what players already know is cheaper to learn than something new (Rosewater's "piggybacking"). A restriction can open a new angle as well as an addition can.
5. **Cost each extension:** new rules to learn, cues needed (`feedback-and-readability`), what it may break (`systems-interaction-map`, `balance-table-check`), which pillar it serves or threatens, who it is for, and whether the most enjoyable way to play stays a winning way. An extension that a pillar rejects is dropped, however clever.
6. **Choose and plan the test.** Pick one or two extensions and the cheapest prototype that could show the new decision is real (`prototype-plan`). Depth cannot be confirmed on paper: a rule trace can show a choice is solved or that a new one exists, not that players will find it worth learning.

## Diagnosis

| Shallowness type | Sign | First lever |
|---|---|---|
| Solved choice | one option is always right (rule trace or `balance-table-check`) | make the context change which option wins |
| Single valid option | the space offers one place or way to act | add a second valid option with a different cost |
| Uninformed choice | outcomes cannot be predicted from what the player can see | show more before the choice (`feedback-and-readability`) |
| Inconsequential choice | outcome does not persist or change later options | carry the result forward (state, resource, position) |
| Isolated mechanic | it touches nothing else | one interaction with an existing element |
| Flat context | same situation each time; mastery done early | vary the situation, not the rule (`difficulty-matrix`, `level-beat-chart`) |
| Capped ladder | experts cannot do anything novices cannot | a parameter that opens an expert technique without changing the novice path |
| Decision pacing | complex choices back to back, or simple ones during calm stretches | move or space decisions (`level-beat-chart`) |
| Interesting but not fun | the choice is clever but the payoff does not feel good | change what the choice feels like, not its maths |
| Content-thin, not decision-thin | players master it and the arcs simply run out | this is a content plan, not depth (`core-loop-analysis`) |

## Output

1. Decision inventory: `decision | options | properties present / missing | evidence type`.
2. Skill ladder: rung, what changes, what blocks the next rung.
3. Diagnosis list with evidence type and rival explanation.
4. Extension table: `extension | diagnosis | new rules | reused knowledge | pillar | risks | cheapest test`.
5. Recommendation: the one or two extensions to prototype, and what would show they failed.

Worked example: [example.md](example.md).

## Pitfalls

- Adding content, options or numbers and calling it depth. Count the decisions that changed, not the features.
- Deepening for designers. Ask who wants the extra rung; a change that only impresses the team serves no one (Rosewater warns against designing to show you can).
- Forcing depth on a design whose pillars want calm, ease or brevity.
- Breaking what players already learned. An extension that changes a known rule needs re-teaching (`mechanic-introduction-plan`).
- Making the clever line the losing line, so players who enjoy the new decision are punished for it.
- Claiming a design is deeper because the rules allow more. That is a prediction until repeated play shows players learning it.

## Sources (paraphrased, not quoted)

- Sid Meier, "Interesting Decisions", GDC 2012 ([vault](https://gdcvault.com/play/1015756/Interesting)), as reported by Leigh Alexander, "GDC 2012: Sid Meier on how to see games as sets of interesting decisions", *Game Developer*, March 7, 2012 ([article](https://gamedeveloper.com/design/gdc-2012-sid-meier-on-how-to-see-games-as-sets-of-interesting-decisions)): properties that make a decision interesting or not. Reviewed through the report, not the recording; a practitioner's account, not a study.
- Mark Rosewater, "Twenty Years, Twenty Lessons", GDC 2016, published in three parts on magic.wizards.com, May 30, June 6 and June 13, 2016 ([part 1](https://magic.wizards.com/en/news/making-magic/twenty-years-twenty-lessons-part-1-2016-05-30), [part 2](https://magic.wizards.com/en/news/making-magic/twenty-years-twenty-lessons-part-2-2016-06-06), [part 3](https://magic.wizards.com/en/news/making-magic/twenty-years-twenty-lessons-part-3-2016-06-13)): lessons on piggybacking, interesting versus fun, making the fun part the winning strategy, designing for the audience, how little needs to change, and restrictions. One designer's professional experience, mostly from card games.
- Frank Lantz, Aaron Isaksen, Alexander Jaffe, Andy Nealen & Julian Togelius, "Depth in Strategic Games", AAAI-17 workshop paper, 2017: depth as a game's capacity to absorb sustained learning, framed as a ladder of strategies. Only the abstract was reviewed.
- Daniel Cook, "Loops and Arcs", Lostgarden, 2012 (cited in `core-loop-analysis`): repeated loops versus one-time arcs, used here to tell decision depth from content supply.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
