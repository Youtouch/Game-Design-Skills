# Worked example: *Hedgerow* starter decks

Synthetic game and numbers. *Hedgerow* is a two-player creature card game for families. Decks have 30 cards with at most 2 copies of a card. Players start with 4 cards and draw 1 at the start of each of their turns, so by the end of their turn *t* they have seen 4 + *t* cards. Each turn a player has seeds equal to the turn number, up to 8. No mulligan.

**Request.** "Here are our two starter decks and the first set's commons. Ready for a family playtest?"

## 1–2. What the starter deck is meant to do, and how often it can

The *Moonlit* starter deck has 6 cards costing 1 or 2 seeds. Its plan, as written on the box: "Play Lantern Moth and Moonlit Pond together by turn 3 for a glowing swarm." It has 2 copies of each.

| Plan | Needs | Cards seen | Probability |
|---|---|---|---|
| A play on turn 1 or 2 | at least one of the 6 cheap cards | 5 by the end of turn 1 | 70% (30% see none) |
| | | 6 by the end of turn 2 | 77% (23% see none) |
| The box's combo by turn 3 | at least one of 2 Moths and one of 2 Ponds | 7 | 16% |
| The same combo by turn 6 | same | 10 | 30% |

Working: none of 6 cheap cards in 5 seen is C(24, 5) / C(30, 5) ≈ 0.298; in 6 seen, C(24, 6) / C(30, 6) ≈ 0.227. For the combo, P(at least one of each) = 1 − 2 × C(28, n) / C(30, n) + C(26, n) / C(30, n), which is about 0.16 at n = 7 and 0.30 at n = 10.

**Finding 1 (calculation).** The box promises a plan that happens by turn 3 in about one game in six, and by turn 6 in under one in three. Each card alone (Moth: a 1/1 flier; Pond: no effect without moths) does little otherwise. **Levers:** give each piece a use on its own (the Pond also heals 1 each turn); add one common that searches for either piece; or change the box text to describe what the deck does in most games.

**Finding 2 (calculation).** Nearly one family player in four does nothing on their first two turns. With 8 cheap cards, the share seeing none by the end of turn 2 falls to about 13% (C(22, 6) / C(30, 6)). A mulligan rule is the other lever; its exact effect depends on how it is written, so compute it for the chosen rule.

## 3. Curve

*Moonlit* has 6 cards at 1–2 seeds, 9 at 3, 8 at 4 and 7 at 5 or more. The 3-seed slot is full; the gap is at 1–2 (Finding 2). Whether each card's effect is worth its cost goes to `balance-table-check`.

## 4. Complexity at common

The set has 60 commons, and the starter decks are built almost entirely from them. 18 commons have an effect that depends on other cards in play ("if you control two or more moths…", "whenever another creature enters…"); 5 use a keyword that is not explained on the card.

**Finding 3 (count).** Board complexity sits where new players are. Judged across all 60 commons together, as New World Order does, 18 such cards means a typical starter game has several of them on the table at once. The cap is the team's decision, not a figure from the source; one option is to keep 8 at common, move 10 to uncommon, and add reminder text for every keyword at common.

## 5. Reads simply, plays deeply

**Candidate.** *Burrow Vole*: 1 seed, a 1/1, "When this leaves play, draw a card." A beginner plays it early and is pleased to draw. An experienced player blocks with it on purpose, or holds it to trade with an attacker. The surface use is already a good play.

**Trap.** *Hollow Oak*: 3 seeds, "Can only be played if you control a moth." Beginners hold it for a moth that, by Finding 1's arithmetic, often does not come.

## 6. The set as a system

Moth cards: 7 of 60 commons and 3 of 40 uncommons. A pack holds 7 commons and 3 uncommons, so two packs give about 14 × 7/60 + 6 × 3/40 ≈ 2.1 moth cards. A family that buys the starter and two packs can build the moth deck only from the starter. Nothing at common removes a flier, so *Lantern Moth*'s swarm has no answer in starter play; add one common that blocks or removes fliers. The full interaction map goes in `systems-interaction-map`; pack odds go in `loot-table-design`.

## 7. Randomness

The draw creates new situations each game, which the team wants. *Storm Front* (a common that destroys a random creature) can decide a game alone. For a family game where the loser should still feel they played, the team chooses to let it choose among the opponent's creatures only, and to keep it out of starter decks.

## 8. Tests

Simulate 10,000 opening sequences per starter deck to confirm the figures above with the mulligan rule chosen. In the family playtest, record turns where a player could not play anything, how often the box's plan happened, and which cards players held without playing.
