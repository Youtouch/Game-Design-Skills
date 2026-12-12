# Player trading and markets

How to check trade between players: whether it should exist, how easy it should be, and what it does to the drops, progress and currency the rest of the [economy model](SKILL.md) sets. A trader node (step 1) moves items between players without creating or destroying them, but it changes how fast each player gets what they want. Selling items or currency for real money belongs to [monetization review](../monetization-review/SKILL.md).

## What the sources support

All are developer accounts or a designer's essay. None reports measured player outcomes except the usage figure noted.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Chris, Grinding Gear Games, 2017 (official *Path of Exile* forum, staff post; read) | the studio's stated trade philosophy | items are the main reward and measure of progress, so they should be tradeable; very easy trade lets heavy traders reach a finished build in fewer steps, moving progress from playing to buying; if trade supplies most useful items, drop rates must drop or the game gets too easy; players who trade a lot pull far ahead of those who don't; instant trade without talking makes bots easier; some friction in completing trades is deliberate; a solo mode without trade exists for players who want it | measured effects of friction |
| Park 2026 (PC Gamer; read) | Virgil Watkins, design lead at Embark Studios, interviewed by GamesRadar+, on *Arc Raiders* | an auction-house-style system was partly built and tested, then removed as less fun: players collected the most valuable items, sold them for coins and bought what they wanted, so they cared less about exploring and searching and lost the joy of finding what they needed; trade stays slow and in person; vendors sell an item only two or three times per 24 hours, pushing players to crafting | test data |
| Petitte 2013 (PC Gamer; read) | a report of a GDC 2013 panel where Jay Wilson, former lead designer of *Diablo III*, spoke | the team underestimated player count and price scale; easy gold from trading weakened the main reason to play; players farmed the auction house instead of monsters; more than half of players used the auction houses regularly; in hindsight the team would turn them off, but removing a launched feature was hard | how the figures were measured |
| Johnson 2008 (Game Developer, reprinted 2013; read) | Soren Johnson's magazine column, as a designer | early *Ultima Online* vendors were used as free storage by overpricing, hoarding emptied the world of goods, and a player cartel cornered a spell reagent; in strategy games with a shared market, each sale can help a rival; *Counter-Strike: Source* weekly demand pricing pushed the Desert Eagle to $16,000 while the Glock stayed at $1; heavy price swings can feel like punishment, so use them only for serious imbalance | figures beyond the examples |

## Procedure

1. **Name what trade is for**: helping friends, letting players specialise, giving drops value to more players, a market as play in itself. If none applies, consider leaving it out or keeping it small.
2. **Count supply against demand per item** (step 2 rates): copies dropped per hour across all active players against the players who want one. Where supply exceeds demand, the price falls toward whatever floor the game sets (vendor price, fees), and buying replaces finding.
3. **Compare time to get it**: finding it yourself (median attempts over kill rate) against earning its likely market price. If buying is far faster, drop rates no longer set the pace of progress, which is the effect Grinding Gear Games and Embark describe.
4. **Choose what can trade**: everything, everything except chase items, items only before first use, crafting materials only, or only within a party. Each choice moves value between finding and buying.
5. **Choose the friction**: where trades happen (a menu, a market, in person, in a match), how buyers find sellers, and listing limits. Friction slows trade on purpose; say what it protects and who it annoys.
6. **Size the fees as a sink** (step 6): transaction volume per hour times the fee, against total currency created per hour. A fee on a small share of the economy removes little.
7. **Plan for abuse**: bots, real-money sellers, price manipulation, hoarding and storage misuse. Ask what each is worth to an abuser under your rules.
8. **Plan a way back**: a market is hard to remove once players rely on it. Test it before launch, and decide what you would measure to know it hurts (time spent trading against playing, the share of upgrades bought against found) with [`telemetry-plan`](../telemetry-plan/SKILL.md).

## Worked example: *Saltmarrow*

Synthetic. *Saltmarrow* is an online action RPG with an open auction house for gold. The *Ring of Tides* drops once in 2,000 kills on average. A typical player kills 600 monsters an hour and earns 20,000 gold an hour. About 4,000 players are online at peak, and about 1 build in 10 wants the ring.

**Finding 1 (calculation).** Finding the ring yourself takes 2,000 / 600 ≈ 3.3 hours on average, with a median of about 2.3 hours (half of players are luckier). Across 4,000 players the ring drops about 1,200 times an hour, and about 1,080 of those go to players whose builds don't use it; assume most get listed. Hourly supply exceeds the number of players who want one at all, so the price falls toward the floor. If it settles near 2,000 gold, buying takes about 6 minutes of play.

**Finding 2 (calculation).** A 5% sales fee on those rings removes about 1,080 × 2,000 × 0.05 ≈ 108,000 gold an hour, against about 80 million gold created per hour. That is roughly 0.1%, so the fee barely acts as a sink here; it matters only if trade is a large share of all gold spent.

**Finding 3 (judgement).** The ring's drop rate no longer sets how long players hunt for it: the auction house does. Options: make chase items bound on pickup and leave materials tradeable, move trade into parties or in person, or keep the auction house and accept that the hunt becomes a gold hunt. The choice depends on what the team wants finding to feel like; test it before launch rather than after.

## Sources (paraphrased, not quoted)

- Chris (Grinding Gear Games), "Trade Manifesto", *Path of Exile* official forum, staff post, November 2, 2017 ([post](https://www.pathofexile.com/forum/view-thread/2025870)). First post read; the page gives no surname or job title.
- Morgan Park, "Arc Raiders almost had an auction house like Escape From Tarkov, but Embark nixed it because the game became 'just about coins'", PC Gamer, January 16, 2026 ([article](https://www.pcgamer.com/games/third-person-shooter/arc-raiders-almost-had-an-auction-house-like-escape-from-tarkov-but-embark-nixed-it-because-the-game-became-just-about-coins/)), reporting a GamesRadar+ interview. Read; the interview video not watched.
- Omri Petitte, "GDC 2013: Diablo 3 auction house 'really hurt the game,' says Jay Wilson", PC Gamer, March 29, 2013 ([article](https://pcgamer.com/diablo-3-auction-house-jay-wilson)), reported via Joystiq. Read; the talk itself not watched.
- Soren Johnson, "The trials and tribulations of balancing your in-game economy", Game Developer, September 4, 2013, reprinted from the September 2008 *Game Developer* magazine ([article](https://www.gamedeveloper.com/design/the-trials-and-tribulations-of-balancing-your-in-game-economy)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
