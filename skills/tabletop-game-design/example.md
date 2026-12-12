# Worked example: *Tidewater Market*

Synthetic. *Tidewater Market* is a board game for 2 to 5 players who trade goods at a harbour market and fill contracts. It is built for 4 players, and the box is meant to say 60 minutes. No numbers here were measured; the "timed" figures stand in for what a first round of playtests would record.

**Current design.** 10 rounds; each round every player takes one turn of 3 actions from a menu of 7. A market row of 6 cards and an open row of 8 contracts sit in the middle. After each round the players: refill the market, move the tide marker, pay 1 fish for each ship they own, turn every contract's countdown token down by 1 and discard any that reach 0, and score the majority in each of 5 districts. Each player mat starts with 24 tokens placed on it; one shared supply of 5 goods sits in the middle; three decks are shuffled at setup. Five 4-player tests timed turns at 2.5 minutes on average, the phase between rounds at 3 minutes, setup at 25 minutes and teardown at 15. In 2 of the 5 games the fish payment was forgotten for at least one round, and testers asked twice which contracts had expired.

## 1. Time budget

| Players | Turns per player | Turn time budget | Phases between rounds | Setup | Total |
|---|---|---|---|---|---|
| 4 (budget) | 10 | 60 / (10 × 4) = 1.5 min | not budgeted | not budgeted | 60 min |
| 4 (timed) | 10 | 2.5 min, so 10 × 4 × 2.5 = 100 min of turns | 10 × 3 = 30 min | 25 min | 130 min of play, 155 with setup |

**Finding 1 (calculation).** Play runs 130 minutes against 60, more than double, before setup. Turns alone (100 minutes) overrun the whole budget; the phase between rounds adds another 30 that was never budgeted.

## 2. Steps players run

| Step | When | Time | Reminder on the table | Decision |
|---|---|---|---|---|
| refill the market | between rounds | short | empty slots | own turn: refill the slot you emptied at the end of your turn, so the new card is new information for the next player |
| move the tide marker | between rounds | short | the track | keep |
| pay 1 fish per ship | between rounds | short | none; forgotten in 2 of 5 games | merge: pay when a ship sails, inside an action players already take |
| turn down each contract's countdown token | between rounds | long; one token per contract | the tokens, but testers lost track | shared end point: every contract expires at high tide, every third round, marked on the tide track; remove the tokens |
| score 5 district majorities | between rounds | long | none | at high tide only, with a scoring reminder printed beside the tide track |

**Finding 2 (judgement).** Three of the five steps can leave the phase between rounds, and the two forgotten steps get a place in play or on the board. Estimate the phase at about 1 minute a round, averaged over high-tide rounds, to be timed.

## 3–4. Waits and player counts

Turn time is also cut: testers studied all 8 open contracts every turn though about half rarely mattered, so the open row drops to 4 cards; and with the market refilled at the end of each turn, the next player can plan before their turn starts. Estimate 1.75 minutes a turn, to be timed. To keep each player count close to the target, the number of rounds now depends on player count, which also ends the game at a fixed round rather than on a condition in the game state. At 4 players each player now gets 8 × 3 = 24 actions instead of 30, so check with the component budget that 24 still fill enough contracts.

| Count | Rounds | Length (1.75-minute turns, 1-minute phases) | Wait between turns | Market size | Ganging up | Best or weak |
|---|---|---|---|---|---|---|
| 2 | 10 | 10 × 2 × 1.75 + 10 = 45 min | 1.75 min | 4 | none | test |
| 3 | 9 | 9 × 3 × 1.75 + 9 ≈ 56 min | 3.5 min | 5 | two against the leader possible; fixed end helps | test |
| 4 | 8 | 8 × 4 × 1.75 + 8 = 64 min | 5.25 min | 6 | — | best (built for it) |
| 5 | 7 | 7 × 5 × 1.75 + 7 ≈ 68 min | 7 min | 7 | — | weak unless the wait is filled |

**Finding 3 (calculation, then judgement).** Before the changes, the wait at 4 players was 3 × 2.5 = 7.5 minutes and at 5 players 4 × 2.5 = 10 minutes. After them it is 5.25 and 7. Fewer rounds keep 5-player length close to the target, but not the wait between turns, which still grows with each player. Add trading on others' turns as a test option at 5, and if it does not help, print "best with 2 to 4".

## 5. Visibility

| What a player needs to decide | Where it is shown | Hidden on purpose? |
|---|---|---|
| own goods and ships | player mat | no |
| others' goods | supply on their mats | no |
| when contracts expire | high-tide marks on the tide track | no (was countdown tokens) |
| district majorities | pieces on the board | no |
| next market cards | deck top | yes |

## 6. Setup

| Placements | Shuffles | Sorts | Supplies | Time | Change |
|---|---|---|---|---|---|
| 24 per mat, 96 at 4 players | 3 decks | goods into 5 piles | one in the middle | 25 min timed | one tray per player with pieces stored in start order; 6 placed on the mat, the rest stay in the tray; start spaces printed on the mat; two half supplies, one at each end of the table; event deck dropped from the first game |

**Finding 4 (judgement).** Estimate about 10 minutes of setup with the changes, to be timed. Even then, setup plus 64 minutes of play exceeds 60; the box should state the length for 4 players without setup, and the test should check whether groups accept 10 minutes for an hour of play.

## 7–8. First turn and tests

Each player starts with one contract they can fill in two turns, so everyone has a short-term goal and can score early. The first game drops the event deck.

Test plan: two tests at each player count from 2 to 5, timing setup, every turn, each phase between rounds and teardown; log forgotten or wrong steps and every rules question; then one blind test at 4 players with the written rules only.
