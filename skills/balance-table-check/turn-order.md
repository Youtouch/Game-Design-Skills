# Turn order and starting asymmetry

How much going first (or a seat, side or starting position) is worth, how to measure it, and how games compensate. Applies to card, board, tactics and other turn-based games, and to any mode where players start unequal.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Brode on *Hearthstone* (BlizzPro report, 2013) | a lead designer's forum post with live win rates | before compensation, going first was a large edge in alpha; after "the Coin" (a one-use extra mana for the second player), the first player won 52.2% across all leagues and 50.4% in the top league; the team aimed to leave a small edge rather than none; an extra card and extra health were tried first, and extra health did not remove the feeling that going second meant losing | how the target was chosen; any later data |
| Dire Wolf Digital on *The Elder Scrolls: Legends* (developer update, 2018) | the developer's ranked data for one month | the first player won 52.2% in ranked play and 50.3% among the top-rated; class mattered (two classes gained just under 3 points by going first); the second player won more short games and the first more long ones; extra health helped control decks most; a second-player mana item needed a third use to bring the edge under a point in testing | data beyond one month; how "top-rated" was defined |
| Aung, Khalid & Iida 2021 (*Information*; read) | Scrabble AI self-play and a review of Go komi | a score handicap set per game moved self-play results toward even; the paper reviews how Go's fixed compensation (komi) has been revised over time | human play; the paper's fairness measure is its own |
| Wang and colleagues 2026 (arXiv; abstract read) | AI self-play in competition Mahjong | per-round compensation points as an alternative to rotating seats over many rounds | the size of the advantage (the abstract gives no numbers) |

Both card-game reports show the edge shrinking among the strongest players. Measure by skill band before deciding.

## Procedure

1. **Name what going first buys.** Tempo (acting before the other player can answer), more total resources over a game, first pick of shared options, and one more turn when the game ends on a trigger. Each suggests a different compensation.
2. **Measure with uncertainty.** Win rate by seat, with a 95% interval of about ±1.96 × √(p(1 − p) / n). Near 50%, that is ±4.9 points for 400 games, ±2 for 2,400 and ±1 for 9,600. Playtests can show a large edge, not a small one; small edges need logs from many games (`telemetry-plan`). Split by skill band, faction or deck, and game length.
3. **Set the target.** Decide how large an edge is acceptable, and whether a small one is wanted (the *Hearthstone* team aimed for one). This is the team's choice.
4. **Choose the compensation**, knowing that each helps some strategies more than others:
   - a one-time resource for the second player (the Coin, the *Legends* mana item): fixes tempo; can enable combinations no one planned (Brode named some);
   - an extra card or draw: helps consistency more than tempo;
   - extra health or score (Go's komi, Mahjong compensation points): simple; may favour slow strategies (*Legends*);
   - bidding or a swap rule (one player sets the start, the other picks a side): self-balancing; adds a decision some players dislike;
   - snake or reversed order for drafts, and alternating first player across a match series.
5. **Check side effects** by strategy and by game length, and check the second seat does not now win more.
6. **Re-measure** after release with the same splits, because the edge can move as play changes (Go's komi has been revised more than once, per Aung and colleagues).

## Worked example: *Hedgerow* first turn

Synthetic. *Hedgerow* is the card game from [card-game-design's example](../card-game-design/example.md): 30-card decks, 4-card opening hands, a draw at the start of each turn, seeds equal to the turn number. In 400 playtest games, the first player won 58%.

**Finding 1 (calculation).** The interval is 58% ± 4.8 points, about 53–63%, so the edge is real at this sample size. A compensation tuned to bring it under 2 points cannot be confirmed in playtests; it needs about 2,400 logged games.

**Finding 2 (calculation).** Giving the second player one extra card in the opening hand means they see 6 cards by their first turn instead of 5. With the starter deck's 6 cheap cards, the chance of having no play on their first turn falls from 30% to 23% (C(24, 5)/C(30, 5) against C(24, 6)/C(30, 6)). That helps consistency; it does not give back the tempo of acting first, which is what step 1 says the first player gains in a game where seeds rise each turn.

**Finding 3 (judgement, to test).** A one-use "Dewdrop" giving the second player +1 seed once addresses tempo directly. Check it against the starter deck's Moth-and-Pond combo (an extra seed may let the second player assemble it a turn early more often) and against game length, as *Legends* found compensation can favour one style.

## Sources (paraphrased, not quoted)

- JR Cook, "Ben Brode Talks 'The Coin'", BlizzPro, September 12, 2013 ([article](https://blizzpro.com/?p=70449)). Read: a report quoting a forum post by the game's designer.
- Dire Wolf Digital, "January Dev Update: Who Goes First?", *The Elder Scrolls: Legends* news, January 25, 2018 ([post](https://bethesda.net/en-US/news/january-dev-update-who-goes-first)). Read.
- H. P. P. Aung, M. N. A. Khalid & H. Iida, "What Constitutes Fairness in Games? A Case Study with Scrabble", *Information* 12(9), 352, 2021 ([article](https://www.mdpi.com/2078-2489/12/9/352)). Read in part (about the first 100,000 characters).
- C. Wang, L. Li, Y. Lu & W. Li, "Adapting Rules of Official International Mahjong for Online Players", arXiv 2601.08211, 2026 ([record](https://arxiv.org/abs/2601.08211)). Abstract read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
