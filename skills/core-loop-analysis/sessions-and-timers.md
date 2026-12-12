# Sessions and timers

How to fit a game's session loop to the time players actually have, and how to check real-time timers (build queues, chest unlocks, energy, scheduled moves) for how often they ask players to come back. It applies most to mobile and other play in short gaps, but the arithmetic holds anywhere. Selling ways to skip a timer is reviewed in `monetization-review`; time-limited events and daily obligations across a season are in `live-content-plan`; time-gated stocks as resources are in `economy-model`.

## What the sources support

Developer statements and one live experiment notice. None reports a controlled comparison of session or timer designs.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Andrew 2012 (PocketGamer.biz; read) | an interview with Anna Marsh, design director at Lady Shotgun Games | mobile play may come in bursts of about 30 seconds, against at least 30 minutes on a console; pacing and how progress is saved must be scaled to that burst | measured session lengths |
| MCV staff 2016 (MCV/DEVELOP; read) | an interview with Ron Carmel, co-developer of *Subterfuge* | the team set out to minimise how many times a day a player must check in; the game is meant to be played about two minutes at a time inside matches of six to nine days; players queue orders ahead (Carmel usually has about 24 hours queued); push notifications tell players when something happens so they need not keep checking; a deterministic game lets players plan ahead; the match length was chosen after a four-week match of another game left Carmel too tired to play again for a year | that fewer check-ins improved retention (the article gives about 20% still playing after a month, with nothing to compare it to) |
| Minotti 2022 (GamesBeat; read) | an interview with Ben Brode, head of Second Dinner, on *Marvel Snap* | an average match of about three minutes, about five if both players use the full time on every turn; both players choose at the same time, which removes waiting; short matches let decks be small (12 cards) | measured retention or session counts |
| Jimenez 2022 (PC Gamer; read) | Ben Brode on *Marvel Snap* | matches last six turns; the team tested five, six and seven turns and skipping the first turn, and chose six as the balance between fast games and room for combos | why six beat the others in numbers |
| Supercell 2025 (Clash Royale blog, "Chest experiment: King Tower levels 1-9"; read) | Supercell's notice of a live experiment | for newer players only, Golden, Magical and Giant chests are removed, Silver and Wooden chests unlock instantly and Crown chests take 24 hours, with total reward value kept the same; the team says new players' expectations may differ from those of the game's first players, and that the results will guide changes | the results, which the notice does not report |

## Procedure

1. **Describe the windows players have.** When and for how long they can play (a 30-second wait, a 3-minute commute, a 25-minute evening), from research or stated as assumptions. Different windows suit different parts of the game.
2. **Measure the smallest complete session**: from opening the game to a point where stopping loses nothing. Include loading and menus. If it is longer than the shortest target window, find what can be cut or made pausable. For saving on quit and what stopping loses, see `difficulty-matrix` ([saving](../difficulty-matrix/saving.md)).
3. **Decide what an interruption costs.** For each activity: can it be paused, is progress saved mid-way, and does a live opponent lose or win if the player leaves? Activities that cannot survive an interruption belong in the longer windows.
4. **List every real-time timer**: what it gates, its length, how many run at once, and whether work can be queued behind it.
5. **Count the check-ins each timer asks for.** For a player awake about 16 hours who checks in a given number of times, how much of each timer's capacity sits idle? The difference in output between a player who checks often and one who checks a few times is the pressure the timer creates.
6. **Choose the check-in target** (for example "three times a day gets full output") and set timer lengths, queue depth or overnight caps to meet it. Notifications can replace checking, but each one is a request for attention.
7. **Check timers for new players separately.** Waits that suit long-time players may stop a newcomer's first sessions cold.
8. **Plan what to measure** (`telemetry-plan`): session lengths by player group, sessions per day, sessions abandoned mid-activity, and timers left finished but unopened. Do not claim a timer change improved retention without a comparison.

## Worked example: *Tidepool Keep*

Synthetic. *Tidepool Keep* is a mobile harbour builder. Each of two builders works one 4-hour job at a time, with no queue. A raid on another player's harbour averages 3 minutes and cannot be paused. Target players have about 3-minute windows on a commute and check in three times a day, at 08:00, 13:00 and 21:00. The team's target: three check-ins a day should give full output.

**Finding 1 (calculation).** With three check-ins, a builder works 08:00–12:00, 13:00–17:00 and 21:00–01:00: 12 hours busy in 24, or 50%. A player checking at 08:00, 12:00, 16:00 and 20:00 keeps a builder busy until 24:00, 16 hours or 67%. Checking more often gives a third more output, so the timer pushes players to check in more than the target.

**Finding 2 (calculation).** Let each builder queue three jobs (12 hours of work). After each check-in the queue holds up to 12 hours of work. The longest gap is overnight, 21:00 to 08:00, and the 11 hours left at 21:00 (3 on the running job plus two queued) just last until 08:00, so the queue never runs dry: three check-ins give 100%, and a fourth gives nothing. The timer now meets the target. The same total output takes fewer check-ins, as *Subterfuge*'s queued orders did.

**Finding 3 (judgement).** A 3-minute raid that cannot be paused fills the whole commute window and is lost if the train arrives. Either make a shorter activity (collecting and queuing builds) the main thing in short windows, or make the raid's opening phase short enough to finish in about a minute, as *Marvel Snap*'s team tuned match length by testing turn counts.

**Finding 4 (judgement).** New players reach the first builder's 4-hour wait in their first session. Test a shorter first build for new players, as Supercell tested faster chests for its newer players, and measure first-week return rather than assuming it helps.

## Sources (paraphrased, not quoted)

- Keith Andrew, "Mobile devs need to scale for '30 second bursts' of play, says Lady Shotgun", PocketGamer.biz, April 17, 2012 ([article](https://www.pocketgamer.biz/mobile-devs-need-to-scale-for-30-second-bursts-of-play-says-lady-shotgun)). Read.
- MCV staff, "We wanted to minimise the number of times per day a player has to check in", MCV/DEVELOP, August 2, 2016 ([article](https://www.mcvuk.com/we-wanted-to-minimise-the-number-of-times-per-day-a-player-has-to-check-in/)). Read.
- Mike Minotti, "Ben Brode bets super speed will make Marvel Snap stand out", GamesBeat, June 1, 2022 ([article](https://gamesbeat.com/ben-brode-bets-super-speed-will-make-marvel-snap-stand-out/)). Read.
- Jorge Jimenez, "Former Hearthstone boss says Marvel Snap is going to be the 'biggest card game of all time'", PC Gamer, October 17, 2022 ([article](https://pcgamer.com/former-hearthstone-boss-says-marvel-snap-is-going-to-be-the-biggest-card-game-of-all-time)). Read.
- Supercell, "Chest experiment: King Tower levels 1-9", Clash Royale blog, January 15, 2025 ([post](https://supercell.com/en/games/clashroyale/blog/news/chest-experiment-king-tower-levels-1-9)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
