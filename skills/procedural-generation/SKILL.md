---
name: procedural-generation
description: Design or review a procedural content generator as a design tool - what it makes and why, what must always hold (solvable, reachable, within metrics) and how that is guaranteed, which measurable properties express the design intent, the generator's expressive range and biases across a large sample, the split between authored pieces and generated structure, seeds, and how players will judge the output. Use when planning generated levels, dungeons, quests, items or worlds, or when generated content feels samey, broken or unfair.
---

# Procedural Generation

A generator is a design that produces designs. Review it by what it can and cannot produce, not by its best sample. This skill specifies a generator's purpose, guarantees and range in design terms; it does not pick algorithms or write code. Use the level, puzzle and difficulty skills to define what a good single output is; this skill checks that the generator produces it reliably and with the intended variety.

## Inputs

- What will be generated (levels, rooms, encounters, items, quests) and the reason (replay, scale, novelty, adaptation).
- The rules a single output must obey: metrics (`level-metrics-sheet`), difficulty bands (`difficulty-matrix`), solvability rules (`puzzle-design`).
- Whether generation happens before shipping or during play, and whether content is needed to progress.

## Procedure

1. **State purpose and stakes.** What does generation give players that authored content would not? Mark the content as necessary (players need it to progress, so it must be correct) or optional (it can be discarded or replaced), and as generated during development or during play. Togelius, Shaker & Nelson's taxonomy uses these distinctions; they set how strict the guarantees must be.
2. **List hard guarantees** (always true: an exit exists, every gap is crossable, no soft-lock) and say how each is enforced: built in by construction, or checked after generation with failures discarded and regenerated. A guarantee with no enforcement is a hope.
3. **Express design intent as metrics.** Pick two or more measurable properties of an output that capture what the designer cares about (difficulty, pacing shape, route choice, novelty). Prefer properties that are not just copies of the generator's input parameters; such metrics can only confirm what was set, not reveal surprises.
4. **Map the expressive range.** Generate a large sample, score each output on the metrics, and plot the distribution (a 2D histogram for two metrics). Look for biases (piles of near-identical outputs), holes (wanted outputs that never appear) and broken outputs. Compare charts across parameter settings to see what each setting actually controls. Smith & Whitehead introduced this analysis; the charts aid understanding, they do not prove quality.
5. **Split authored from generated.** Decide what designers hand-make (rooms, chunks, set pieces, rules) and what the generator assembles, and where a human curates or prunes. Name the structure the generator must respect (a pacing arc, a key-before-lock order). For levels assembled from hand-made rooms (fixed frame, guaranteed path, room tags, variation layers, enemy budgets): [assembled-levels.md](assembled-levels.md). For courses generated ahead of a running player (pieces made from current speed, reachability, challenge and rest, warning time, restarts, goals across runs): [endless-runners.md](endless-runners.md).
6. **Seeds and reproducibility.** Every output should be reproducible from a seed and a generator version, so bugs can be reported and outputs shared. Log the seed with any telemetry (`telemetry-plan`).
7. **Plan player evaluation.** Numeric variety is not the variety players notice. Plan a test where players compare outputs; Shaker, Smith & Yannakakis recommend ranking outputs against each other over rating them one at a time. Watch whether players can tell outputs apart and whether any feel unfair.

## Output

1. Generator spec: purpose, necessary or optional, when generated, authored pieces, structure rules.
2. Guarantee table: `guarantee | how enforced | test`.
3. Metric table and expressive range findings: `metric | definition | target distribution | observed | bias or hole | change`.
4. Seed policy and player evaluation plan.

Worked example: [example.md](example.md).

## Pitfalls

- Judging a generator from a few hand-picked outputs.
- Uniform random choices that make the intended shape rare.
- Guarantees enforced by hope rather than construction or checking.
- Measuring variety only in numbers the player never perceives.
- Generating necessary content without a fallback when generation fails.

## Sources (paraphrased, not quoted)

- Julian Togelius, Noor Shaker & Mark J. Nelson, "Introduction", ch. 1 in Noor Shaker, Julian Togelius & Mark J. Nelson, *Procedural Content Generation in Games*, Springer, 2016 ([authors' pdf](https://www.pcgbook.com/chapter01.pdf)): desirable properties (speed, reliability, controllability, diversity, believability) in §1.5 and a taxonomy of continua (online or offline, necessary or optional, control, generic or adaptive, stochastic or deterministic, constructive or generate-and-test) in §1.6.
- Noor Shaker, Gillian Smith & Georgios N. Yannakakis, "Evaluating Content Generators", ch. 12 of the same book ([authors' pdf](https://www.pcgbook.com/chapter12.pdf)): match evaluation to the claim; expressive range (§12.3) with metrics independent of inputs; player studies (§12.4) with rank-based questions.
- Gillian Smith & Jim Whitehead, "Analyzing the Expressive Range of a Level Generator", PCG Workshop 2010 ([pdf](https://www.pcgworkshop.com/archive/smith2010analyzing.pdf)): expressive range as 2D histograms of linearity and leniency over about 10,000 levels; found an unintended bias from a late rule; the authors call their metrics preliminary and subjective.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
