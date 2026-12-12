---
name: mechanic-introduction-plan
description: Sequences mechanics through exposition, validation, challenge and combination across a level or campaign, examining prerequisites, transfer, alternate solutions, and justified combined demands. Use when planning tutorials, onboarding, level order, or a campaign's learning curve.
---

# Mechanic Introduction Plan

Plan opportunities to learn and transfer mechanics. A staged sequence is a useful craft pattern, not a universal requirement for exploration, discovery, or experienced audiences.

## Inputs
- Mechanic list with dependencies (from `mechanic-atomizer`).
- Intensity levels (from `difficulty-matrix`), if available.
- Scope: one level, a world, or the full campaign.

## Process
1. **Separate prerequisites from preferred order.** Mark actual rule and knowledge requirements. Provide prior, contextual, discoverable, or supported learning opportunities. Coupled concepts can be learned together; do not invent an order merely to remove a pedagogic dependency cycle.
2. **Consider these teaching functions**, combining or omitting beats when justified:
   - *Exposition*: shown in a safe space, low or no failure cost.
   - *Validation*: a low-cost opportunity to apply it. Require use when a real prerequisite or intended experience justifies the gate; one success does not establish mastery or transfer.
   - *Challenge*: intensity raised through the difficulty matrix.
   - *Combination*: related mechanics used together, with their assumed knowledge and learning opportunities made explicit.
3. **Inspect new demands.** Isolating a demand can make diagnosis easier; simultaneous demands can be justified by context or intended discovery. State prerequisites, stakes, recovery, and what would reveal overload. Zero new demands can serve practice or ritual.
4. **Pace against intent.** Relief can free attention for learning; sustained pressure, ritual, and simultaneous discovery may serve another brief. Identify observations that would reveal unintended overload or disengagement.
5. **Add reminders** for mechanics unused for a long stretch before challenging them again.
6. **Check transfer evidence.** Trace alternate ways to complete a beat. Completion alone does not demonstrate the intended skill or later mastery. Use a fresh application when that knowledge is a real prerequisite; preserve valuable bypasses when open exploration is intended.
7. **Check the first minutes.** Time from launch to the first moment the player controls the game, and list everything explained before it. Teach the core rules first and leave the rest for later, in small portions when they are needed. A developer who measured play logs on a mobile game found players barely read the added explanations and that the wait before touching the controls was the problem; shortening the tutorial by 30 seconds improved retention visibly (Itchie, reported by AUTOMATON). Miyamoto describes *Super Mario Bros.* World 1-1 as built so players gradually understand what to do and then play freely (Kerr). Watch new players rather than reading their reports (Swift, in Kumar). Measure where new players stop (`telemetry-plan`) before adding explanations.

## Output

| Beat # | Location / level | Mechanic(s) | Beat type | Intensity | New demand | Failure cost | Notes |
|---|---|---|---|---|---|---|---|

Follow with prerequisite risks, justified exceptions, and distinguishing observations. Do not label zero or multiple new demands an automatic violation.

Worked example: [example.md](example.md) (sprout seed across four levels).

## Checks
- Required knowledge has a plausible learning opportunity or is an explicit audience assumption.
- Combined demands and failure costs fit the brief.
- Evidence distinguishes using the intended skill from bypassing it.
- The wait before first control and the text shown before it are measured, not assumed.

## Sources (paraphrased, not quoted)
- Chris McEntee, "Rational Design: The Core of Rayman Origins", Game Developer, 2012 (exposition, validation, challenge learning structure).
- Luke McMillan, "The Rational Design Handbook: An Intro to RLD", Game Developer, 2013 (flow channel, pacing).
- Amber V, "'Players hate them, and they won't even try to look for them until they absolutely have to.' Japanese game developers discuss the pitfalls of tutorials", AUTOMATON WEST, December 24, 2025 ([article](https://automaton-media.com/en/news/players-hate-them-and-they-wont-even-try-to-look-for-them-until-they-absolutely-have-to-japanese-game-developers-discuss-the-pitfalls-of-tutorials/)). Read. Reports posts on X by several developers; Itchie, a programmer and producer formerly at Square and SNK, describes log analysis on an unnamed mobile game but gives no retention figures, so the result is one developer's account. Shimaguni Yamato argues for core rules first and later lessons in small portions.
- Chris Kerr, "How Miyamoto built *Super Mario Bros.*' legendary World 1-1", Game Developer, September 8, 2015 ([article](https://gamedeveloper.com/design/how-miyamoto-built-i-super-mario-bros-i-legendary-world-1-1)), from a Eurogamer video interview (not watched). Read.
- Mathew Kumar, "Best Of GDC: The Secrets Of *Portal*'s Huge Success", Game Developer, February 27, 2008 ([article](https://www.gamedeveloper.com/game-platforms/best-of-gdc-the-secrets-of-i-portal-i-s-huge-success)), a report of Kim Swift and Erik Wolpaw's talk. Read. Swift called playtesting the most important thing the team did and advised watching players; an unclear force field was changed to glass after testers did not understand it.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md). Bibliography entries outside that review are background references, not re-verified claims.
