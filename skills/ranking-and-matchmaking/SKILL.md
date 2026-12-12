---
name: ranking-and-matchmaking
description: Design or review how a competitive or co-operative game estimates skill and forms matches - the hidden skill estimate and its uncertainty, new and returning players, parties playing against solo players, the trade between match quality and waiting time, what players can do to move their rating, and the rank players see. Use when setting up ranked play or skill-based matchmaking, when players complain about unfair matches, long queues or smurfs, or when a visible rank and the matchmaker disagree. Who plays with whom socially is social-play-design.
---

# Ranking and Matchmaking

A matchmaker makes a guess about each player's skill and uses it to build matches that are close enough and quick enough. This skill specifies or reviews that guess, the matches it builds, and the rank players see. It does not choose an implementation library; it states what each choice does to players. Design only.

## Inputs

- Format: one against one, teams (size), free-for-all; match length; whether draws happen.
- Population: players searching by hour and region, if known; the spread of skill.
- Parties: allowed sizes, and whether parties meet solo players.
- What ratings are for: matchmaking only, a visible rank, seasons, rewards, tournaments.

## Procedure

1. **Separate the estimate from the display.** The matchmaker needs a skill estimate with its uncertainty; players see a rank, tier or points. Decide what each is for and whether they can differ. A visible rank that rewards anything other than skill (play time, streaks) will drift from the estimate; say so to players or keep it out of matchmaking.
2. **Choose how skill is estimated, and keep the uncertainty.** Elo-style ratings track one number. Glicko adds a ratings deviation, the uncertainty of the rating, which falls as games are played and rises during inactivity. TrueSkill models skill as a mean and a deviation, and handles teams and more than two sides. Whatever the method, a new player's estimate is very uncertain: in Glicko a new player is 1500 with a deviation of 350, so the 95% interval runs from about 800 to about 2200.
3. **Plan the first games.** How many matches before the estimate is good enough to show or to reward? Where do new players start, and against whom? In TrueSkill 2's data, players with few games were rated too high; a starting point that is too high gives new players a run of losses.
4. **Account for parties.** In TrueSkill 2's data, players who queued together won more often than the sum of their skills predicted, and more so in larger groups. Options: add a party bonus to the estimate, match parties against parties, or limit party size. Each costs something: a bonus needs data, the others shrink the pool and lengthen waits.
5. **Trade match quality against waiting time.** Define quality (for example the predicted chance that the stronger side wins). For each skill band and hour, estimate how long it takes for enough players to arrive inside the band. Players at the extremes and at quiet hours wait longest. Decide how the band widens with time waited, how far it may widen, and what players are told while they wait. When matches need fixed roles, the scarcest role sets the wait for everyone: see `social-play-design` ([team roles](../social-play-design/team-roles.md)).
6. **Check what players can do to move their rating.** List every statistic that feeds the rating or the visible rank, and what a player could do to inflate it: padding kills, quitting before a loss, stopping play to protect a rank, playing on a new account (smurfing), choosing opponents. TrueSkill 2's authors give a principle: the more control a player has over a statistic, the less weight it should have. Decide how quitting counts.
7. **Design the visible rank.** Tiers, promotions, decay, season resets. Show a conservative estimate where precision matters (TrueSkill's leaderboard used mean minus three deviations). Check that a promotion cannot be earned while the matchmaker still considers the player uncertain, unless that is intended. For how the visible rank follows the estimate, placements, demotion, tier mapping and season resets: [visible-ranks.md](visible-ranks.md).
8. **Plan how to check it.** Compare predicted with actual win rates for new players, parties, quitters and each skill band; record waiting time by band and hour; read complaints against those numbers (`telemetry-plan`). Prediction accuracy alone does not show that players find matches fair.

## Output

1. Purpose of the estimate and of the visible rank, and how they relate.
2. Estimate: method, starting values, how uncertainty is used, first-games plan.
3. Parties: rule and cost.
4. Quality and waiting: band rule over time, cap, and a table `band | hour | expected wait | widest gap allowed | predicted win chance at that gap`.
5. Incentive list: statistic, what a player could do, response.
6. Visible rank rules and the checking plan.

Worked example: [example.md](example.md).

## Pitfalls

- Showing a precise rank for a player the system knows almost nothing about.
- Averaging party members' ratings and treating the party like solo players.
- Tuning the band for peak hours and middle skill, then finding top players waiting ten minutes at night.
- Rewarding a statistic players control directly, then calling the behaviour it creates cheating.
- Judging the matchmaker only by overall prediction accuracy.

## Sources (paraphrased, not quoted)

- Mark E. Glickman, "The Glicko system" ([pdf](https://glicko.net/glicko/glicko.pdf)) and "The Glicko-2 System for Rating Players in Head-to-Head Competition" ([page](https://www.glicko.net/glicko/glicko2.html)). Glicko description read: the ratings deviation as uncertainty, 1500 and 350 for unrated players, the 95% interval, deviation rising with inactivity and falling with games, uneven rating changes that depend on both players' deviations, a suggested floor on the deviation, and Elo as a special case. Glicko-2 introduction read only.
- Ralf Herbrich, Tom Minka & Thore Graepel, "TrueSkill: A Bayesian Skill Rating System", *Advances in Neural Information Processing Systems* 19, 2006 ([pdf](https://papers.nips.cc/paper_files/paper/2006/file/f44ee263952e65b3610b8ba51229d1f9-Paper.pdf)). Read: skill as mean and deviation, team performance as a sum, match quality from draw probability, the conservative leaderboard estimate, comparison with Elo on Halo 2 beta data, and the authors' limits (results weaker in small team modes; players can game ratings by stopping play or choosing opponents).
- Tom Minka, Ryan Cleven & Yordan Zaykov, "TrueSkill 2: An improved Bayesian skill rating system", Microsoft Research technical report MSR-TR-2018-8, 2018 ([pdf](https://www.microsoft.com/en-us/research/wp-content/uploads/2018/03/trueskill2.pdf)). Read: parties winning more than predicted, new players rated too high, quitting as evidence, the principle that statistics players control should count less, Halo 5 evaluation (68% against 52% prediction accuracy on their test protocol, which was also used during development), and use in Gears of War 4 since 2016.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
