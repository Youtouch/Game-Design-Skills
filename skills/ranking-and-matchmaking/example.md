# Worked example: ranked 3v3 for *Kilnyard*

Synthetic game and numbers. *Kilnyard* is the 3v3 arena brawler from the [ability-kit-design example](../ability-kit-design/example.md): 4-minute rounds, best of five, no draws.

**Proposal.** Ranked play opens at season start. Ratings are Elo-style, starting at 1500. Tiers are 200 points wide, from Bronze (below 1300) to Diamond (1900 and above), and are shown from the first match, so a new player starts in Gold (1500–1699). Parties of up to three can meet solo players; a party's rating is its members' average. The matchmaker only accepts matches within ±100 rating. Each kill adds 2 rank points on top of the win or loss.

Telemetry from the unranked beta (synthetic): ratings are spread roughly normally around 1500 with a standard deviation of 200. Queue entries per minute in the region: about 150 at peak, about 10 at 2 a.m. Premade trios beat solo trios of the same average rating in 62% of matches.

## 1–3. Estimate and first games

**Finding 1 (calculation).** A new player shown as Gold is a guess. With Glicko's starting deviation of 350, a new 1500 player's 95% interval runs from about 814 to 2186, which covers every tier from Bronze to Diamond. Showing a tier from the first match claims a precision the system does not have.

**Change.** Keep a deviation per player (Glicko or TrueSkill). Show no tier until the deviation falls below a threshold the team sets from beta data (for example, after the placement matches it takes for most players to get there), and meanwhile show "placing". Rank new players for matchmaking on their mean, but against opponents whose own estimates are settled, so one uncertain player cannot swing a match for five others.

## 4. Parties

**Finding 2 (observation, beta).** Premade trios win 62% against solo trios with the same average rating, so averaging understates them. This matches the direction TrueSkill 2's authors report for squads.

| Option | Effect | Cost |
|---|---|---|
| A. Add a party bonus to the trio's rating, fitted from beta data | matches stay mixed; predicted 50% becomes closer to real | needs enough data per party size; must be refitted each season |
| B. Trios meet only trios | fair by construction | trio queue at 2 a.m. may be too small to fill |
| C. Allow duos only in ranked | smaller effect | friends in threes cannot play ranked together |

Try A first; keep B as a fallback at peak hours only if A's fit is poor.

## 5. Quality against waiting

A rough model: a match needs six players in the band, and players in a band arrive at (queue entries per minute) × (share of players in that band). The expected wait to collect six is 6 / arrival rate. It ignores players already waiting and parties, so treat it as an order of magnitude.

| Player | Hour | Band | Share in band | Arrivals per minute | Expected wait |
|---|---|---|---|---|---|
| 1500 | 2 a.m. | ±100 | 38% | 3.8 | about 1.6 min |
| 1900 | peak | ±100 | 6% | 9.1 | about 0.7 min |
| 1900 | 2 a.m. | ±100 | 6% | 0.6 | about 10 min |
| 1900 | 2 a.m. | ±300 | 31% | 3.1 | about 2 min |

**Finding 3 (calculation).** The fixed ±100 band gives top players at night about a ten-minute wait. Widening to ±300 brings it near two minutes, but allows a 300-point gap; under the Elo formula the stronger side is then expected to win about 85% of the time (64% at 100 points, 76% at 200).

**Change.** Start at ±100 and widen with time waited, to a cap the team chooses after seeing what players accept; ±200 (76%) is a candidate. Show the expected wait, and offer unranked play while queued. Report the widest gap per match in telemetry.

## 6. What players can do to move their rating

| Statistic | What a player could do | Response |
|---|---|---|
| Kills (2 rank points each) | chase kills instead of the objective; farm a losing team | remove kills from rank points; show kills on the match screen only |
| Quitting a lost match | leave before the loss is recorded | count a quit as a loss, and as weak evidence of lower skill |
| Rank at season end | stop playing to protect it | none needed for the estimate; for rewards, require a minimum number of matches |
| New accounts | experienced players on new accounts beat newcomers | placement against settled opponents (1–3); watch accounts whose results far exceed their estimate |

## 7. Visible rank

Tiers come from a conservative estimate (mean minus two deviations here; TrueSkill's leaderboard used three), so the shown tier rises as the system becomes sure, not only as the player wins. Promotions use the same number, so the shown tier and the matchmaker cannot disagree.

## 8. Checking plan

Predicted against actual win rate for new players, trios against solos, quitters, and each band; wait time and widest gap by band and hour; complaints about unfair matches compared with those numbers. Revisit the band cap after the first two weeks.
