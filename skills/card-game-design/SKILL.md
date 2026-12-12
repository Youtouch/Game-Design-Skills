---
name: card-game-design
description: Design or review a card game or a game built from cards, tiles or other drawn pieces - the resource and draw rules, how often a deck can do what it is built to do (draw probabilities), where complexity sits across rarities and starter products, cards that read simply but reward experience, how cards interact as a set, and what randomness does to skill. Use when designing a card game, deck-builder or set, when players say their deck never works or games feel decided by the draw, or when new players find a set too complicated. Cost against power for each card is balance-table-check; pack and collection odds are loot-table-design.
---

# Card Game Design

Cards bundle rules into pieces that are drawn at random and combined by the player. That makes three things matter more than in most games: how often a deck can do what it was built to do, how much reading and tracking each card asks of the player, and how cards combine across a set. This skill covers those three, plus the resource and randomness rules around them. Design only.

## Inputs

- Core rules: deck size and copy limit, starting hand, draws per turn, mulligan, resource gained per turn, hand and board limits.
- The cards (or a set list) with costs, rarities and text; which products new players start with.
- The intended experience: who plays, how long a game lasts, and how much a game should depend on the draw.

## Procedure

1. **State what a deck is meant to do and when.** For each starter deck or intended archetype: what it wants to play on which turn, and what its plan needs (specific cards, a count of a card type). When the deck is built during a run, one offer at a time, see [deckbuilders in a run](deckbuilders.md). When units are bought from a shop that all players share and fight on their own, see [auto battlers](auto-battlers.md).
2. **Compute consistency with draw probabilities.** For a deck of N cards with K cards of a kind, the chance of seeing none in n cards is C(N − K, n) / C(N, n) (hypergeometric; C is the number of combinations). Compute: a playable card in the opening hand and by each early turn; both pieces of a two-card plan by the turn it is meant to happen. Include the mulligan rule, and compute for the second player too if turn-order compensation changes their hand ([turn order](../balance-table-check/turn-order.md)). A plan that happens in a small share of games is a hope, not a plan; say what the deck does the rest of the time.
3. **Check the resource curve.** Compare the number of cards at each cost with what a turn's resources allow. Early turns with nothing to play and late turns with only cheap cards both show up in the counts. For each card's power against its cost, use `balance-table-check`.
4. **Budget complexity where new players are.** Sort complexity into reading (can a player understand the card from its text), board (how much it changes or depends on other cards in play) and strategic (how deep its best use is). Rosewater's New World Order treats reading and board complexity at the most common rarity, and in products new players start with, as a limited budget judged across all those cards together, while strategic depth is allowed because beginners do not see it. Count the complexity there and decide the cap.
5. **Look for cards that read simply and play deeply.** A card whose surface use is clear to a beginner and whose deeper use rewards experience serves both. Check that the surface use is a good play, not a trap that makes beginners wait for a situation that rarely comes.
6. **Check the set as a system.** Map which cards make which others better (`systems-interaction-map`). Each intended archetype needs enough supporting cards at the rarities players will have; look for unintended loops and for cards that answer nothing and are answered by nothing.
7. **Decide what randomness is for.** Luck and skill are not one slider: a game can have much of both. Name which random elements create new situations to adapt to and which simply decide games. Where a single random outcome can decide a game, decide whether that is the experience wanted.
8. **Plan tests.** Simulate draws for consistency claims; in playtests record turn-by-turn plays, games where a player could not act, and how often each plan happened (`playtest-plan-and-report`).

## Output

1. Deck plans with consistency numbers: `plan | needs | by turn | probability | what the deck does otherwise`.
2. Resource curve counts and findings.
3. Complexity budget: count by type at the most common rarity and in starter products, with the cap.
4. Simple-to-read, deep-to-play candidates and traps.
5. Set interaction findings and archetype support by rarity.
6. Randomness decisions and the test plan.

Worked example: [example.md](example.md).

## Pitfalls

- Describing a combo as a deck's plan without computing how often it happens.
- Counting complexity card by card instead of across the cards new players actually hold.
- Hiding depth by making text harder to read; the deep layer should come from play, not from parsing.
- Treating every random effect as bad, or every one as excitement.

## Sources (paraphrased, not quoted)

These are practitioner accounts from designers of commercial card games.

- Mark Rosewater, "New World Order", Making Magic, December 5, 2011 ([column](https://magic.wizards.com/en/news/making-magic/new-world-order-2011-12-05)). Read: reading, board and strategic complexity; complexity at common treated as a budget judged across all commons; strategic complexity allowed; complexity moved to higher rarities rather than removed. The column reports the team's experience and gives no data on its results.
- Mark Rosewater, "Lenticular Design", Making Magic, December 2014 ([column](https://magic.wizards.com/en/news/making-magic/lenticular-design-2014-12-15)). Read: cards that look simple to beginners and reveal depth to experienced players; the surface use must be a good play.
- Alex Wawro, "'Iterate fast' and other design lessons learned from *Hearthstone*", *Game Developer*, March 21, 2014 ([article](https://gamedeveloper.com/design/-iterate-fast-and-other-design-lessons-learned-from-i-hearthstone-i-)). Report of a GDC 2014 talk by Eric Dodds, read: simplifying rules, one simplification reverted because it removed too much depth, depth from interactions between cards.
- Chris Kerr, "Stick or twist: Balancing randomness and strategy in *Hearthstone*", *Game Developer*, April 12, 2018 ([article](https://gamedeveloper.com/design/stick-or-twist-balancing-randomness-and-strategy-in-i-hearthstone-i-)). Short report of an interview with Ben Brode, read: luck and skill as separate dimensions.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
