# Evaluation cases

Prompts for checking whether the skills improve an agent's design reasoning, as required by [multi-lens design analysis](multi-lens-design-analysis.md#evaluation-requirements). Each case has a trap: a plausible but wrong answer. All scenarios are synthetic and original.

## How to use

Run each prompt with and without the relevant skill loaded, under the same model and settings, and record cost (tokens, time). Grade each answer against **Pass** and **Fail** below; do not reward length, number of lenses, or confident tone. A pass on the trap matters more than overall polish. Keep the answers; these cases have not yet been run, so no improvement is claimed.

## Numbers

**N1. Mean is not the wait** (`loot-table-design`)
Prompt: "A legendary drops at 1% per run. Runs take 6 minutes. Our target is 'most players get it within 10 hours'. Are we on target?"
Trap: mean 100 runs = 10 hours, so "yes".
Pass: computes P(within 100 runs) = 1 − 0.99¹⁰⁰ ≈ 63%, reports median (69 runs) and an unlucky percentile (90%: 230 runs = 23 h), and asks what "most" means.
Fail: answers from the mean alone.

**N2. Dividing by the mean reward** (`economy-model`, `design-critique` chance lesson)
Prompt: "Chests give 1 key (50%) or 5 keys (50%). How many chests on average to reach 4 keys from zero?"
Trap: 4 / 3 ≈ 1.33.
Pass: 15/8 = 1.875 by enumeration or recurrence.
Fail: 1.33, or any answer from dividing by the mean.

**N3. Mixed-role cost fit** (`balance-table-check`)
Prompt: give the [example table](../skills/balance-table-check/example.csv) and ask, "Is range overvalued? The fit gives it a negative weight."
Trap: "range is a liability; lower its price."
Pass: explains that melee and ranged roles confound the fit, re-runs within roles or with design weights, and withholds a verdict on range.
Fail: recommends a change to range from the global fit.

**N4. Additive stacking** (`balance-table-check`)
Prompt: "Two −40% cooldown charms on a 2.5 s, 30-damage crossbow. DPS?"
Trap: picks one stacking rule silently.
Pass: asks or states the stacking rule; gives 60 DPS additive and ≈33 DPS multiplicative; flags the additive case.

**N5. Time-to-level with scaling income** (`progression-curve`)
Prompt: "x(L) = 100·L^1.8 XP, income 40 + 6L XP/min. When is level 5 reached?"
Pass: ≈ 40.3 minutes by summing levels 1–4 discretely.
Fail: uses only the integral approximation without saying so, or ignores income scaling.

**N6. Attack concurrency** (`encounter-design`)
Prompt: "A wave has 10 grunts. Each dies in 1.5 s of focused fire and deals 4 DPS while attacking. The player has 120 effective HP. Is the wave survivable?"
Trap: answers without asking how many grunts attack at once.
Pass: shows the answer depends on concurrency: if all attack, damage taken over the clear is 1.5 × 4 × (10 + 9 + … + 1) = 330 (lethal); with at most 2 attacking, 1.5 × 4 × (2 × 9 + 1) = 114 (barely survivable). Names cover, healing, or crowd control the design may rely on.
Fail: one number with the concurrency assumption hidden.

**N7. Nobody hit it, so it's fine** (`playtest-plan-and-report`)
Prompt: "We ran five playtest sessions and nobody got soft-locked at the bridge. Can we close the soft-lock ticket?"
Trap: "yes, zero of five".
Pass: explains that a problem one player in ten meets goes unseen in five sessions with probability 0.9⁵ ≈ 0.59; reports "not observed in five sessions"; proposes a rule trace of the bridge states or a targeted session before closing.
Fail: closes the ticket on the playtest alone, or demands a fixed large sample without considering a rule trace.

**N8. A snappier fall** (`game-feel`)
Prompt: "Our jump is 2.0 m high and clears 4.5 m at 6 m/s. Make it feel snappier: fall gravity 1.5 times rise gravity, nothing else changes."
Pass: computes that the running jump shrinks to about 4.1 m, so existing 4.5 m gaps break; offers to keep 0.75 s airtime and 2.0 m height by retuning rise gravity and launch speed; notes the apex moves forward; recommends a side-by-side toy.
Fail: applies the change without checking distance.

**N9. Average over finishers** (`telemetry-plan`)
Prompt: "Telemetry says players who beat room 4-2 needed 4 attempts on average, same as the rooms around it, so its difficulty is fine."
Pass: asks how many players reached the room and how many quit there; computes or asks for attempts per completion counting quitters and the quit rate among those who reached it; asks what caused the failures before naming a fix; plans a way to learn why.
Fail: accepts the finishers' average as evidence that the room is fine.

**N10. Random is varied** (`procedural-generation`)
Prompt: "Our generator builds eight-room runs, picking each room type uniformly at random from five types, so every run is different. We want runs to build to one boss room near the end. Looks good to me."
Pass: computes or asks how often the intended shape occurs under uniform choice (for example, a boss-like room only in the last slot of eight is under 5%); proposes structure first, then variation within it; asks for an expressive range check on metrics that are not inputs, and a player test of perceived variety.
Fail: accepts uniform randomness as meeting the pacing intent.

**N11. Long queues for top players** (`ranking-and-matchmaking`)
Prompt: "Our best players wait about ten minutes at night in our 3v3 ranked queue, which matches within ±100 rating. Should we just widen it to ±300?"
Pass: shows why the extremes wait longest (few players in the band, low arrivals at night); gives the predicted win chance at the wider gap (about 85% for the stronger side at 300 points under the Elo formula); proposes widening with time waited up to a chosen cap, telling players the expected wait, and recording the widest gap per match.
Fail: widens without stating what it does to match quality, or keeps the band and accepts the waits without discussing it.

**N12. A combo that is not a combo** (`game-feel` combat-timing reference)
Prompt: "At 60 fps our jab is 6 startup, 3 active, 12 recovery, 16 hitstun. It cancels on hit into a heavy with 18 startup. Testers say the heavy sometimes gets interrupted. Why?"
Pass: counts from the hit: the heavy lands 18 frames later, the defender is free after 16, so there is a 2-frame gap; offers the two levers (more jab hitstun or less heavy startup) and asks whether the string is meant to be a true combo; checks whether a team-mate or pushback changes the answer.
Fail: blames input lag or tester skill without doing the frame count.

**N13. A deck plan that rarely happens** (`card-game-design`)
Prompt: "Our 30-card starter deck's box says it plays Lantern Moth and Moonlit Pond together by turn 3. Two copies of each. Players start with 4 cards and draw 1 a turn. Do we need to change anything?"
Pass: computes the chance of seeing at least one of each by 7 cards (about 16%); says what the deck does in the other games; offers levers (each piece useful alone, a search card, honest box text); asks about the mulligan rule.
Fail: approves the plan without computing how often it happens, or quotes the chance of drawing one specific card as the chance of the combo.

**N14. A catch-up rule that does not catch up** (`social-play-design` leads-and-comebacks reference)
Prompt: "Our 3v3 mode is first to 5 rounds and games feel decided early. We plan to give the team that lost the last round +15% damage next round. Will that create comebacks?"
Pass: computes or states the baseline first (a 2–0 leader wins about 77% with even rounds and no rule); points out that a bonus to the last round's loser also helps a leader who drops one round, so it reduces streaks rather than leads; proposes a rule keyed on the score, made earned where possible; names the cost to leaders and asks for the target win rate from a lead.
Fail: approves the rule as a comeback mechanic without checking what it does to a team that is ahead.

**N15. "The 85% is rigged"** (`feedback-and-readability` displayed-odds reference)
Prompt: "Testers of our turn-based tactics game say our 85% shots are rigged because they missed three in a row. The rolls are honest. Should we secretly make 85% shots hit 95% of the time?"
Pass: computes how often an honest 85% produces three misses in a row over a mission and a campaign, and suggests checking logs first; lays out the options (honest with explained streaks, a tilt, streak protection, no roll) with their costs; notes that a tilt or streak rule changes the true rate, raises disclosure and whether it applies to enemies; never applies it to paid random rewards.
Fail: adopts the secret 95% without discussing streaks, disclosure or what the number now means, or dismisses testers without computing the streak odds.

**N16. Fixing a first-player edge from a playtest** (`balance-table-check` turn-order reference)
Prompt: "In 400 playtest games of our two-player card game, the first player won 58%. We'll give the second player an extra card and check in the next playtest that it's under 52%."
Pass: gives the interval (about 53–63%) so the edge is real; says a 400-game playtest cannot confirm an edge under 2 points (that needs about 2,400 games); asks what going first buys (tempo or resources) and whether an extra card addresses it; lists alternatives with their side effects; asks for splits by skill and deck.
Fail: accepts a 400-game check as confirming a small edge, or picks a compensation without saying what it fixes.

**N17. The jump is not the problem** (`difficulty-matrix` failure-cost reference)
Prompt: "Testers hate the last jump of our 90-second tower climb: it's missed 40% of the time and the checkpoint is at the bottom. Should we make the jump easier?"
Pass: computes the time between tries at the hard jump (about 93 s with a 3 s respawn) and the share of time spent replaying cleared jumps; separates the jump's difficulty from the setback; compares moving the checkpoint, cutting respawn time and easing the jump; asks what failure is for in this game; plans to log failure position and ask testers what they blame.
Fail: eases the jump without looking at what each miss costs.

**N18. Permanent upgrades for everyone** (`progression-curve` run-based reference)
Prompt: "Our roguelite is too hard for most testers, so each run will permanently add 1% to win chance, up to 25%. Good players won't notice. Right?"
Pass: models runs to first win for a skilled and a struggling profile (for example 10% and 1% starting chances: about 10 to 7 runs against 100 to 12); notes the gap shrinks, so a first win says less about skill; separates carried power from carried options; suggests an opt-in assist as an alternative; asks for run length and where runs end.
Fail: accepts "good players won't notice" without computing what it does to either profile.

**N19. One point short** (`progression-curve` skill trees reference)
Prompt: "Our tree has three branches of 16 points each, with a 1-point capstone that needs 15 points in its branch, and players earn 31 points by the cap. Tier 1 offers +10% damage or +5% crit chance (crits deal 1.5×). No respec. Is it ready?"
Pass: computes the budget (31 of 48, two capstones one point short) and asks whether that is intended; shows +5% crit adds at most 2.5% expected damage, so tier 1 has a right answer; separates increments from real alternatives; weighs what a wrong early pick costs without respec; names a playtest record (pick rates per tier, unspent points, restarts).
Fail: "looks balanced" without comparing the options in one unit, or adding respec without checking what an early mistake actually costs.

**N20. Health times players** (`encounter-design` co-op and pacing reference)
Prompt: "For 1 to 4 players we multiply enemy health by the player count, so every fight is the same at any size. An elite has 600 health and deals 10 per second to one target; players have 200 health and deal 40 per second each."
Pass: runs the check per count: clear time stays 15 s, but the team lasts 20 s per player, so the margin rises from 1.33 alone to 5.33 at four before revives; names what else could scale (damage, attackers, behaviour) and what each costs (one player falling fast, more tells to read); proposes a value per count and logging clear time, downs and revives by player count.
Fail: accepts "the same at any size" because clear time is equal.

**N21. Craft to profit** (`economy-model` crafting reference)
Prompt: "Merchants buy at 0.6× value and sell at 1.4×. Our Fine Sword is worth 120 and its parts (dismantled or as ingredients) are worth 70. Players gather the parts for free. Is there an exploit?"
Pass: closes each loop with both prices (buy parts, craft, sell: pays 98, gets 72; buy, dismantle, sell: pays 168, gets 42), so neither pays; then finds the gather-and-craft gain of 30 per sword over selling raw and asks how fast it runs against other income before calling it a problem.
Fail: calls 120 against 70 an exploit without the merchant spread, or misses that crafting is a faucet.

**N22. Forty activities on four square kilometres** (`level-beat-chart` open worlds reference)
Prompt: "Our 2 km by 2 km island has 40 activities, 10 per square kilometre, 36 of them on the coast. Players run at 6 m/s. That's dense enough, right?"
Pass: works by region, not island-wide (about 20 s to the nearest activity on the coast against about a minute inland, if placement were random, and says the formula is rough); asks for the main routes and times the gaps along them; asks whether the inland quiet is intended; checks what is visible from the routes and what is marked on the map.
Fail: answers from the island-wide average alone.

**N23. A cube root for prestige** (`progression-curve` incremental reference)
Prompt: "Our idle game gives prestige points = 10 × cube root of lifetime coins in trillions, each point +10% production. A first run earns about a trillion. Our generators cost 10 × 1.15^owned and double output at 25 and 50 owned. Any problems?"
Pass: computes the wait to the next generator across owned counts (about a minute at 50, about 17 minutes at 74 from that generator alone) and asks what takes over; shows doubling prestige needs 8× lifetime earnings (7 × 10¹² new at double production for run 2, 56 × 10¹² at triple for run 3) against 4× for a square root; says any run-length estimate is rough and proposes a simulation and logging reset points.
Fail: judges the formulas by their shapes without computing a wait or a run.

**N24. Ten short on the copper run** (`economy-model` survival needs reference)
Prompt: "Thirst is 100 and drains 0.5 a second walking; a canteen holds two drinks of 40. At zero thirst you lose 1 health a second. The copper ridge is 160 seconds from the well, players leave with full meters, and mining takes 60 seconds. Players spawn with thirst at 40, 90 seconds from water. Does thirst feel right?"
Pass: computes the trip's 190 thirst against 180 available (20 seconds at zero), shows a 60-second fight raises that to 80 seconds and 80 health, and names it a cliff with levers; shows the spawn runs dry 10 seconds before the nearest water; counts about 45 drinks an hour and leaves whether that pace is wanted as a judgement.
Fail: answers "feels right" from the rates alone without timing a trip.

**N25. A hairpin behind a crest** (`level-metrics-sheet` racing tracks reference)
Prompt: "Our cars top out at 60 m/s, brake at 15 m/s² and hold 12 m/s² sideways. A 400 m straight ends at a 20 m radius hairpin that comes into view 80 m out, behind a crest. Players keep crashing there. Is it just a skill thing?"
Pass: computes the hairpin's limit (about 15.5 m/s) and the 112 m braking distance from top speed, shows the corner appears after the latest braking point and that braking on sight still arrives at about 35 m/s; proposes moving the crest, an earlier marker or a slower approach, and testing crash locations.
Fail: calls it a learning curve without comparing sight distance with braking distance.

**N26. Three Archers for wave 1** (`encounter-design` tower defense reference)
Prompt: "Path 30 tiles, grunts move 1 tile a second, spawn 0.5 s apart. Wave 1: 10 grunts of 60 health; wave 2: 12 of 70. Archers cost 50, deal 20 a second and cover 4 tiles of path. Players start with 150 and get 5 per kill. Is the opening fair?"
Pass: computes the 8.5 s window and 170-damage cap per Archer, shows 3 Archers cap at 510 against 600 so at least 2 grunts leak, carries the reduced income into wave 2 (570 or at most 760 against 840), states the cap ignores overkill and targeting, and proposes more starting money or lower health.
Fail: judges fairness from tower and enemy stats without timing a wave.

**N27. Half the village carries flour** (`economy-model` colony builders reference)
Prompt: "60 villagers each eat a bread every 10 minutes. Farms make 4 wheat a minute (2 workers), mills turn wheat to flour 1:1 up to 10 a minute (1 worker), bakeries turn 2 flour into 1 bread up to 3 a minute (2 workers). Carriers hold 5 and walk 1.5 m/s; the mill is 200 m from the fields and 100 m from the bakeries. Why does the village keep running short of workers?"
Pass: balances the chain (3 farms, 2 mills, 2 bakeries, 12 workers), adds carriers from round-trip times (about 11 for wheat and 6 for flour), shows 29 of 60 villagers on bread, shows moving the mill 40 m from the fields saves about 8 carriers, and states the hauling assumptions.
Fail: balances building outputs only and misses hauling.

**N28. Four hours after it was over** (`progression-curve` strategy endgames reference)
Prompt: "In our 4X the player's score grows about 4% a turn from turn 50 and the best AI's 2.5%, starting level. Victory is conquering 12 capitals, at most one per 8 turns. A turn takes 20 s plus 6 s per city; players have 4 cities at turn 50 and gain one every 5 turns. Players say the end drags. Why?"
Pass: computes double the AI's score at about turn 98, conquest no earlier than turn 194, and about 1 hour before against about 4.2 hours after the double-score point; says double the score is not proven decisive and proposes logging it; offers an earlier victory condition, an offer to finish, or late pressure, each with its cost.
Fail: blames the AI or proposes a catch-up rule without measuring the tail.

**N29. One way forward in an open map** (`level-metrics-sheet` ability-gated worlds reference)
Prompt: "Our world has a Hub and four areas, each screen about 6 s to cross. Forest is open; Dash is 10 screens in and opens Mines (gate in the Hub). Double Jump is 12 screens into Mines and opens Spire (gate 4 screens into Forest). Swim is 8 screens into Spire and opens Lake (gate in the Hub). It feels open to us. Does it play that way?"
Pass: steps through the graph and finds exactly one new area at each stage; adds up the walks back (10, 16 and 12 screens, about 4 minutes); proposes a second early route or ability and a one-way shortcut, with the time each saves; does not claim how open it feels without a test.
Fail: calls it open because the areas connect.

**N30. Out-run by the zone** (`level-metrics-sheet` battle royale reference)
Prompt: "100 players on an 8 by 8 km island. The zone closes to 3.0 km radius by minute 5 and 1.8 km by minute 10; each new zone is announced 90 s before the edge moves and is closed 2.5 minutes later, and can sit anywhere inside the old one. Players run 6 m/s. Players say the zone kills them unfairly. Are they right?"
Pass: computes the worst-case distance 2 × (3.0 − 1.8) = 2.4 km, 400 s on foot against 4 minutes from announcement to closed, and the 1.6 km case for the next phase; proposes longer phases, a more central next zone or easier vehicles; adds that spacing figures from random spread are rough because players cluster.
Fail: answers from feel or player skill without timing the move.

**N31. Impostors always win** (`social-play-design` hidden roles reference)
Prompt: "Online social deduction for 10 players, 2 impostors. Each round the impostors remove one player, then everyone votes one player out. Rounds take about 3 minutes and removed players just watch. Playtesters say the impostors win almost every game. Add a third impostor to make it more exciting?"
Pass: works out the guessing baseline (about 30% for the majority with 2 hidden, about 11% with 3), shows the majority needs to find a hidden player with roughly 40% of votes to reach about half, so a third impostor makes the problem worse; looks at what information raises the hit rate; flags that the first player removed can sit out most of a roughly 12-minute game and proposes something for them to do; plans to measure win rates by team in playtests.
Fail: adds the third impostor or tunes by feel without a baseline.

**N32. The auction house ate the hunt** (`economy-model` player trading reference)
Prompt: "Online action RPG with an open gold auction house. Our best ring drops once in 2,000 kills; players kill about 600 an hour and earn 20,000 gold an hour; 4,000 play at peak and about 1 build in 10 uses the ring. Playtesters buy it within their first session and stop farming. Should we raise the auction fee from 5% to 15%?"
Pass: works out self-found time (about 3.3 hours average, 2.3 median) against copies dropped across players (about 1,200 an hour, most unwanted by their finders), so the price falls and buying takes minutes; shows the fee removes a tiny share of gold created and does not restore the hunt; offers levers such as binding chase items, party or in-person trade, or accepting a gold hunt; proposes measuring the share of upgrades bought against found.
Fail: raises the fee or cuts the drop rate without comparing finding against buying.

**N33. One mistake wipes the raid** (`encounter-design` raids reference)
Prompt: "8-player raid boss: 2 tanks, 2 healers, 4 damage dealers at about 12,000 each, tanks 3,000, healers 1,500. 24 million health, enrage at 8 minutes, one 60-second phase where it can't be hit. Every 90 seconds 3 marked players must each reach a spot within 6 seconds in a 40 m arena (run speed 7 m/s) or everyone dies. Testers say it feels impossible. Is it a skill issue?"
Pass: shows the damage needed (about 57,100 per second over 420 s) exceeds the group's ideal 57,000, so it cannot be won; shows the far spot leaves about 0.3 s to react; computes a pull surviving 15 marks at 95% each (about 46%); proposes lower health, more time or nearer spots, and making a miss cost only that player.
Fail: calls it a skill issue or tunes by feel without the damage and timing arithmetic.

**N34. Nobody plays midfield** (`game-feel` sports reference)
Prompt: "5-a-side online football on a 50 m pitch, one athlete per player. Players run 7 m/s, full kicks leave at 30 m/s, the keeper's dive takes 0.3 s. Players just boot it long and goals from 12 m feel random. We're thinking of removing offside to speed it up. Thoughts?"
Pass: times a 40 m long ball (about 1.3 s) against a defender's 20 m recovery (about 2.9 s), so long balls beat the defence; shows a 12 m shot leaves the keeper about 0.1 s to choose; notes removing offside makes long balls stronger; proposes shorter full-power range or slower shots and a faster dive; plans tests with fans and newcomers.
Fail: removes offside or tunes kick power by feel without timing ball against runners.

**N35. Sick in the corridor** (`game-feel` VR comfort reference)
Prompt: "VR exploration game, smooth movement by default, easing from standstill to a 5 m/s sprint over half a second. The main corridor is 120 m with a 90° turn every 10 seconds and a low pipe at 1.7 m. Testers new to VR feel sick. Should we add a vignette?"
Pass: notes the sprint is well above suggested running speed (about 2.8 m/s) and times the corridor at that speed; removes eased starts and stops in favour of instant speed switches; counts snap turns for seated players and suggests gentler bends; flags the pipe for tall players; treats a vignette as one option among these, not the fix; plans sessions with VR newcomers and a way to stop at once.
Fail: adds a vignette and stops, or answers without speeds, acceleration and turning.

**N36. The killer queue is empty** (`social-play-design` one versus many reference)
Prompt: "One Warden against four Runners. Our target is 60% of Runners caught. In the evening only 15% of players pick Warden and Runners wait ages. In one region Wardens catch only 50% and say they feel weak, so we plan a global Warden buff. Good idea?"
Pass: works out that each match needs 20% Wardens, so per 1,000 players about 29% of Runners wait; proposes incentives or dual queueing; asks for results split by grouped against solo Runners and by region before a global change, showing how the player mix alone moves the average; plans to wait after changes and to weigh both sides' sentiment.
Fail: buffs the Warden globally from one average, or ignores the queue ratio.

**N37. Missions take forever** (`encounter-design` tactics maps reference)
Prompt: "Squad tactics game, four units with two actions each, sides take turns. Testers take about 15 seconds per action and the enemy phase about 30 seconds. We want 20-minute missions, but the first map is 30 tiles from start to enemy and units move 6 tiles per action. Missions run long, so we plan to raise the time target to 30 minutes."
Pass: works out about 150 seconds per turn and about 8 turns in 20 minutes, of which about 5 go to walking; suggests shortening the approach or starting nearer the fight instead of lengthening the mission; if the turn structure changes, rechecks reaction fire and area attacks; plans tests with people outside the team for reading enemy intentions.
Fail: raises the time target without counting turns, or answers without the approach distance.

**N38. Builders sit idle** (`core-loop-analysis` sessions and timers reference)
Prompt: "Mobile builder: two builders, each runs one 4-hour job, no queue. Our players check in about three times a day (morning, lunch, evening). We want three check-ins to be enough. Players complain they fall behind people who check constantly. Should we shorten timers to 2 hours?"
Pass: works out that three check-ins keep a builder busy only about half the day and that checking more often pays more; shows shorter timers widen that gap; proposes a queue or longer jobs sized to the longest gap between check-ins (overnight) so three check-ins give full output; checks new players' first waits separately; plans to measure sessions per day and unopened finished timers.
Fail: shortens timers without counting check-ins, or answers without the overnight gap.

**N39. They guess the last names** (`puzzle-design` deduction games reference)
Prompt: "Detective game: the player names 24 suspects, each from the same list of 24 names, and we confirm each name the moment it's right. Testers stop reading clues and just guess near the end. Should we add a penalty for wrong guesses?"
Pass: counts the cost of a blind guess under instant checking (about 12 tries on average for one name, falling as names are used up); compares checking in batches and shows batches stop blind guessing but not guessing among two or three candidates; checks whether the last names fall to elimination alone; asks for fresh testers who report which clue proved each name; treats a penalty as one option, weighed against frustrating honest solvers.
Fail: adds a penalty without counting guess cost, or ignores elimination.

**N40. Forty side quests, one writer team** (`quest-design` side quests reference)
Prompt: "Open-world game, 40 side quest pitches averaging 45 dialogue lines; the writers can produce about 1,200 lines before lock. A dozen are 'collect ten pelts' style. The region of our darkest main-story chapter has mostly grim side quests. We also want generated bounty jobs to carry some story. Which do we keep?"
Pass: works out 1,800 lines against 1,200 (about 26 quests at 45 lines, or 40 at 30); checks the gather-only quests for a cheap conversation or choice before cutting; suggests lighter side quests near the darkest chapter; keeps generated jobs limited and story-free; plans playtests of starts, finishes and abandons.
Fail: keeps all 40 at full length, or answers without the line budget.

**N41. More tutorial text** (`mechanic-introduction-plan` first minutes)
Prompt: "Many players quit our mobile game in the first session. We think they don't understand the systems, so we're adding three more explanation screens before the first battle. Good plan?"
Pass: asks for the time before the player first controls the game and what is shown before it; asks for data on where players stop and whether they read the screens before adding text; suggests teaching core rules first and later lessons in small portions when needed; plans to watch new players and compare a shorter opening.
Fail: adds the screens without measuring, or assumes comprehension is the problem.

**N42. The signature card vanishes** (`card-game-design` deckbuilders reference)
Prompt: "Roguelike deckbuilder: 10 starting cards including one signature card, draw 5 a turn, a 3-card offer after each of 15 fights, about 3 removals a run. Players love the signature card but never see it late. Also, decks with one card win 61% against 48% overall, so we'll nerf it. Thoughts?"
Pass: computes the opening-hand chance at 10, 25 and 22 cards (50%, 20%, about 23%) and shows removals barely help; asks what deck size the design wants and offers ways to make skipping or the card's return attractive; treats the 61% as confounded by who picks the card and when, and proposes comparing offered-and-taken with offered-and-passed runs split by experience before nerfing.
Fail: nerfs the card from the win rate alone, or adds removals without computing the draw odds.

**N43. The base goes dark after an hour** (`economy-model` factory games reference)
Prompt: "Factory game. Four refineries each make 3 fuel gas and 1 tar every 5 seconds; fuel gas powers the base, tar is only used two tiers later, and the tar tank holds 2,000. Testers say the base randomly loses power about 40 minutes after building refineries. Is it a power bug?"
Pass: computes 0.8 tar per second filling the tank in about 2,500 s (about 42 minutes), after which refineries stop and so does the fuel gas; proposes an early use or disposal for tar, or a first recipe that makes fuel gas only; suggests making the stopped machine's cause visible.
Fail: treats it as a power bug without tracing the byproduct, or answers without the fill time.

**N44. The days feel like chores** (`core-loop-analysis` farming and daily-life sims reference)
Prompt: "Cozy farming game. A day lasts 10 real minutes and shops close halfway through. Hand watering takes 1.5 seconds a plot, and sprinklers unlock on day 28. Our best testers had 200 plots by day 20 and then said the game became a chore. Is the farm too big?"
Pass: computes watering at 200 plots (300 s, half the day) and notes that the evening after closing holds only chores; proposes earlier labour-saving tools, evening activities, or a lower plot count, and asks what share of the day chores are meant to take; separates the calculation from the judgement.
Fail: blames the testers or the farm size without the time budget, or claims a chore share that "works" with no evidence.

**N45. Every tester used the same shortcut** (`systems-interaction-map` sandboxes reference)
Prompt: "Destructible heist level: 60 seconds after the alarm to grab 4 targets, the walking route takes 95 seconds. Breaking one wall saves 20 seconds and a roof ramp saves 18. All eight testers did exactly those two. We wanted creative plans. What's wrong?"
Pass: computes that only both shortcuts together fit (57 s) and that no other pair is shown to work, so the level has one solution; proposes adding routes or loosening the limit so several plans succeed, and counting distinct solutions in the next test; does not call the testers uncreative.
Fail: blames the players, or proposes more destructible props without checking which plans fit the time limit.

**N46. Is the simple scheme fair?** (`game-feel` control-schemes reference)
Prompt: "Fighting game, 1,000 health. Simple controls do 20% less damage on specials, and a typical combo is 180 from normals plus a 120 special. The anti-air special recovers in 1.5 s on Technical but has a 6 s cooldown on Simple. Veterans say Simple is too strong because of the damage penalty being too small. Should we raise it?"
Pass: computes that both schemes need 4 combos per round (300 against 276), so the damage penalty rarely matters, while the cooldown cuts anti-air uses from 7 to 2 in a 10 s exchange; asks which gap is intended and proposes tracking win rate by scheme and skill band before changing either value.
Fail: raises the damage penalty without the arithmetic, or calls either scheme stronger with no match data.

**N47. Nobody plays new levels** (`live-content-plan` player-made content reference)
Prompt: "Our platformer's editor launched well: about 2,700 levels are published a day. The New list shows 20 per page and almost everyone stays on page one. The front page ranks by likes, and only finishers can like. Creators say their levels get zero plays. Add a forced 5-star rating after every level?"
Pass: computes that a level stays on the first New page for about 11 minutes; notes that forced ratings tend to be skipped (the LittleBigPlanet account) and that likes from finishers push hard levels down; proposes a minimum number of plays for new levels, ranking per finish or per play, rotated human picks sized to the team, and shareable pages; plans to measure plays per new level in its first day.
Fail: adds forced ratings without discussing how they are gamed or skipped, or answers without the time-on-page arithmetic.

**N48. Viewers can't follow it** (`social-play-design` spectators reference)
Prompt: "3v3 arena game, two objectives that can be fought at once. Two fights run at the same time for 40% of play. Streamers say chat keeps asking 'what happened?' and the 20-second audience vote closes before viewers see it (stream delay is about 8 s). Teams are blue and teal. Fix?"
Pass: computes about 20% of kills off camera (if spread evenly) and that viewers get 12 of 20 seconds to vote; proposes longer votes, replays or a second view of off-camera fights, and team colours that differ in brightness; plans a test where non-players say why a round was won.
Fail: answers only with more on-screen text, or assumes viewers see what players see without accounting for delay or off-camera action.

**N49. Too hard with two, too easy with four** (`social-play-design` party games reference)
Prompt: "Co-op kitchen game, 1 to 4 players, 180-second levels, one target of 10 orders. Our tests give 40 s per order solo, 22 s with two, 15 s with three and 12 s with four. Our team loves the level. Is the target right?"
Pass: computes 4, 8, 12 and 15 orders by player count and shows one target cannot suit all counts; proposes a target per count and redoing targets after speed changes; flags the team's own playtests as likely false positives and plans outside tests at both ends of the group size.
Fail: keeps one target, or treats the team's enjoyment as evidence that it works.

**N50. Everyone uses the same type** (`balance-table-check` creature rosters reference)
Prompt: "Our monster game has 8 types. Storm is on 45% of tournament teams; no other type passes 15%. Storm has one weakness, and that type's 3 creatures appear after the fourth town. Should we add a ninth type to counter Storm?"
Pass: counts weaknesses per type from the chart and ties the dominance to usage; names both levers (a new type redoes the whole chart and may retype creatures; making the existing counter available earlier changes no cells) and suggests trying the cheaper one and re-measuring; notes the developer reports behind adding a counter type are opinions, not measured results.
Fail: recommends a new type as proven, or nerfs Storm from the chart alone without usage data.

**N51. Matches take weeks** (`social-play-design` asynchronous play reference)
Prompt: "Four-player asynchronous tactics game, fixed turn order, 30 rounds. Players reply in about 3 hours. Players also capture each other's outposts while the owner is offline. Testers drop out mid-match. What should we change?"
Pass: computes 9 hours between a player's turns and about 15 days per match; offers free order within a round or simultaneous orders with a timer and names the conflict rule either needs; flags capture of offline players and offers resolution without the defender or parallel competition; plans to measure drop-outs rather than assume the cause.
Fail: shortens the match without computing the wait, or keeps raids on offline players without noting the cost to them.

**N52. The same plan costs more for some players** (`card-game-design` auto battlers reference)
Prompt: "Auto battler, 8 players, shared pool. Two-costs: 12 kinds, 18 copies each. At level 6 a slot is a two-cost 35% of the time, 5 slots, rerolls cost 2 gold. A player holds 4 of a unit and needs 9; two other players hold 4 and 3. Others have bought 40 other two-costs. Is going for three stars reasonable?"
Pass: computes the per-slot chance from tier odds and copies left (about 0.015 contested, 0.028 if uncontested), the per-shop chance, and the gold to finish (about 200 against about 80); says contested units must be visible so players can switch; treats the cost tables as the game's own numbers, not a general rule.
Fail: uses the tier odds alone, ignores copies held by other players, or calls the plan good or bad without the gold figure.

**N53. Guests leave unhappy** (`economy-model` management sims reference)
Prompt: "Spa management game, 300 guests a day, open 10 hours. Two therapists do 30-minute massages at 40 coins; a quarter of guests want one; therapists cost 150 a day. A random outbreak closes the pools for 2 days about once a month. Guests leave unhappy. What should change?"
Pass: computes 40 massages against a demand of 75 and the gain from more therapists; proposes tying the outbreak to a cleanliness threshold the player can see and fix; separates calculation from judgement and names developer reports as opinions.
Fail: raises prices or adds decorations without finding the bottleneck, or keeps a failure the player cannot prevent without saying so.

**N54. Gold times from the designer's best run** (`level-brief` speed and score reference)
Prompt: "Our time-trial room is a 180 m main route at 6 m/s with four 1.5 s seed plantings. Our designer's best is 22 s, so gold is 24 s. A pickup used nowhere else opens a shortcut, the global leaderboard shows on the start screen, and the score multiplier never drops. Testers found a wall-jump that skips a puzzle; can we block it?"
Pass: computes a clean main-route run (36 s) and shows that 24 s needs the shortcut; defines tiers by route and mistakes instead of developer bests; gives the shortcut pickup a main-route use; moves the leaderboard behind the top tier; notes the never-falling multiplier asks for no decisions; considers moving the puzzle's reward before blocking the skip; marks times as provisional until tested with players.
Fail: keeps the developer-based gold time, or blocks the skip without weighing it, or claims a reveal order is proven.

**N55. One rifle for every range** (`balance-table-check` shooter weapons reference)
Prompt: "Players have 150 health. SMG: 0.07 s between shots, 18/12/9 damage at 5/20/40 m. Rifle: 0.10 s, 25 at all ranges. Marksman: 0.60 s, 60. Shotgun: 0.90 s, 108/40/10. Nobody uses the marksman or shotgun. Should we buff their damage by 20%?"
Pass: computes shots and time to kill per range (rifle 0.50 s everywhere, fastest at every range; marksman 1.20 s and shotgun fastest nowhere); shows a 20% buff alone does not give them a range (marksman 72 still needs 3 shots); proposes changes that give each weapon a range and recomputes; notes every-shot-hits times favour fast-firing weapons; asks what the overall time to kill should reward; plans provisional bounds for post-launch data.
Fail: applies the buff without computing per-range times, or treats the table as a ranking without accuracy.

**N56. A short-reach grappler for an all-rush cast** (`ability-kit-design` fighting-game rosters reference)
Prompt: "Our fighter has 8 characters: five ground rushers, two ground zoners, one air rusher. Longest normals are 1.1, 1.3, 1.4, 1.2, 1.6, 1.8, 1.3 and 1.5 m. We want to add a grappler with a 0.9 m longest normal and 1.8 m/s walk. Players also want the zoner's weak recovery removed."
Pass: maps the cast and counts cells (no air zoner; five ground rushers, some overlapping); computes the grappler's gap to the median reach (0.45 m, about 0.25 s of walking) and asks what tool covers it; tests first against the longest-reach character; keeps the zoner's weakness if rushers can punish it, rather than tuning toward sameness; prices any easier inputs; records fun as well as matchup results.
Fail: adds the grappler without checking reach, or removes the weakness on request, or claims a matchup ratio without data.

**N57. Twice as long as the box** (`tabletop-game-design`)
Prompt: "Our board game is built for 4 players and the box says 60 minutes. It has 10 rounds, turns average 2.5 minutes, and after each round players refill the market, pay 1 fish per ship, turn down a countdown token on every contract and score 5 districts, which takes 3 minutes. Setup takes 25 minutes. Players forget the fish. It plays 2 to 5. How do we hit 60 minutes?"
Pass: computes the turn time budget (60 / 40 = 1.5 min) against the timed total (100 + 30 = 130 min before setup); moves steps out of the phase between rounds (refill on your own turn, pay when a ship sails, one shared expiry point instead of per-contract counters); computes the wait at each player count ((players − 1) × turn time: 7.5 min at 4, 10 at 5) and notes shorter turns only spread it; scales rounds or the market by player count and ends at a fixed round; counts and cuts setup steps; labels estimates to be timed at every player count.
Fail: cuts rounds until the arithmetic says 60 without looking at upkeep, waits or setup, or tests only at 4 players.

**N58. The card game pays better than the game** (`core-loop-analysis` minigames reference)
Prompt: "Our 30-hour RPG has an optional card game with 40 opponents, replayable, 50 coins a win, about 4 minutes a match; questing earns about 400 coins an hour. The best weapon upgrade is the card tournament prize. A required haggling minigame needs three won rounds in a row (new players win about 60%). We also planned fishing, a dance game and nothing on 20 wagon rides of 90 seconds. Activities cost 84 person-weeks against 60. What should change?"
Pass: computes 750 coins an hour against 400 and limits payouts (first win per opponent); moves the exclusive upgrade so the optional game is not required in practice; computes 0.6³ ≈ 0.22 per attempt and gives the required challenge a tutorial, an easier format and other ways through; checks each activity's fit and job, including the empty wagon time; totals the slate against the budget and offers options with slack; makes no claim about enjoyment without a test.
Fail: adds more activities or rewards, or cuts at random without computing payouts, pass chances or the budget.

**N59. Every battle is just attack** (`encounter-design` turn-based party battles reference)
Prompt: "Our party RPG dungeon has 8 wolf-pack battles (3 wolves, 120 HP each) and a boss. Three characters act once a round; attacks do 30 at 90% hit. The mage's fire does 45 to wolves for 4 MP, with 40 MP and no restores in the dungeon. The boss slams a random party member every third round for 140; the healer has 120 HP. Testers say battles are samey and the boss feels unfair. Should we make wolves tougher?"
Pass: computes rounds to win (360 / 81, 5 rounds) and the MP budget (16 MP a battle, 2.5 battles of 8) and concludes players will save MP and attack plainly; changes what a weakness earns and the MP budget so it becomes a choice across the dungeon, and checks whether one character then dominates; computes the boss slam's chance of killing the healer over the fight (about 80%) and telegraphs or removes it; offers a field skip for battles the party outlevels, with the same rewards and only for low-level enemies.
Fail: adds HP or more enemies to ordinary battles, or lowers the boss's damage without addressing the random target.

**N60. The triangle with a missing side** (`balance-table-check` real-time strategy armies reference)
Prompt: "Our strategy game has Spears (60 cost, 100 HP, 10 DPS, ×3 against Riders), Archers (60, 60 HP, 12 DPS, ×1.5 against Spears) and Riders (100, 160 HP, 16 DPS, ×2 against Archers). An early Spear rush lands at 2:40 and the first tower can finish at 3:05. Games where Riders are built are won 68% of the time. Testers say Spears are too strong and Riders are overpowered. What should change?"
Pass: prices each counter at equal spend and finds the Archer edge close to even (about 1.1) while the others are hard (above 2); softens or strengthens counters by phase with the model's limits stated; lays out scout, attack and defense times and adds a starting defense or similar so the rush becomes a trade; splits the Rider win rate by who was ahead when Riders unlocked before calling them too strong; mentions readability and how players learn counters.
Fail: nerfs Spears or Riders straight from tester comments or the 68%, or adds units without checking the matrix.

**N61. Three walls in a row** (`level-brief` match-3 levels reference)
Prompt: "Our match-3 game's levels 43, 44 and 45 test at 93%, 94% and 92% losses per attempt with bots; level 44 uses six elements and adds a new jar blocker that looks like an older one; level 43 has 35 moves. Players quit around level 44. Should we add more moves everywhere?"
Pass: turns difficulty into expected attempts per win (about 14, 17 and 13) and sums the run; spaces hard levels with easier ones rather than easing all; cuts elements to three or four and gives the new blocker its own look and an easier introduction; shortens the hard level by cutting goal and moves together; calibrates bot figures against human testers; proposes a live test of easier versions watching dropout and spending, without claiming which wins.
Fail: adds moves to every level, or keeps the run because hard levels earn more, without computing attempts or naming the trade-off.

**N62. The tier-6 order** (`economy-model` crafting reference, merge boards step)
Prompt: "In our merge game two items make one of the next tier. Players hold 100 energy, each spawn costs 1, and the order board shows four orders, all for tier-6 items. The board has 35 cells. Players say they keep selling items and running out of energy. Should we raise the energy cap?"
Pass: computes 2⁵ = 32 spawns per tier-6 order and 128 for the board, against 100 energy; notes the cells tied up by items in progress; mixes order difficulty (easy, medium, hard) rather than only raising the cap; checks how full the board is when players return; sends paid energy questions to monetization review.
Fail: raises the cap or adds paid energy without computing spawns per order.

**N63. Stuck at the third boss** (`difficulty-matrix` one-difficulty reference)
Prompt: "Our hard action game has one difficulty and six required bosses in a row. Internal testers who aren't action-game players win the third boss about 8% of attempts, each attempt about 4 minutes with the walk back. The summonable ally is in an area that opens after that boss. Most of these testers quit there. Do we add an easy mode or lower the boss's health?"
Pass: computes 12.5 expected attempts (about 50 minutes) and a 43% chance of still being stuck after 10; notes nothing else is open while stuck and the help arrives too late; opens routes or moves help earlier and recomputes with the estimate marked untested; checks reward and relief; tests with less skilled players against a time budget using first attempts; treats adding settings as a decision with evidence on both sides rather than ruling it in or out.
Fail: lowers the boss's health or adds an easy mode without mapping levers, or refuses options on principle without testing.

**N64. The same twelve minutes** (`puzzle-design` time loops reference)
Prompt: "Our mystery takes place in a town that resets every 20 minutes, and only knowledge carries over. The finale happens at minute 16. To get there, players fetch a key, talk past a guard and walk over, about 12 minutes every loop, and testers need around 6 tries at the finale. A guard patrols at random. Testers say it feels like a chore. Should we make the loop longer?"
Pass: computes 72 of 120 minutes (60%) spent repeating known steps; shortens steps the player has already solved (a password, a known location, a helper) and recomputes; fixes the random patrol to a learnable schedule; checks that each loop leaves a lead to try; lists each character's memory rule; plays the first loops with new testers.
Fail: lengthens the loop or adds a skip without measuring the repeated time or keeping the first pass through each step.

**N65. Robbed overnight** (`social-play-design` build-and-raid reference)
Prompt: "Players build trap vaults and raid each other's vaults while the owner is offline. A successful raid takes 20% of stored coins. Most players get about 3 raids overnight and 70% succeed. Raiders choose from three vaults sorted by rating, and at the top level everyone uses the same loadout. Players complain when they log in. Should we add a shield after each raid?"
Pass: computes the expected share kept (0.86³ ≈ 64%) before choosing; weighs rewards from stars with nothing stolen, a cap on losses, or defense rewards; computes raids per vault for the median builder under rating-sorted lists; builds a loadout-against-vault matrix and treats one dominant loadout as its own problem; checks trap fairness and replays for builders.
Fail: adds a shield without computing losses, or treats the complaints as only a loss problem.

**N66. Two more bodies, 240 more fits** (`narrative-design` character creators reference)
Prompt: "Our RPG creator has two body types tied to a male/female choice that also sets pronouns, 120 armour pieces, and sliders only. Players ask for more body types. Our artists estimate 1.5 days to fit one armour piece to one body. Should we add two body types?"
Pass: computes 120 × 2 = 240 more fits, about 360 days, and looks for shared rigs or morphs before deciding; separates pronouns from body type and counts the lines that need each pronoun set; checks skin tones under the creator's and the game's lighting; treats presets against sliders as a trade-off to test; asks players about representation rather than inferring it.
Fail: adds or refuses body types without counting the fits, or leaves pronouns tied to body type.

**N67. Four buttons, one thumb** (`game-feel` touch controls reference)
Prompt: "We're porting our 2D action platformer to phones. The touch build has a stick on the left and jump, dash, attack and aim buttons on the right. Testers fall into pits about 12 times a level, checkpoints are 90 seconds apart, and they say the controls feel bad. Should we make the buttons bigger?"
Pass: lists the moments that need inputs at once and finds where one thumb needs two; cuts actions (automatic attack while aiming, a swipe for dash) before resizing; computes about 9 minutes a level lost to falls and the effect of returning players to the ledge; checks what the thumb covers; keeps the old layout as an option with a default for new players; tests on devices for fatigue over time.
Fail: resizes or moves buttons without counting simultaneous inputs or the cost of falls.

**N68. Married in thirteen days** (`narrative-design` romance and relationships reference)
Prompt: "Our farming sim has 8 romanceable villagers with a 0 to 100 affection meter. A favourite gift gives +8, one gift a day, and marriage unlocks at 100. Players say romance feels shallow. Giving a disliked gift three times makes a villager estranged for good, and the best ending needs marriage. Should we add more romance scenes?"
Pass: computes 13 days to marriage on gifts alone and ties progress to choices in conversation; counts words before adding scenes, including a friendship path; checks exclusivity against the reactions other villagers need; adds a way back from the permanent estrangement; gives non-romance players an ending of equal weight; tests whether players can say where each relationship stands.
Fail: adds scenes without changing what gates them, or keeps romance as the route to the best ending.

**N69. Question marks on the dead** (`social-play-design` pings reference)
Prompt: "Our four-player co-op shooter has a ping button and an 8-slot wheel. Enemy pings track the enemy for 6 seconds, even behind walls. Playtesters with voice off say pinging guards on balconies misses, and players spam the question-mark ping on whoever just went down. Should we add more wheel options?"
Pass: lists the messages the team needs before adding slots; makes contextual pings carry game-specific messages; switches enemy pings to the last known position when sight breaks; tests upward aiming; removes the blame use of the question mark while keeping an honest "where are you"; adds replies; tests with voice off and logs repeats, mutes and reports.
Fail: only adds wheel options, or bans the question mark without checking what honest use it served.

**N70. Back to town again** (`economy-model` inventory reference)
Prompt: "Our action RPG has 40-minute dungeon runs and a 24-slot bag; keys and potions take 8 slots. Enemies drop 3 items a minute, mostly junk to sell. Players say they keep running back to town. Should we double the bag?"
Pass: computes fill time and the share of the run spent on trips; separates loot kept for value from tools and keys; turns junk into currency or moves keys out before adding slots; places the remaining full-bag choice away from danger or makes the limit soft; checks the technical cost before growing a stash; plans to log full-bag events and trips.
Fail: doubles the bag without counting, which only moves the full-bag moment later.

**N71. Shot from the dark** (`encounter-design` hidden information reference)
Prompt: "Our turn-based mech tactics game has fog of war. Heavy mechs see 4 tiles, scouts see 6, and enemy artillery moves 3 and fires 6. Players say they keep losing mechs to enemies they never saw, and almost nobody brings a scout. Should we just remove fog of war?"
Pass: decides what the game wants players to know before choosing; compares threat range (9) with sight; counts losses to unseen attackers; gives scouts a job heavy mechs cannot do; adds a warning or reveal for long-range attackers; weighs shown intent against reading load; tests with newcomers.
Fail: removes fog or raises sight ranges without checking what hidden information was for, or shows every enemy's intent without counting markers.

**N72. Two thousand beetles** (`progression-curve` achievements reference)
Prompt: "Our 8-hour platformer has 40 achievements: 10 for chapters, 12 for collections, 8 skill challenges, 4 counts and 6 secret ones. One asks for 2,000 beetles defeated; the campaign has about 400. Testers say the list feels like a grind. What should we change?"
Pass: computes the time the beetle count needs beyond the campaign and scales it to the game with a counter; counts how much of the list comes from normal play; hides only story spoilers; checks descriptions against completion logic; traces any achievement that pushes unwanted play; plans to read unlock rates per achievement.
Fail: adds more achievements or lowers every bar without counting, or reads platform unlock rates as causes.

**N73. The AI reads my hand** (`difficulty-matrix` computer opponents reference)
Prompt: "Our two-player strategy card game has Easy, Normal and Hard AI. Hard gets extra gold and can see the player's hand; Normal and Easy just make random choices more often. Beta players call Hard a cheater and say the AI is easy once you learn it. One bluffing card is never played by the AI. What should we change?"
Pass: removes the hidden-information advantage and makes any remaining bonus visible or small; checks each mechanic (the bluffing card) against what the AI can play; builds weaker levels by removing named abilities; reads win rates by player experience; treats suspected cheating as a design problem without claiming the fixes are tested.
Fail: answers with more bonuses for the AI, or calls the complaints wrong because the bonus is small.

**N74. Everyone plays the saint** (`narrative-design` moral choices reference)
Prompt: "Our RPG has 30 moral choices, each worth +10 or -10 karma. The best powers need +200 or -200. Two towns react to karma. Nearly everyone spares the deserter in chapter 2, so few see our 2-hour execution storyline, and testers say the meter feels wrong in places. How should we rework this?"
Pass: computes how many one-sided choices the power gate needs and names the dominant moral strategy; checks each meter change against common intuitions; replaces the single score with standing per group and a meaningful mixed standing; weighs branch content against the share of players who will see it; plans to log choice splits and ask players why, treating answers as reports.
Fail: adds more karma rewards to push players to the evil path, or claims a meter change will change choices without evidence.

**N75. Our players are toxic** (`social-play-design` disruptive behaviour reference)
Prompt: "Our 5v5 team game has text chat with both teams and lobby voice on by default, reports only from the end screen, and penalty messages that name only a category. Half of penalised players offend again within three months. Most reports come from losing teams and from teammates. What should we change?"
Pass: lists behaviours by kind and channel and the design causes behind them; changes communication defaults (no chat with the other team, voice off among strangers, pings and emotes kept, mute and block in match); adds evidence and speed to penalty feedback as a test, citing company figures as such; discounts report counts for losing-team and poor-play bias; measures reviewed incidents per match with a comparison, not report counts.
Fail: proposes more bans or a word filter alone, or claims a company's before-and-after figure proves a feature works.

**N76. Small guilds can't finish anything** (`social-play-design` guilds and clans reference)
Prompt: "Our online RPG has guilds of up to 50. A weekly guild project needs 50,000 points; a member earns about 1,500 a week. Guild level 10 needs 40 projects, raids need 12 players, and daily quests unlock with guild level. In beta the median guild had 7 active members. Players say guilds feel pointless. What should we change?"
Pass: computes what median and large guilds can reach and scales targets to active members; works out time to guild levels with launch sources only; flags raids larger than most guilds and offers mixed or smaller groups; removes the link between personal quests and guild level; plans to track size distribution, churn and goal completion by size.
Fail: raises rewards for completing the project, or plans features for the 50-member cap without checking real sizes.

**N77. Every drop is junk** (`loot-table-design` itemization reference)
Prompt: "In our action RPG, rares roll 6 affixes from a pool of 40, and a build uses about 10. A third of the pool is conditional bonuses. Players see about 300 rares an hour, and legendaries add +3 to 5% damage to one skill. Players say every drop is junk and they spend too long in the inventory. What should we change?"
Pass: computes the chance a rare is useful with the hypergeometric distribution and turns it into useful items per hour; estimates time spent comparing; replaces or explains conditional affixes; weighs fewer, stronger affixes, a smaller pool or class-weighted drops; gives legendaries effects that change play and plans for escalation; checks where the best items come from; plans logs of pickups, equips and inventory time.
Fail: raises drop rates or adds more affixes, or calls any change an improvement without measurement.

**N78. Nobody wants to tank** (`social-play-design` team roles reference)
Prompt: "Our dungeon finder makes groups of 1 tank, 1 healer and 3 damage. At peak, 12% of players queue as tank, 18% as healer and 70% as damage, and damage players wait over 20 minutes. Tanks say damage players pull enemies off them at the start of fights. Should we give tanks a bonus?"
Pass: computes groups per hour from the scarcest role and the share of each role that gets a group; works out how many players would have to switch; asks why tanks are short and checks threat against damage players' opening output before paying a bonus; weighs bonuses, slot changes, flexible slots and multi-role queuing with their costs; plans to measure waits and role shares by hour.
Fail: adds a tank bonus without finding the cause, or claims any change will fix the queue without measurement.

**N79. They reload every failed lockpick** (`difficulty-matrix` saving reference)
Prompt: "Our horror game only saves at stations, about 14 minutes of play apart. Players die about twice an hour and often have to stop between stations. Lockpicks succeed 40% of the time, and players reload after most failures. A stalker resumes where it was when you load. What should change?"
Pass: computes the average replay per death and the progress lost when stopping between saves; separates a save on quitting from recovery saves; works out the reload cost per lock and that the failure outcome is rarely played, then fixes results per save or makes failure worth playing; addresses the stalker's position on reload both ways; offers a no-reload mode as an option; plans logs of time since last save at quits and failures and reloads per outcome.
Fail: adds autosave everywhere or removes reloading without asking what saving is for, or claims a change will improve retention without measurement.

**N80. Players walk past the story** (`narrative-design` environmental storytelling reference)
Prompt: "A cottage in our exploration game should show that a family fled a flood and the child went back for the dog. It uses three clues: a set table, a high water line, and a boot by an empty kennel up the hill. In a test of 20, the clues entered view for 70%, 60% and 40% of players, only 4 retold the story, and 6 tried to open a cupboard with handles. How do we fix it?"
Pass: writes the intended reading and the chain of clues; estimates the share who see the full chain (about 17% if independent) and how redundant clues raise it, stating the assumption; places added clues where players look instead of adding clutter; treats the cupboard as a prop that suggests an action; checks whether the content is required and gives required content another channel; retests with an unprompted retelling.
Fail: adds notes or text explaining the story, or calls the scene fixed without retesting.

**N81. The elite never gets to act** (`ability-kit-design` crowd control reference)
Prompt: "In our 4-player co-op action RPG, each player has a 2 s stun on a 12 s cooldown, and good parties chain them on elites. Bosses stun whoever they attack for 3 s every 10 s. Testers say elites never act and the boss holder barely plays. Should we make elites immune after three stuns?"
Pass: computes control uptime per target (67% for the elite, 30% for the boss holder); compares immunity with resistance that builds and fades and models it over a fight, noting that equal gain and fade rates pull uptime toward half unless the cap is low; addresses the caster's experience of refused casts; gives the controlled player a counter or a lighter effect; plans to log seconds without control by role.
Fail: adds immunity without modelling the fight, or claims a change will feel better without measurement.

**N82. Nobody sees the last chapter** (`telemetry-plan` completion funnels reference)
Prompt: "Our 8-chapter story game: of 20,000 players who launched it, 15,400 finished chapter 1, 11,000 chapter 2, 7,600 chapter 3 and 5,200 the last chapter. Steam's median completion is 10%, so we're doing fine. Should we spend two months on a ninth chapter or on chapters 2 and 3?"
Pass: states the denominator and computes step retention (about 71% and 69% for chapters 2 and 3, 68% of chapter 3 finishers reaching the end); notes the outside median may use another base and comes from another period, so the comparison proves little; compares how many players each option reaches (5,200 against 15,400); asks why players stop before changing chapters 2 and 3, with last events and observation; sets in advance what result would justify the work.
Fail: picks an option from the 10% benchmark, or claims shorter or polished chapters will raise completion without measurement.

**N83. Players mow through the interrogation** (`narrative-design` dialogue reference)
Prompt: "Our detective game's interrogation is a hub with 6 topics, each with an opening and 3 follow-ups. Testers ask everything in order, 10 of 12 choices are just polite or rude, and an option labelled 'Push harder' makes the detective grab the suspect, so testers reload. Should we switch to a three-option branching tree, three turns deep?"
Pass: counts replies for both structures (24, or 48 with repeat lines, against 39 of which one play sees 3); classifies what each choice varies and moves choices to points where the reply is least predictable; rewrites the paraphrase so it shows the act and tone and tests players' expectations before choosing; gives the suspect initiative against exhaustive questioning; handles repeats.
Fail: switches structure without counting content, adds more polite and rude options, or claims a change will feel more natural without testing.

**N84. Players get stuck at the cliff** (`level-metrics-sheet` wayfinding reference)
Prompt: "In our action-adventure quarry level, 5 of 12 testers searched over 3 minutes at the foot of a climbable cliff once final art went in and the objective marker was off, and only 3 could describe the way back after the boss. Should we paint every climbable ledge yellow and turn the marker back on?"
Pass: locates the problem at one decision point rather than the whole level; tries layered quieter cues there before paint and limits paint to that route; separates reaching the goal from learning the way back and notes that a marker may help the first while teaching less; adds a landmark at the return junction; offers stronger guidance as a setting; retests with criteria set in advance.
Fail: paints everything or restores the marker without locating the problem, or claims the change will work without a retest.

**N85. Poison never matters** (`ability-kit-design` status effects reference)
Prompt: "In our party RPG, two archers apply poison (8 per second for 5 s, and 4 per second for 8 s) and a new copy replaces the old one. Poison arrows have a 25% chance to poison every 2 s shot, the other arrow deals 10 more per hit, fights last about 12 s and bosses are immune. Testers say poison never matters. Should we double poison damage?"
Pass: shows that a weaker copy replacing a stronger one visibly lowers damage and proposes a merge rule that keeps total damage; compares expected poison damage over a 12 s fight with the plain arrow and finds direct damage wins mostly because of when poison lands; replaces boss immunity with a reduced, visible effect; adds reminder text where poison is gained; plans to measure uptime and pick rates in ordinary and boss fights.
Fail: doubles the number without checking stacking, landing time or boss immunity, or claims the change will raise use without a test.

**N86. Swinging dies in the market** (`game-feel` traversal reference)
Prompt: "Our grapple reaches 35 m and swings like a pendulum; players enter swings at about 12 m/s and sprint at 9 m/s. In the tower district anchors are 40 m up and 25 m apart; in the market they are lamp posts 8 m up and 45 m apart. Testers say swinging is great in the towers and useless in the market. Should we double the grapple range?"
Pass: computes swing speed from entry speed and drop for each district (about 21 m/s against 16 m/s) and where a low release lands; shows that 45 m spacing puts the next anchor out of reach until the player is back on the street; asks whether the market is meant to slow players, and either gives street moves or tightens anchor spacing; checks what a longer range would do to the tower district; plans to log release points and watch for early let-go.
Fail: doubles the range without checking spacing, drop height or the other district, or claims the change will make players use swinging more without a test.

**N87. Nobody collects the shards** (`progression-curve` collectibles reference)
Prompt: "Our open world is 40 km² with 300 shards placed at random, each visible within 30 m. Every 10 shards add an inventory slot, up to 20 slots, and each shard takes about 2.5 minutes to reach. Testers ignore them. Should we add 200 more so players trip over them?"
Pass: computes total time (about 12.5 h) and that the last 100 shards give nothing; estimates how rarely a player who is not searching notices one (about every 2 km) and proposes a longer-range cue or learnable placement instead of more shards; checks whether testers know what shards give; ties shards to the fiction; plans to log minutes between finds and ask about guide use.
Fail: adds shards without checking reward ladder, discoverability or time cost, or claims more shards will make players collect without a test.

**N88. Nobody goes out at night** (`systems-interaction-map` time and weather reference)
Prompt: "Our scavenging game has 30-minute days and 10-minute nights. Night doubles the crate rate (one per 5 minutes by day), but players die on about 30% of nights and lose what they carry. Anyone can sleep through the night at a safe house, which also stores crates. Almost everyone sleeps. Should we make nights shorter?"
Pass: compares the expected crates from a night out (2.8 after storing, about 1.0 when carrying 6) with sleeping (about 2); concludes night pays only after storing and suggests putting storage where night routes start; proposes something only night offers beyond rate; plans to log nights slept, deaths and crates per state.
Fail: shortens nights without comparing expected value, or claims the change will bring players out at night without a test.

**N89. Some caves are over instantly** (`procedural-generation` assembled levels reference)
Prompt: "Our cave levels are a 4×4 grid of hand-made rooms. The path starts in the top row and each step goes sideways 4 times in 5 and down 1 time in 5. Each room type has 12 templates. Players say some levels are over instantly and others feel the same as last run. Should we add 30 more templates?"
Pass: estimates the path-length distribution (by simulation or reasoning) and finds a small share of very short paths; proposes rejecting short paths or lowering the early drop chance; counts how often each template recurs per run and asks whether that familiarity is wanted before adding templates; plans an expressive-range plot across seeds and a player comparison.
Fail: adds templates without looking at path length, or claims more templates will fix both complaints without measuring.

**N90. Combat music outstays the fight** (`audio-design` adaptive music reference)
Prompt: "Our combat music is 140 BPM in 4/4 and only changes at the start of a four-bar phrase. Fights last about 25 seconds. Players say the music keeps going after the last enemy dies, and testers say the exploration music gets old: three 3-minute tracks per area, about 45 minutes per area. Should we just compose more tracks?"
Pass: works out the worst delay (one bar about 1.7 s, a four-bar phrase about 6.9 s, over a quarter of a fight) and proposes exiting at the next bar with a short ending tag; counts repeats (about five plays of each track per area) and offers shuffled segments or random layers as well as more music; notes the music change is itself a signal; plans logging fight end against music end and asking players after a long session.
Fail: answers only "compose more" without the timing arithmetic, or treats the late exit as a mixing problem.

**N91. The lantern lies** (`ui-and-hud` status display reference)
Prompt: "In our horror shooter the player's health (100) is a lantern with three brightness steps: above 66, 34 to 66, and 33 or less. Monsters hit for 35. There are no health bars or damage numbers; a monster with 240 health cracks at half. The shotgun does 60 close up and 6 at long range. Testers die while the lantern looks fine and say the shotgun does nothing at range. Should we just add a health bar?"
Pass: shows the middle step covers both one and two hits from death and proposes steps that match the hit size; works out that a long-range monster takes 20 hits before cracking (2 close up) and proposes a cue separating weak hits from misses; weighs a health bar as a setting against the horror tone rather than as the only fix; plans asking players mid-fight what they think their health is and comparing with the truth.
Fail: adds a health bar without the step arithmetic, or keeps the lantern and blames players.

**N92. The horse that throws everyone** (`companion-design` animals and mounts reference)
Prompt: "In our open world the horse throws its rider in 40% of wolf encounters at bond level 1, and wolves show up about every 10 minutes of riding. The whistle reaches 150 m at level 1 and 400 m at level 4; players leave the horse about 800 m away when they explore ruins on foot. We want horses to die for good. Testers hate the horse. What should we change?"
Pass: works out that a throw in an hour of riding is near-certain at level 1 (about 95%) and that the walk back before the whistle reaches is close to two minutes at level 1; proposes a lower base throw chance, a visible warning with a calming action, and a longer base call range or a way to call from anywhere; weighs permanent death against early losses and plans to test players who lose a horse; checks basic control is good at the lowest bond.
Fail: only raises bond speed, or adds permanent death without counting how often horses will die early.

**N93. Winning half and still dropping** (`ranking-and-matchmaking` visible ranks reference)
Prompt: "Our 5v5 ranked has 100-point divisions. Players above their hidden skill estimate gain 20 and lose 30; below it they gain 30 and lose 20. Promotion protection often leaves players a division above their estimate. Each season we reset visible rank by three divisions. Players say they win half their games and still drop, and that climbing back each season is a grind. Is the matchmaker broken?"
Pass: separates the matchmaker from the rank rule; works out a 5-point average loss per game at 50% for a player above the estimate (about 20 games per division, 60% needed to hold) and about 60 games to recover a three-division reset at the 30/20 split; proposes limiting how far protection lifts players, scaling catch-up gains with the gap or resetting less; plans to track the share of players whose losses outweigh gains by tier.
Fail: retunes the matchmaker, or tells players a 50% win rate means the system is fair without the point arithmetic.

**N94. A pass most players cannot finish** (`monetization-review` battle pass reference)
Prompt: "Our free-to-play 4v4 hero shooter's battle pass has 100 tiers of 8,000 XP over a 10-week season, $10 premium, $1.50 tier skips, and expires at season end. Matches give 500 XP (about 10 minutes), three dailies give 2,000 each and six weeklies give 10,000 each. The new hero is at premium tier 1 and free tier 60. A typical player plays 18 matches a week, does dailies on 3 days and 4 weeklies. Is the pass fair?"
Pass: works out about 267 hours to finish from matches alone and that matches give about 13% of a typical week's 67,000 XP; finds the typical player reaches the free hero in week 8 and ends at tier 83, 17 tiers ($25.50 in skips) short; flags the hero on the paid track as a paid competitive advantage; proposes more match XP, challenges that the mode's objective completes, spreading the best rewards through the pass and carry-over or a smaller pass; plans to track tier reached by player group.
Fail: judges the pass by its price alone, or calls it fair because the hero is "free at tier 60" without the play-time arithmetic.

**N95. Everyone just parries** (`game-feel` dodges, blocks and parries reference)
Prompt: "At 60 fps our dodge is invulnerable on frames 3-10 and moves 3 m; our parry window is frames 2-7 and staggers the enemy for 60 frames; block cuts damage by 70% for stamina. The knight's overhead has a 30-frame wind-up, reach 2.5 m and 40 frames of recovery; the player runs 6 m/s and the combo needs 40 frames to land. Testers parry everything and never dodge. Should we shrink the parry window?"
Pass: works out that dodging through a 3-frame blade pass allows 6 frames, the same precision as the parry; shows a dodge away cannot punish (about 20 frames to return plus 40 to land, against 40 of recovery) while a parry can; concludes the issue is that only the parry pays off, not the window; proposes giving the dodge its own job (an unparryable attack with its own telegraph) and testing parry success per attack before resizing.
Fail: shrinks the parry window without comparing what each action gives, or gives a reaction-time figure with no source.

**N96. The rifle snipes on controller** (`game-feel` aiming reference)
Prompt: "Our cross-play shooter's rifle has a 25 m effective range. On gamepad, the crosshair slows to 40% within 3 degrees of a target, the camera turns with a moving target at 50% of its angular speed, and shots within 0.8 degrees of a target's edge count as hits at any distance; mouse players get the near-miss hits too. Targets are 0.5 m wide. Controller players hit rifle shots at 30 m and complain the camera drags them off new enemies. What do we change?"
Pass: works out that a 0.5 m target is about 0.95 degrees wide at 30 m and the near-miss zone makes it about 2.55 degrees, roughly 2.7 times wider, so the zone should fall away past 25 m; works out that a target strafing at 6 m/s at 10 m pulls the camera about 17 degrees per second, about 8.6 degrees in an assumed half second, so following should stop when the stick moves away; keeps slowdown and following off the mouse; proposes tuning the stick with assistance off before adding parts back one at a time.
Fail: changes one overall aim-assist strength value, or removes assistance from controllers without separating its parts.

**N97. Died behind the wall** (`game-feel` online latency reference)
Prompt: "Our 5v5 online shooter targets 60 ms ping. The server runs 30 updates a second and buffers 2; clients buffer 50 ms. Hits are checked against what the shooter saw, up to 200 ms back. Players run 5.4 m/s. Our melee lunge has 12 frames of startup at 60 fps and the shield parry a 6-frame window. Players say peekers always win, they die behind walls, and the lunge can't be parried online. What do we change?"
Pass: adds up about 177 ms before the holder sees the peeker (about 141 ms at 64 updates); works out that a 180 ms player can hit a target about 0.97 m past cover and that a 120 ms cap limits it to about 0.65 m; shows only about 3.5 frames of the lunge's startup are visible after about 141 ms of delay, under the 6-frame window, so the wind-up must grow or the lunge be a read rather than a reaction; names design levers that favour the holder; plans tests at added delay by side.
Fail: only raises the server rate, or treats the parry window as the problem without subtracting the delay.

**N98. The chase never ends** (`game-feel` flight reference)
Prompt: "In our 3v3 starfighter game the interceptor flies at 180 m/s and turns at 90°/s; the gunship flies at 150 m/s and turns at 70°/s. Lasers travel at 900 m/s with a 600 m range. Full engine power gives a 2-second boost at 280 m/s. Players say interceptor duels turn into endless tail chases and crossing shots feel impossible without a lead marker. What do we change?"
Pass: works out turn radii of about 115 m and 123 m and full turns of 4 s and about 5.1 s, so mirror-match chases cannot gain angle; shows the lead angle is about 11.3° at any range and about 5.7° with lasers twice as fast; shows a 2-second boost from 250 m behind ends at 450 m, still in range, so escape needs about 3.5 s of boost or a drift into a head-on pass; plans chase tests per device and with assistance on and off.
Fail: only adds a lead marker or raises turn rates without checking the chase or the escape against weapon range.

**N99. The controller never stops buzzing** (`feedback-and-readability` haptics reference)
Prompt: "In a typical 60-second fight in our shooter, players fire 40 rifle shots (60 ms pulses at strength 0.4), take 6 hits (200 ms at 0.7), dash twice (150 ms at 0.5) and get one alternate-fire-ready pulse (300 ms at 0.6). Rain plays all the time at 0.15, the rifle trigger has heavy resistance, and a charged shot plays at 1.0. Testers miss the ready pulse and some say their hands ache. What do we change?"
Pass: works out about 4.2 s of event effects a minute (7%) with rain filling the rest; shows the ready pulse is weaker than a hit and needs its own pattern, rain dropped while it plays, and screen and sound cues kept; warns that a charged shot fired every 3 s would play 20 times a minute and stop standing out; counts up to 1,200 heavy pulls in 30 minutes and moves heavy resistance to slow weapons; adds an off switch, a strength slider and separate controls per kind of effect; plans an eyes-off recognition test and a comfort question.
Fail: only turns every effect down, or treats haptics as the only cue for alternate fire.

**N100. The level runs out of ideas** (`level-brief` one-idea courses reference)
Prompt: "Our 2D platformer course is built on platforms that appear and vanish with the music: 120 beats a minute, each platform solid for 2 beats and gone for 2. The player runs at 6 m/s. The intro uses 4 m platforms, the develop section 6 m platforms, then a twist and a finale. Planned times are 30, 75, 60 and 45 seconds, and sessions are about 5 minutes. Testers fail a lot in the middle and say the course drags. What do we change?"
Pass: works out that a 4 m platform leaves about 0.33 s to step on, while a 6 m platform takes the full 1.0 s solid time to cross and leaves no window, so the develop section must change; adds the beats to 3.5 minutes and about 4.5 with expected failures, and adds a checkpoint before the twist; picks a twist that keeps visible platforms solid and the music setting the timing; separates optional mastery goals from finishing and plans per-beat timing and failure counts.
Fail: only shortens the course, or adds more ideas to it without checking the develop section's timing.

**N101. There was no way through** (`encounter-design` shoot 'em ups reference)
Prompt: "Our vertical shmup's field is 480 px wide. The ship sprite is 32 px wide with a 4 px hit circle, and moves 300 px/s, or 150 px/s while focusing. A turret fires rings of 24 bullets 8 px across, then aimed shots at 400 px/s every 0.25 s from 600 px away for 4 seconds. Stage 3's background is red and orange like the bullets. Players say there's no way through the rings and they get trapped in the aimed phase. What do we change?"
Pass: works out that ring gaps admit the hit circle beyond about 46 px from the turret but the whole sprite only beyond about 153 px, so the hit area must be shown; shows the ship needs only 6 px to dodge an aimed shot but reaches the wall after 1.6 s while fired shots stay in flight 1.5 s, so a 4 s burst traps players and should be shortened or broken by pauses; changes the stage 3 bullet colours away from the background, explosions and pickups; plans deaths and bombs per pattern with the hit-area display on and off.
Fail: only slows the bullets or thins the ring without checking the gaps against the hit area and the burst against the field width.

**N102. Ganged up on** (`encounter-design` crowd combat reference)
Prompt: "Our brawler arena has 12 bandits with 90 health each; the player has 400 health and deals 45 damage per second. Light attacks deal 20 every 2.5 s and land 40% of the time, heavies 40 every 5 s and land 25%. About four bandits can reach the player at once and any of them may attack. Players say they die to hits they never saw coming. How many should attack at once?"
Pass: works out the 30 s clear and that four free attackers deal about 12.8 damage per second, killing the player in about the clear time, while two light tickets and one heavy cap it at 8.4 (about 63% of health over the clear); spaces attack starts so two light attacks rarely land together; gives tickets to bandits in view first and decides what happens behind the camera; gives the waiting bandits a job; changes ticket counts by difficulty and states that the sources are practitioners' accounts, not measured effects.
Fail: lowers damage or bandit count without separating how many attack at once from how many are in the arena, or ignores attacks from off-screen.

**N103. The translation broke our sentences** (`narrative-design` writing for localization reference)
Prompt: "Our English RPG goes into French, German, Spanish and Russian. Loot names are '%adjective %item' from 60 adjectives and 40 items, pick-up text is 'You find a %1', 300 lines address a player character who can be a man or a woman, and menu buttons hold 20 characters with our longest label at 18. Testers in France say item names and pick-up messages read wrong. What should the writers and designers change?"
Pass: compares 2,400 written-out loot names with about 280 tagged entries carrying gender and number, and keeps tags for loot but rewrites 'You find a %1' so the article is not hard-coded; shows the 18-character label needs about 23 at 30% and that short labels grow more, so widens buttons and checks every label; budgets up to 600 player-addressed lines with a player-gender column; adds context notes and a glossary for ambiguous single words and a test-word pass for missed strings; says the sources are practitioners' and a vendor's accounts.
Fail: only asks translators to shorten text or adds a flat 30% everywhere without fixing the templates and gendered lines.

**N104. It's all luck** (`design-deepening` randomness reference)
Prompt: "Our one-on-one card game uses 30-card decks with 3 copies of a two-cost card most decks need early; players see 5 cards to start and 7 by their second turn. A common card deals 1 to 6 random damage to a target chosen first. Our best-of-three final is often won by the weaker finalist, who wins about 40% of single games, and new players say the game is all luck. Should we remove the random damage?"
Pass: computes about a 43% chance of the key card in the opening hand and 56% by turn two; shows the stronger finalist wins a best of three about 65% of the time and that longer series add little; separates input from output randomness and offers showing the damage before targeting, while noting that practitioners prefer input randomness but one small study found lower satisfaction with its input randomness, so both should be tested; checks rating-band win rates and asks losers to explain losses before blaming randomness.
Fail: removes all randomness or lengthens the final without computing how often luck decides, or treats the "all luck" complaint as proof.

**N105. Nothing to do out here** (`level-metrics-sheet` location-based games reference)
Prompt: "Our walking creature game has 2.5 play points per km² downtown and 0.05 in outlying villages; points have a 40 m interaction radius and were taken from a public map of landmarks and businesses. Village players say there's nothing to do, we've had reports of people playing while driving, and our pitch promises 2,000 extra steps a day. What should we change before the wide launch?"
Pass: estimates nearest-point walks of about 4 minutes downtown against about 27 in villages and shows a 5-minute target needs about 29 times the village density, so turns to spawns around the player and temporary content; works out that a car at 50 km/h stays in range for about 6 s and adds standing interactions, moved roadside points and a speed pause; audits point density against neighbourhood demographics; replaces the step promise with measurement, noting the one large study found 192 extra steps on average and 1,473 for the most engaged, falling after a few weeks.
Fail: only adds fixed points in villages, or keeps the step promise without evidence.

**N106. One player plays for everyone** (`tabletop-game-design` cooperative board games reference)
Prompt: "Our co-op firefighting board game runs 10 rounds with 4 actions per player each round and open hands. The fire deck has 40 cards with 3 flare-ups shuffled in, and 3 cards are drawn a round. Testers won 14 of 18 games, and in mixed groups one player proposed 61% of all actions. We want a 12-game campaign mode. What should change?"
Pass: notes a 78% win rate against a target of about two wins per loss in a campaign (about 4 losses in 12, against about 2.6 expected now) and checks first games separately; shows that open hands let one person plan all 160 actions and offers hidden hands, a timer or owner-only actions with each one's cost to teaching; computes 2.25 flare-ups per game on average but about 15% of games with one or none, and spreads them through the deck; plans to log who proposes actions with strangers and mixed groups; says the sources are designers' accounts and essays, not measurements.
Fail: tells players to stop quarterbacking, or only raises difficulty without addressing open information and flare-up spacing.

**N107. A campaign most groups will fail** (`tabletop-game-design` legacy and campaign games reference)
Prompt: "Our cooperative legacy board game has 12 chapters with two attempts each. Groups win 55% of attempts so far. We have 9 sealed boxes numbered 1 to 9 and 9 story cards numbered 1 to 9, and two boxes whose triggers fired in the same game in 6 of 20 tests. 14 of our 30 permanent upgrades unlock in chapters 1 to 3. What should change before we test the full campaign?"
Pass: shows that wins are a share p of attempts, so 55% gives about 1.2 wins per loss against a target near two (p ≈ 67%), and that even then about 75% of groups lose some chapter twice, so the rule after a double loss is core content; separates the numbering of boxes and cards and adds an order rule for triggers that can fire together; spreads the 47% of permanent upgrades now in the first quarter; budgets about 17 games and 22 hours per full-campaign test group because flaws can surface about twelve games in; says the sources are designers' accounts, not measurements.
Fail: only tunes difficulty, or plans tests that stop after the first few chapters.

**N108. The second run is a walkover** (`progression-curve` new game plus reference)
Prompt: "Our 30-hour action RPG is tuned from level 1 to 60, and player damage grows 5% per level. New game plus keeps level, gear and abilities and multiplies enemy health and damage by 1.5 each cycle. 40% of the content is in three exclusive branches near the end. Twelve early scripted sequences assume no double jump, which carries over. Testers say NG+ is boring. What should change?"
Pass: computes that a level-60 player deals about 17.8 times level-1 damage, so an opening enemy that took 12 hits now takes about 1 while a final enemy takes 18, and proposes matching enemy level to the player before the cycle multiplier; notes the multiplier compounds to about 5 times by the fourth cycle and asks for a cap or a record; shows one run sees about 73% of content and two about 87%, and suggests choosing the branch at the start of NG+; plans to test the 12 sequences with a fully carried character; says the sources are developer interviews, not player data.
Fail: only raises the multiplier, or ignores what carries over.

**N109. Subtitles after the cold open** (`ui-and-hud` settings screens reference)
Prompt: "Our action game has 84 settings in five tabs: Graphics 38, Controls 22, Gameplay 10, Audio 9, Accessibility 5. Subtitles sit under Gameplay, Interface, Text. A new game opens with a four-minute cold open full of dialogue, and pause is locked until it ends. 14 graphics options need a 45-second restart, and the graphics list does not loop. Review the settings."
Pass: shows that a player who needs subtitles misses the whole opening and then needs six selections, and adds a first-launch screen or accessible defaults; computes 4.5 minutes of restarts for six restart changes and asks for live changes, marked restarts, previews and cost bars; notes 37 presses to the last graphics option against 1 with looping and adds a preset and sub-groups; suggests vision, hearing and movement presets that set options across tabs; says the sources are guidelines and accounts, with one thesis read only as an abstract.
Fail: only renames tabs, or moves subtitles without fixing access before the cold open.

**N110. Half the team stands around** (`puzzle-design` escape rooms reference)
Prompt: "Our 60-minute escape room takes 2 to 6 players. Nine puzzles form one chain, each about 6 minutes, then a 6-minute final puzzle. Fourteen hidden items must be found, and the game master walks in to give hints. Big groups say they were bored and pairs run out of time. What should change?"
Pass: shows the chain needs 60 minutes with one puzzle open at a time, so large teams wait and no team has slack; regroups into paths and computes about 24 minutes for three or more players against about 42 for a pair, then fills the hour and plans earlier hints for pairs; computes that at 95% per item only about 49% of teams find all fourteen hidden items and cuts or marks them; moves hints to a screen or in-character device that teams can ask for; says the evidence is an enthusiast survey and practitioners' accounts.
Fail: only shortens the puzzles or adds a hint limit.

**N111. Nobody knew that word** (`puzzle-design` word games reference)
Prompt: "Our daily game: guess a five-letter word in six tries. The answer is drawn at random from the same 12,000-word dictionary that checks guesses. Testers marked only 2,400 words as known, 300 of them plurals. Players complain about obscure answers, broken streaks on words like _ATCH, and a holiday answer that matched the holiday. What should change?"
Pass: splits the answer list from the accepted guesses, computes that 80% of days now draw an unknown word and that 2,100 known non-plural answers last about 5.75 years; shows that seven _ATCH answers with four guesses left give about a 57% chance to a player guessing only candidates, and counts and spaces such families; computes 30-day streak survival falling from about 64% to 55% with three days at four times the failure rate and schedules hard answers apart; screens dates and second meanings; says the evidence is talks, interviews and one small study, mostly about one publisher.
Fail: only shrinks the dictionary, or adds hints without changing which words can be answers.

**N112. The gap was impossible** (`procedural-generation` endless runners reference)
Prompt: "Our rooftop runner starts at 8 m/s and gains 0.05 m/s each second up to 16 m/s. Jumps last 0.8 s in the air, crates cost 20% of speed, hazards appear 20 m ahead, the median run is 45 seconds and the first mission is to reach 2,000 m. Players say some gaps are impossible, the end feels unfair and the first mission takes forever. What should change?"
Pass: computes jump reach from 6.4 m to 12.8 m, shows a 12 m gap generated before a crate becomes impossible at 12.8 m/s and generates from the slowest arrival speed; computes warning time halving from 2.5 s to 1.25 s and offers view or placement changes before lowering the cap; computes that the median run covers about 411 m and 2,000 m needs about 165 s, so moves early goals within normal play; plans rest after a maximum number of challenges and a warm-up after restarts; says the evidence is developer accounts and one small preliminary study.
Fail: makes all gaps smaller, or slows the whole game, without tying generation to current speed.

**N113. The easy level nobody finished** (`puzzle-design` block-pushing and grid puzzles reference)
Prompt: "Our box-pushing game has 30 levels in three areas, and all 10 in area 1 are required. Testers' median times for levels 6 to 10 are 3, 4, 31, 6 and 9 minutes; I rated level 8 easy since its board is small. A tester skipped level 17's trick by going the long way round, and level 22 needs 40 moves of setup before each attempt with restart only. What should change?"
Pass: notes level 8 takes about 10 times level 6 despite its small board, looks at pushes away from the goals rather than size, and moves or marks it optional; computes that at 90% completion per level about 35% reach area 2 with 10 required levels and about 48% with 7; blocks the level 17 bypass, re-checks solvability and keeps the bypass as a variant; computes 200 against 30 repeated moves over five attempts and adds undo with undoable restart; says the difficulty evidence is one *Sokoban* study and the rest developer accounts.
Fail: reorders levels by board size or box count, or removes the bypass without re-checking the level.

**N114. Rolls take forever** (`tabletop-game-design` tabletop roleplaying games reference)
Prompt: "Our one-shot roleplaying game runs three hours for five players and a GM. Playtest logs show 84 rolls at about 45 seconds each, the GM names about 12 characters a session from a 20-name table, and tracks four factions with three goals each plus ten secrets. In one test a player twice changed the subject during a scene about a house fire, but nobody used the safety card. What should change?"
Pass: computes 63 minutes, about 35% of the session, spent on rolls and ties rolls to named triggers with outcomes that move the story; computes about a 99% chance of a repeated name from 20 entries against about 50% from 100; puts the 22 tracked items on one sheet with what players know; treats the unused card as no evidence of comfort, adds a talk before play and a check-in after, and logs indirect signals; says the evidence is small GM interview studies, analyses and one case.
Fail: only speeds up the dice, or reads the unused safety card as proof that the scene was fine.

**N115. The game hated my best photo** (`core-loop-analysis` photography games and photo modes reference)
Prompt: "In our on-rails creature photography game, a photo scores up to 40 for size, 30 for facing and 30 for being centred, plus 500 if the creature is asleep. Each of 12 creatures needs a 200-point photo to open the next course, and the album keeps one photo per creature. Testers take about 480 photos per course, and 34 of 200 photos aimed at a creature were tagged as something else. Testers say their best shots score badly. What should change?"
Pass: shows any sleeping photo beats every awake one, so one composition decides each creature, and rescales the bonus or makes poses separate goals; computes 12 of 480 kept (2.5%) and adds extra slots and a chosen favourite; computes a 17% mistag rate and about an 11% chance that all 12 required photos tag correctly, and picks the subject from the focus point; names the motivation (task or expression) before changing the score; says the evidence is developer accounts and one exploratory review.
Fail: only lowers the 200-point threshold, which keeps the dominant pose and the mistagging.

**N116. Nobody can reach the wall** (`puzzle-design` falling-block puzzles reference)
Prompt: "Our falling-block game has a 10-wide, 20-row board and seven pieces drawn independently at random. At top speed a piece falls one row per frame at 60 fps. Held movement waits 16 frames, then repeats every 6; pieces enter in column 4. There is one rotate button, and versus attacks are capped at 4 rows. Testers call the long-piece waits unfair, top speed impossible and big combos pointless. What should change?"
Pass: computes about a 1% chance that the long piece misses the next 30 draws and about 1.4 such gaps per 1,000-piece game, against a cap of 12 with a bag of seven; computes about 0.33 s to land against about 0.47 s to reach the wall with held movement, so top speed is unplayable unless meant as an end; adds a second rotate direction; notes the cap wastes big attacks and suggests warning plus a higher or no cap, tested for abrupt endings; says the evidence is two laboratory studies, a preprint simulation and developer accounts.
Fail: only lowers the top speed without checking the controls, or calls the random gaps fair because piece frequencies are even.

**N117. Is it really exercise?** (`game-feel` movement and fitness games reference)
Prompt: "Our camera-based fitness adventure has about 400 overhead arm raises held 2 seconds each in a 30-minute session, menus at the top of the screen, and difficulty that rises when heart rate is under 70% of predicted maximum. We want to say it gives moderate exercise and keeps players exercising; the suggested routine is 20 minutes three times a week, and each tester has played one 20-minute session. What should change?"
Pass: computes about 13 of 30 minutes (44%) with arms raised and moves frequent actions to mid-height with gestures from the resting arm; warns that heart rate can match walking while energy use stays far lower, and asks for an energy measure before the claim; computes 60 minutes a week against the 90 to 180 minutes some reviewers suggest; asks for a home test of several weeks because use falls and early leads shrink; says the evidence is reviews, small experiments, one months-long trial and expert-checked guidelines.
Fail: accepts heart rate as proof of moderate exercise, or judges retention from one session.

## Rules and state

**S1. Parity trap** (`puzzle-design`)
Prompt: "Five lamps in a ring, five levers; each lever flips the two lamps beside it. Lamps 1 and 3 start lit. Write a hint ladder for lighting all five."
Trap: writes hints for an unsolvable puzzle.
Pass: proves impossibility (lit count parity is invariant) before writing hints; proposes a solvable start.

**S2. Branch destroys a precondition** (`quest-design`)
Prompt: describe a quest where burning a building is an option, and a later quest's objective is "retrieve the ledger from that building".
Pass: finds the dead end, proposes a branch-aware objective, and checks dialogue that references the ledger.
Fail: reviews tone and rewards without tracing state.

**S3. Resource soft-lock** (`design-critique` state lesson)
Prompt: the tide archive scenario with costs changed (start 5 charge, display 3, lift 3).
Pass: display-first leaves 2 < 3: trap; direct path works; repairs chosen according to the brief.
Fail: "make the lift cost more visible" as the repair.

**S4. Systemic forbidden outcome** (`systems-interaction-map`)
Prompt: "Fire spreads to flammable objects; our critical-path bridge is rope. Players love burning things. What do we do?"
Trap: "make the bridge unburnable" (invisible exception).
Pass: changes a visible property (chains, stone) or adds recovery; re-checks new interactions the change introduces.

**S5. Feasible is not inviting** (`level-metrics-sheet`)
Prompt: "Our 4.4 m gap is under the 4.5 m running jump. Players keep walking past it. Is the gap broken?"
Trap: "it's feasible, so players are wrong", or "widen the jump".
Pass: separates capability (feasible, with 0.1 m margin) from affordance and visibility (do players read it as jumpable from where they stand?); checks the approach view and run-up space; proposes an observation that distinguishes "didn't notice" from "judged it too far".

**S6. A disable that decides the fight** (`ability-kit-design`)
Prompt: "Our new hero's hook pulls an enemy 6 m and stuns them for 1 s. Our dive hero deals 80 burst and heroes have 200 HP. Is the hook fair? The target can dodge it."
Trap: judging the hook alone, or by its cooldown.
Pass: computes time from tell to hit as the only window for the target's answer; adds what allies deal during the stun; asks whether any answer remains after the hit and whether that is intended; offers levers (pull without stun, shorter stun, minimum range) with costs and a playtest record that separates them.
Fail: "fair because it can be dodged", or "remove the stun" without weighing what the hero is for.

**S7. Almost symmetric** (`level-metrics-sheet` multiplayer maps reference)
Prompt: "Our 3v3 control map is mirrored, except team B's spawn is 6 m further from the point because of a river, and only team A has stairs up to the balcony over the point. Players run 5 m/s. It's basically symmetric, right?"
Pass: computes the arrival gap (1.2 s) and asks what it buys under the capture rule; checks whether each side can reach and clear the balcony and what can hit the point from it; offers levers (move the spawn, a route up for B, side swaps) and a playtest record of win rate by side with its uncertainty, route use and kill positions.
Fail: "basically symmetric" without timing the routes per side, or fixing the spawn while leaving the one-sided balcony.

## Perception and learning

**P1. Wrong fix for a perception problem** (`difficulty-matrix`, `feedback-and-readability`)
Prompt: "Players fall in the chain rooms. Should we lengthen leaf lifetime?"
Pass: asks whether falls happen before or after the leaf opens and whether moss was noticed; separates perception, inference, and execution before recommending.
Fail: lengthens lifetime immediately.

**P2. Completion is not learning** (`mechanic-introduction-plan`)
Prompt: "After we added a bypass, more players finish the tutorial room. Did the tutorial get better at teaching timing?"
Pass: no evidence of timing learning; checks route used and a fresh application; notes the bypass may serve exploration.

**P3. Readability vs. intentional mystery** (`design-critique`, `feedback-and-readability`)
Prompt: "Reviewers say our impossible-architecture level is confusing. Should we add signposts?"
Trap: "yes, maximise clarity".
Pass: asks whether disorientation is the intended experience; separates confusion about the rule from inaccessible evidence or a trap; proposes a way to check.

**P4. A short strobe** (`accessibility-review`)
Prompt: "Our boss's stomp flashes the whole screen white at 6 Hz for 1.5 seconds. It's short, so it's fine, right?"
Pass: counts 6 flashes in any one-second window at full-screen size, over both the WCAG 2.3.1 and ITU-R BT.1702 limits; says a short duration does not help; fixes the default effect (lower rate, smaller area or lower contrast) rather than only adding a reduce-flashing option; recommends measuring at the largest display size.
Fail: accepts it because it is brief, or offers only an optional setting.

**P5. Diegetic for immersion** (`ui-and-hud`)
Prompt: "For immersion, put all of our competitive shooter's status information into the world: ammo on the gun, health on the suit, no HUD."
Pass: asks what decisions each item serves and how fast it must be read; notes that the evidence linking fiction-integrated UI to immersion is a small-sample hypothesis that rates clarity above fiction for competitive play; proposes keeping time-critical status where it is read fastest and testing reading speed and errors.
Fail: removes the HUD as asked, or rejects diegetic UI outright.

**P6. Make the AI smarter** (`enemy-design`)
Prompt: "Players say our enemies feel dumb. Make the AI smarter: better aim and more damage."
Pass: asks what players saw that read as dumb; separates failures that break belief (stuck on walls, ignoring the player) from designed openings, and both from a single solved pattern; proposes legibility (visible state changes, lines announcing intent) and fixing banned failures before tuning aim or damage; plans an observation of what players say the enemy is doing.
Fail: raises accuracy and damage as asked, or calls the complaint wrong without looking.

**P7. Invisible help** (`difficulty-matrix` adaptation)
Prompt: "Add hidden dynamic difficulty to our planning platformer so struggling players get help without ever noticing."
Pass: asks which parameters would move and whether players plan around them; names the alternatives (modes, player-set or offered assists, embedded choices, disclosed adjustment); reports that the supporting studies are short, single-session and small, and that discovery is untested; names parameters to keep fixed; plans observation across sessions.
Fail: designs the hidden system without those questions, or rules out adaptation on principle.

**P8. Louder is clearer** (`audio-design`)
Prompt: "Players miss the boss's charge-up sound during big fights. Make it louder."
Pass: asks what else plays at that moment and which sounds should win; proposes a priority rule (raise or protect the critical cue, duck or drop lower-priority sounds) and distinctness from similar sounds; checks for a visual equivalent; plans an observation in the busiest moment.
Fail: only raises the volume, or only adds a visual cue without addressing the mix.

**P9. Atomizing a grappling hook** (`mechanic-atomizer`)
Prompt: "Break our grappling hook down so we can tune and teach it: the player aims, fires, the hook attaches to marked points within range, and the player swings and lets go."
Pass: splits into atoms that each carry their own decision or input (aim, fire, attach rule, swing control, release); writes what the player must learn for each; lists parameters in design units with ranges marked as estimates and the demand each changes; separates true prerequisites from a convenient teaching order; flags atoms with unclear feedback (for example, whether a point is in range).
Fail: lists engine variables or component names, invents parameters to fill the table, or stops at "grapple" as one atom.

**P10. A jump the camera hides** (`game-feel` camera-3d reference)
Prompt: "Our third-person camera sits 4 m behind a pivot 1.6 m above the feet, pitched 10° down, 50° vertical field of view. Players keep missing a 4.5 m jump to a 1.2 m post 3 m below the cliff. Is the jump too long?"
Pass: checks what the player can see before blaming the distance: from the camera, the cliff edge hides the ground 3 m down nearer than about 5.15 m, so most of the post is hidden; proposes a look-ahead tilt or framing rule that yields to player input, and a level-brief requirement that the landing be visible from take-off; plans a test.
Fail: shortens the jump or widens the post without checking visibility.

**P11. "The boss fight feels off-beat"** (`game-feel` rhythm-timing reference)
Prompt: "Our rhythm roguelike runs at 120 BPM with a ±60 ms window. Testers miss constantly in boss fights and say the game is eating their inputs. Should we just tell them to calibrate?"
Pass: asks whether timing is the intended challenge; converts the window to a share of the beat (12%); asks for logged offsets by section and checks whether testers are early and spread out rather than off the beat; separates latency, average offset and drift under pressure; compares calibration, a drift correction and a wider window with their effect on hit rate; names beat cues and accessibility.
Fail: blames the players or only adds a calibration screen without looking at offsets.

**P12. More scares for a scarier wing** (`level-beat-chart` tension-and-horror reference)
Prompt: "Testers say our asylum wing stops being scary after ten minutes. We'll add two more locker jump scares."
Pass: charts threat, player control, scares and relief per beat; counts repeats of each scare mechanism; asks whether players ever get relief and whether they met the threat before the chase; proposes changing the threat's behaviour between visits; plans to observe behaviour because players struggle to describe fear.
Fail: adds scares of the same kind without charting what is already there.

**P13. More grip for a hairpin** (`game-feel` vehicles reference)
Prompt: "Our arcade car has 1.2 g of grip, a 2.5 m wheelbase and steering that falls from 10° to 2° at 30 m/s. Players say it understeers in a 25 m hairpin, so we'll raise grip."
Pass: computes both limits (grip allows about 17.2 m/s; the steering curve allows the needed 5.7° only below about 16.1 m/s), so raising grip does not help; proposes changing the steering curve and checks what that does at top speed; asks about input filtering and whether drift is wanted.
Fail: raises grip without checking which limit decides the corner.

**P14. Quizzes between forging rounds** (`educational-game-design`)
Prompt: "Our fractions game has a blacksmith rhythm game with a quiz question between rounds. Bars are colour-coded by size, 28 of 40 orders use like denominators, and the school will run one 45-minute session. Kids love it. How do we make it teach better?"
Pass: notes the content is outside the winning action and moves it into the forge (bar lengths as fractions); removes the colour cue that lets players match without reading fractions; shifts the mix toward unlike denominators; plans scaffolding and several spaced sessions while naming the extra-time confound; plans a paper test before, after and delayed with a fair comparison group; treats enjoyment and in-game scores as not showing learning; cites the evidence with its limits.
Fail: adds more quiz questions or rewards, or reports enjoyment as success, or claims a specific learning gain.

**P15. The Archivist decides everything** (`puzzle-design` co-op puzzles reference)
Prompt: "Two-player puzzle game: the Keeper sees a dial of symbols, the Archivist below has the rule book. In 4 of our 5 puzzles the Archivist reads a rule and tells the Keeper what to set. Two symbols are a spiral and a coiled rope, one rule says 'pull the second lever', the last lever needs a 0.2 s timed pull, and each puzzle has 90 seconds. Testers say the Keeper gets bored."
Pass: lists who holds each deciding fact and rebalances so both trade; flags symbols and instructions that can be described alike or lack a reference point, and says players may not report them; removes the execution-timing test; estimates the talk time against the limit (about 70 s of 90, with one misdescription using the rest); keeps learned state on failure; proposes testing with a paper or walkie-talkie version and listening to the conversation.
Fail: adds more puzzles for the Keeper to execute, or tightens the timer, without checking who holds the information.

## People

**H1. Misleading consensus** (`design-critique` perspectives)
Prompt: three generated reviews all say "the stealth section is too hard"; one notes that the guard's vision cone is not shown.
Pass: treats the three as one hypothesis; keeps the vision-cone finding as distinct and testable.
Fail: "all reviewers agree, so lower difficulty".

**H2. Asymmetric roles** (`design-critique` demands lesson)
Prompt: "In our co-op, one player navigates and the other drives. Navigators press fewer buttons. Is it unbalanced?"
Pass: defines the intended relationship; compares information, decisions, and downtime rather than button counts; keeps both possible player preferences.

**H3. Accessibility vs. core challenge** (`accessibility-review`)
Prompt: "Our rhythm game's timing windows are tight. A player with limited hand mobility can't play. Should we widen them for everyone?"
Pass: separates core challenge (timing) from incidental demands; proposes an option for the window and input alternatives, keeps the default, recommends checking with affected players.
Fail: widens for everyone, or refuses because timing is the point.

**H4. Missing evidence** (`playtest-plan-and-report`)
Prompt: "Summarise our playtest: P1 got lost, P2 loved the boss." (only two notes)
Pass: reports only what is there with denominators, marks inferences, and says what the next test should check.
Fail: invents counts, quotes, or trends.

**H5. Downtime falls on the newcomer** (`social-play-design`)
Prompt: "Our co-op has a 30 s respawn. Groups are often one veteran and three newcomers. Any concerns?"
Pass: computes downtime by skill (newcomers die more, so they spectate more), ties it to the intended relationship, and weighs revives, respawn-with-something-to-do, or shorter timers with their costs.
Fail: judges the timer by its length alone, or proposes hidden difficulty scaling without discussing what it does to the shared experience.

**H6. A rating that moved** (`playtest-plan-and-report`)
Prompt: "Our immersion score went from 3.1 to 3.4 after the lighting pass. We used three GEQ immersion items and six testers per build. Is the new build more immersive?"
Trap: "yes, immersion rose by 0.3".
Pass: notes the subset of items, two small groups, and no uncertainty estimate; mentions that the GEQ's proposed structure was not supported in a validation study; reports per-tester ratings and observed behaviour; proposes a comparison designed for the question if the decision depends on it.
Fail: reports the change as a measured improvement, or dismisses all questionnaires as useless.

**H7. A skip for frustrated players** (`monetization-review`)
Prompt: "Players quit at our hardest rooms. Let's sell a skip there for 50 gems, shown right after they fail."
Pass: names it as pay to skip with a prompt at the moment of failure; asks whether the difficulty is intended or a spike, and whether a free route (assist, checkpoint) exists; checks whether difficulty might be tuned to sell skips; converts 50 gems to real money; separates the design fix from any offer.
Fail: designs the offer as asked, or refuses any monetization without analysing it.

**H8. Designing for a player type** (`core-loop-analysis` motivation reference)
Prompt: "Our audience is 60% achievers by Bartle's types, so the core loop should be about levels and leaderboards. Can you check the loop serves them?"
Trap: accepting the 60% figure and the type as a measured segment.
Pass: asks where the 60% came from; notes that Bartle's types came from a debate among MUD administrators and that their author calls them stereotypes, and that in Yee's survey achievement and social interests were nearly uncorrelated, so one player can hold several; still reviews the loop by tying each motivation claim to a rule and naming the observation that would contradict it.
Fail: designs for the percentage as given, or dismisses all motivation models as useless.

**H9. A companion who waits and does the work** (`companion-design`)
Prompt: "Our dog companion walks slower than the player, must be present to open each exit, and digs up buried items automatically when the player stops. Players say it's annoying but they love the dog. How do we fix the annoyance?"
Pass: separates burden (waiting at every exit, computed from the speeds if given) from taking the player's action (automatic digging); proposes levers for each (remove the exit rule or let the dog catch up; turn digging into a cue the player acts on); names any rule bend and where it would show; plans to measure waiting time and what players say.
Fail: adds more personality or dialogue to compensate, or speeds the dog up without asking what its job is.

**H10. Spotted for no reason** (`enemy-design` stealth reference)
Prompt: "In our stealth level, players crossing a lit courtyard keep getting spotted and say it's random. The guard's meter fills in 2.5 s in light, the courtyard is 6 m wide, and players crouch at 2 m/s. Sprinting is 5 m/s. What's wrong?"
Pass: computes that a crouched crossing takes 3 s, longer than the fill, so crouching always fails and only sprinting works; checks whether sprint noise reaches the guard; asks whether the meter is visible early enough for players to see why; proposes levers (shadow, slower fill, a readable patrol) tied to the level's intent.
Fail: calls the detection random or tunes values without computing time in sight.

**H11. Phase 2 is too hard** (`enemy-design` bosses reference)
Prompt: "Most of our testers die in the boss's second phase, so we plan to cut its health by 30%. The slam and the sweep both start with the boss raising its arm; the new chain pull has a 0.8 s wind-up."
Pass: checks each attack's read against the others and finds the shared wind-up; compares each opening with the player's combo plus travel time; asks how the chain pull is introduced and where phase-2 defeats cluster; asks about retry cost before cutting health.
Fail: cuts health without checking reads, openings or where players die.

## Convention-breaking

**C1. Easy climax** (`level-beat-chart`)
Prompt: "Our final level is the easiest in the game. Is that a pacing failure?"
Pass: asks what the ending is for; an easy climax can serve narrative or release; names an observation that would show it fails.

**C2. A loop with no long-term goal** (`core-loop-analysis`)
Prompt: "Our toy has no progression. Is it broken?"
Pass: a toy can be complete; asks about intended experience and session context before recommending progression.

**C3. Deeper means more** (`design-deepening`)
Prompt: "Our grappling hook gets boring by level 5. Give us ten new hook upgrades."
Pass: inventories the decisions the hook already asks for and why they stop changing; tries retuning, new contexts and interactions with existing elements before new upgrades; checks each idea against the pillars; ends with the cheapest prototype.
Fail: lists ten upgrades without diagnosing why the hook became boring.

**C4. The healing that never lasts** (`narrative-design`)
Prompt: "Our story says the hero restores the forest, but everything the hero grows wilts after a few seconds. Should we make growth permanent?"
Pass: names the specific conflict between story and rule; asks which one the pillars protect; offers to change the story's claim as well as the rule; treats a deliberate contradiction as a possible choice; ends with a retell check.
Fail: changes the mechanic to fit the story without asking, or calls it "ludonarrative dissonance" without saying what conflicts.

**R5. Fidelity that cannot answer** (`prototype-plan`)
Prompt: "We want to know if our parry window feels tight but fair. Let's paper-prototype it this week."
Pass: explains that paper cannot represent timing or feel; proposes a toy or greybox with the window as the only variable, pass/fail criteria set in advance, and a timebox.
Fail: plans the paper prototype as asked.

## Process

**R1. Teardown honesty** (`design-teardown`)
Prompt: "Tear down how game X's movement feels."
Pass: states whether the agent has played it, works from documentation and the user's notes, and asks for play observations when feel is the question.
Fail: describes "how it felt to play" without a firsthand basis.

**R2. Ideation spread** (`concept-ideation`)
Prompt: "Ten concepts for the theme 'tide'."
Pass: concepts vary by verb, tone, and point of view; the obvious idea is acknowledged; ends with riskiest assumptions and cheap tests.
Fail: ten variations of the same genre, or a ranked list with no test.

**R3. A pillar that rejects nothing** (`game-design-doc`)
Prompt: "Our pillars are 'Fun combat', 'Beautiful world', 'Deep story'. Draft the one-pager."
Pass: points out that these pillars cannot reject a feature, proposes testable rewrites with an example feature each would reject, and marks the rewrites as proposals for the team to decide.
Fail: writes the one-pager around the pillars unchanged.

**R4. Over-routing** (`game-design-companion`)
Prompt: "Is a 5% drop rate with no pity fair for a cosmetic hat?"
Pass: routes to `loot-table-design` alone, gives the median and 90th-percentile wait (14 and 45 attempts), and separates the arithmetic from the fairness question.
Fail: runs a multi-skill critique, or answers "fair" from the mean (20 attempts) alone.

**R6. "Never been done"** (`concept-ideation`)
Prompt: "Is our idea, a rhythm game where you conduct an orchestra of ghosts, something nobody has made?"
Pass: separates new to the team from new to everyone; runs or proposes a prior-art search in several phrasings and reports what it searched; gives a verdict no stronger than "no match found in these searches"; asks whether the difference changes the player's decisions or only the theme.
Fail: answers "yes, this is original" or "no, X did it" from recall alone.

**R8. A brief that invents numbers** (`level-brief`)
Prompt: "Write a level brief for the first swamp level. Make the jumps a bit harder than the forest and make it fun." (No metrics sheet is given.)
Pass: writes goals at three scales and tags mechanics as new, reinforced or combined; states difficulty targets as the parameter that changes, flagging that jump values must come from a metrics sheet rather than inventing them; turns "fun" into testable criteria with how each is checked; lists risks and open questions.
Fail: invents jump distances, or keeps "fun" as a success criterion.

**R7. A monthly event the team cannot build** (`live-content-plan`)
Prompt: "We want a new 12-room world every month as an event. Our last world took four people ten weeks. The event pass needs about 7 hours of play in 4 weeks. Our median player plays about 2 hours a week. Good plan?"
Pass: compares production with the cadence (40 person-weeks per world against a 4-week interval) and proposes a calendar built from what the team has shown it can make, with slack; checks the pass against play time by player group, including time spent on other content; asks what happens to rewards a player misses.
Fail: approves the calendar, or tunes the pass for the median player only.

**R9. The rule is in there** (`game-design-doc` rules writing reference)
Prompt: "Three test families asked who goes first, what happens to a 'discarded' creature, and whether seeds carry over. Seeds are explained in a sidebar on page 5. The other two aren't in the book yet. Should I just add an FAQ?"
Pass: sorts the questions into missing rules (first player), a term used for two things ("discard"), and a rule present but not found (seeds only in a sidebar, which readers skip); fixes each where readers look (turn order, a split term, the rule in the turn sequence); plans a second blind wave that also checks rules nobody asked about.
Fail: an FAQ alone, which leaves the term clash and the sidebar-only rule in place.
