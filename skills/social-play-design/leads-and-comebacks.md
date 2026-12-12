# Leads, snowballs and comebacks

How a lead changes over a match: whether being ahead makes it easier to get further ahead (a snowball, or slippery slope), harder (a catch-up or comeback rule), or neither. Use it for versus modes, races and board-style games, and for single-player games where the player's power grows faster than the opposition's. Design only.

"Positive feedback" and "negative feedback" are the usual names, but they are easy to mix up (Sirlin's point), so this page describes each effect in words.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Adams 2002 | a designer's column with examples from board games, sports and RTS | the problems: too much snowball decides games early and leaves the losers waiting; too strong a catch-up makes the outcome mostly chance; a list of levers | how strong any lever should be |
| Sirlin 2014 | a designer's essay with examples from chess, StarCraft, fighting and puzzle games | lasting, compounding losses as the main cause of games decided early; small effects that wear off or are capped add decisions without deciding games; catch-up needs careful tuning (Mario Kart players avoiding first place) | data on any game; the essay's RTS refund idea is, by Sirlin's own account, untested |
| Riot Phroxzon 2022 | a developer post on League of Legends bounties | a stated aim that a comeback should be earned, coming from the leader's mistakes; the cost that bounties can feel like punishment for winning; players judge leads by what they can see (gold) and miss what they cannot | results: the post says the team is monitoring data but gives none; its "40% or less" for the trailing team's chance is an assumption in the post, not a measurement |
| Abuhamdeh, Csikszentmihalyi & Jalal 2015 | two lab studies in which students played a competitive video game with score margins varied (abstract and press release read) | close games were enjoyed more than wide wins, through suspense, though wide wins felt more competent | that a catch-up rule which makes games close produces the same effect; the studies did not test catch-up rules |

## Procedure

1. **List what a lead buys.** For each way of getting ahead (score, resources, units, map control, levels, information, tempo), write what it lets the leader do next. Mark each effect as **compounding** (it helps win more of the same, with no limit), **capped or fading** (it stops growing or wears off), or **score only** (it counts toward winning but changes no ability, as in basketball).
2. **Compare against counting alone.** Even with no snowball, the side ahead usually wins, because it needs fewer wins. Compute that baseline for your win condition before blaming a rule. Below, a first-to-5 match with even rounds is the example.
3. **Set the target.** Decide, as a team choice, how often the side ahead at a given point should win, and how long a decided game may keep going. No source gives a correct value. Write both down so tests can check them.
4. **Choose levers.** From the sources:
   - limit what a lead buys (no capturing the opponent's means of production; caps);
   - make losses fade (refunds, delayed or temporary penalties, Sirlin's limited slippery slope);
   - give the trailing side a way back that is earned, such as a bounty claimed by beating the leader (Riot);
   - raise the opposition as the player grows, in single-player games (Adams; see `progression-curve`);
   - end decided games sooner (conceding, a victory condition that can arrive early; for long strategy games against AI, see [strategy endgames](../progression-curve/strategy-endgames.md));
   - add chance, knowing it can hurt the trailing side as much as help (Adams).
5. **Key catch-up on the score, not the last event.** A bonus for whoever lost the last round also helps a leader who lost one round. The example shows the effect.
6. **Check the costs.** Leaders who feel punished; players who hold back from leading (Sirlin's Mario Kart point); outcomes that feel random; advantages players cannot see, so a comeback looks unfair (Riot). Say which you accept.
7. **Measure.** This is a practical suggestion, not from the sources: in playtests or telemetry, record the win rate of the side ahead by lead size and match time, and the time from the point where the leader wins more than 90% of the time to the end of the match. Compare with the step 2 baseline (`telemetry-plan`, `playtest-plan-and-report`).

## Worked example: *Kilnyard* round mode

Synthetic numbers. *Kilnyard* is the 3v3 arena brawler used across this library. A new mode is first to 5 round wins. The proposal: the team that won the last round starts the next with **Forged** (+15% damage). In a playtest, the team with Forged won the next round in 62% of 180 rounds. With 180 rounds that figure is uncertain by about ±7 points; at 55% the sweep rate below is still about 9%, so Finding 2 holds across that range.

Model (mine, for illustration): each round is won with a fixed probability given the state; computed exactly over all score paths.

| Rule | P(next round) | Leader at 1–0 wins | Leader at 2–0 wins | Matches won 5–0 | Average rounds |
|---|---|---|---|---|---|
| no rule (baseline) | 50% | 64% | 77% | 6% | 7.5 |
| Forged to the last winner | 62% for last winner | 64% | 75% | 15% | 7.2 |
| bonus to the last loser | 58% for last loser | 64% | 80% | 3% | 7.8 |
| bonus by score | trailing team +10 percentage points per round behind | 55% | 62% | under 1% | 8.3 |

Working: a recursion over (score A, score B, last round's winner) with the round probabilities shown; the last row uses 0.5 + s × (A − B) with s = −0.1, capped at 5–95%. The +10 percentage points per round behind is a hypothetical strength; a real rule's strength has to be measured as Forged's was.

**Finding 1 (calculation).** A 2–0 leader already wins 77% with no rule at all. The team's worry that "games feel decided" is mostly the win condition, not Forged.

**Finding 2 (calculation).** Forged makes streaks, not snowballs: sweeps rise from 6% to 15% and matches get shorter, but a 2–0 lead converts slightly *less* often, because the trailing team gets Forged as soon as it wins a round. If sweeps are the problem, Forged is the cause.

**Finding 3 (calculation).** Moving the bonus to the last round's loser does not help comebacks: it helps a leader who lost one round as much as a trailing team, and a 2–0 lead converts more often (80%). A catch-up rule has to read the score (last row).

**Finding 4 (judgement, to test).** A score-based bonus that is handed out automatically is the kind Riot's post warns can feel like punishment. One option is to make it earned: the trailing team's bonus comes from knocking out the leader's top scorer. Whether players read that as fair is a playtest question.

## Sources (paraphrased, not quoted)

- Ernest Adams, "Designer's Notebook: Positive Feedback", *Game Developer* (formerly Gamasutra), January 4, 2002 ([article](https://gamedeveloper.com/design/designer-s-notebook-positive-feedback)). Read in full.
- David Sirlin, "Slippery Slope and Perpetual Comeback", sirlin.net, August 11, 2014 ([article](https://sirlin.net/articles/slippery-slope-and-perpetual-comeback)). Read in full.
- Riot Phroxzon, "Quick Gameplay Thoughts 2/25: Comeback Mechanics", League of Legends dev blog, February 25, 2022 ([post](https://www.leagueoflegends.com/en-gb/news/dev/quick-gameplay-thoughts-2-25-comeback-mechanics/)). Read in full.
- Sami Abuhamdeh, Mihaly Csikszentmihalyi & Baland Jalal, "Enjoying the possibility of defeat: Outcome uncertainty, suspense, and intrinsic motivation", *Motivation and Emotion* 39(1), 1–10, 2015 ([record](https://scholar.usuhs.edu/en/publications/enjoying-the-possibility-of-defeat-outcome-uncertainty-suspense-a/)). Abstract and a press release read, not the full paper.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
