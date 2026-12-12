---
name: monetization-review
description: Review a game's monetization and live-ops offers for player respect - list every offer with its real-money cost through currency layers, check each against named dark patterns (time pressure, pay to skip, paid competitive advantage, social pressure), check the free path and the pillars, and flag paid random items, children and heavy spending for disclosure, controls and legal review. Use when designing a shop, premium currency, battle pass, loot box or gacha, time-limited offer, or energy system, or when a feature is being tuned to drive purchases. Not legal advice.
---

# Monetization Review

This skill reviews how a game sells things, so that what players pay for is clear, fair and consistent with the game's pillars. It does not set revenue targets or prices. Use `economy-model` for flows and time-to-earn, and `loot-table-design` for the odds and waiting-time maths of random rewards; this skill uses their results.

## Inputs

- Every offer: item or service, price, currency, where and when it is shown, any time limit.
- The economy model, or at least earn rates for any currency that can also be bought.
- Pillars, audience (age rating, likely share of children), platforms and markets.
- Any telemetry or player feedback on spending.

## Procedure

1. **List every offer** with: what it gives, whether it is random, whether it affects progress or competition, whether it is time-limited, and where the prompt to buy appears (after a failure, at a wall, on a timer).
2. **Compute the real cost.** Convert every price through currency layers to real money at each pack size. Note leftover currency when pack sizes do not match prices, and the minimum outlay to get one item. For random items, the expected cost of one specific item and of the set (`loot-table-design`).
3. **Check each offer against named dark patterns.** Zagal, Björk & Lewis group them as temporal (grinding as a wall, playing by appointment), monetary (pay to skip, content already shipped but locked behind a further payment, paid advantage over other players) and social (recruiting friends to progress, acting in a player's name). Their test turns on intent, consent and transparency, and they stress that context decides: an appointment that gates nothing is not the same as one that withers progress. Treat a match as a question to answer, not a verdict.
4. **Check the free path.** For anything that can be bought or earned, compute time-to-earn (`economy-model`). Ask whether the design made the free path worse in order to sell the paid one (a difficulty spike placed before a skip offer, a grind wall before a booster). Compare each offer with the pillars. For a battle pass or season reward track (tiers against play time, where experience comes from, play on the paid track, expiry and tier skips): [battle-passes.md](battle-passes.md).
5. **Paid random items.** Disclose odds before purchase, show the real-money cost, avoid hiding odds behind presentation, and check platform rules, rating labels and the law in each market. [references.md](references.md) summarises the reviewed sources as of the date given there; laws and rules change, so the team must check current requirements with legal advice.
6. **Children and heavy spending.** Purchase controls that need a parent's consent, spending limits players can set, clear refund routes, and no design that targets players who spend the most. The UK's 2023 industry principles on loot boxes are one published example of such measures.
7. **Plan what to watch** (`telemetry-plan`): share of players who meet a purchase prompt at a failure point, refunds and complaints, and spending concentration, used to protect players, not to target them.

## Output

Offer table: `offer | gives | random? | affects progress or competition? | real-money cost (min outlay; expected cost if random) | free path and time | pattern questions | pillar conflict | change`. Then: disclosure and legal-review list per market, controls for children and spending, and what to watch.

Worked example: [example.md](example.md).

## Pitfalls

- Reviewing prices without converting through currency layers.
- Calling every timer or grind a dark pattern without checking what it gates and whether players chose it.
- Fixing a difficulty spike by selling a skip.
- Treating "cosmetic only" as automatically fine: random cosmetics can still be paid random items under some rules.
- Citing loot box research as causal. The large surveys are correlational.

## Sources (paraphrased, not quoted)

- José P. Zagal, Staffan Björk & Chris Lewis, "Dark Patterns in the Design of Games", Foundations of Digital Games (FDG) 2013 ([pdf](https://gup.ub.gu.se/file/101018)): definition (intentional, against the player's interest, likely without consent) and patterns in temporal, monetary and social categories; their caveats on context and transparency.
- Regulatory and evidence sources are listed in [references.md](references.md).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
