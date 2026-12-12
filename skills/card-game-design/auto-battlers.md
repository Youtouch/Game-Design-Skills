# Auto battlers

Reference for games where players buy units from a shop, arrange them, and watch them fight on their own (auto battlers, auto chess): the odds of finding a unit in a pool shared by all players, how unit cost relates to power, items, income and damage, and set mechanics. Draw probabilities for a fixed deck are in [card-game-design](SKILL.md) step 2; decks built one offer at a time are in [deckbuilders in a run](deckbuilders.md); unit cost against stats is `balance-table-check`.

## What the sources support

Developer posts and interviews about *Teamfight Tactics* (Riot Games). They give the team's stated reasons; the one data claim (players tried more teams and stayed longer) comes without figures.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Volty 2019 (Riot dev post; read) | the lead of the game design team | the skills the game means to test: knowledge, flexibility to adapt to the draft, fortune (managing luck), perception (reading opponents, drafting units others leave open) and speed; click accuracy and reaction speed deliberately not rewarded; players are paired each round; a shared draft where all players race for units carrying items; new sets replace units and traits as the game becomes solved, while the rules and items stay | pool sizes or odds |
| Jang 2019 (Inven Global; read) | a report of the pool sizes and shop odds Riot published | players buy from one shared pool, so units others bought may not be available; with the published pools, only one player can make a three-star unit of the two highest costs, and two players of a three-cost; five-cost units do not appear at early levels | the figures themselves (only in an image) |
| Calixto 2019 (Kotaku; read) | an interview with Stephen Mortimer and August Browning of Riot | Mortimer: traits were designed so a player sometimes pays for a weaker unit to enable a trait; Browning: items turned out much more powerful than the team expected; units can be weak in general if a player can make them strong in some situations | data |
| Riot_Mort, Llord Llama and Statikk 2020 (Riot dev post; read) | a list of system changes with stated reasons | there was too much gold, so passive income was cut (1-2-5-4-5-5 to 0-2-2-3-4-5-5 by stage); level 3 shop odds lost their 5% three-cost chance so players with little gold were not put in a bad spot; streak gold breakpoints were lowered to make streaking more viable; player damage per stage was raised (to 0/3/4/6/10/14/20) and each surviving unit adds 1 regardless of cost; level 7 odds were shifted toward four-costs to reward levelling | measured results of the changes |
| Riot_Mort 2021 (Riot dev post; read) | the team's review of the *Fates* set | the Chosen mechanic made players try more teams and kept them playing longer by the team's data, but after the first 100 to 200 games players felt outcomes were out of their hands; mid-set system changes to drop rates were needed and the team now avoids them; some items were effectively required, and the stated standard is that no unit is so weak without one item that it is not worth playing; five-costs became so strong the best plan was to ignore traits; changes now target one to three goals per patch | the figures behind the data claim |
| Riot Mort 2022 (Riot dev post; read) | the game design director on designers' own play | designers tend to play to win and so see what is already winning; their test time is better spent on underplayed or undiscovered options, which data shows poorly; big trait teams were made viable though not the strongest; a unit that asked players to have many allies and few allies at once was redesigned | data |

## Procedure

1. **Name the skills the game tests.** Use the five above as a checklist and say which matter most. Say what is deliberately not tested (mechanical speed, for instance).
2. **Compute the odds of finding a unit.** For one shop slot: p = (chance of that cost tier at the player's level) × (copies of the unit left in the pool ÷ copies of that tier left). For a shop of s slots, the chance of at least one copy is 1 − (1 − p)^s, and the expected shops per copy is about 1 ÷ (s × p). Add the reroll cost to get the gold to finish a team. Do it for a unit nobody else wants and for one that two other players hold.
3. **Make contested units visible.** The shared pool means other players' buys change a player's odds. Check that players can see what others hold and can tell when to switch (Volty's perception and flexibility).
4. **Check power against cost tier.** List stats per cost tier and what full traits add. If the top tier with no traits beats lower tiers with traits, traits stop mattering late in the game (*Fates*). Check how early a player can reach a two-star top-tier unit.
5. **Check item dependence.** For each unit, compare its output with and without its best item. A best item is fine; a unit not worth playing without one item is the case Riot names.
6. **Set income and damage per stage.** Write gold per round (base, interest, streaks) and damage per lost round as tables. Check how much gold is in the system by mid-game and how many losses a player survives; each lever has a stated reason in Riot's 2020 list.
7. **Test a set mechanic for agency over many games.** A mechanic that feels exciting in the first games may feel like luck later. Plan play past the first hundred games, and avoid changing core odds mid-season.
8. **Test what is not winning.** Designers' own play finds what already wins. Assign test time to underplayed units and teams, and check that a unit weak in general has a situation where it is strong (`playtest-plan-and-report`).

## Worked example: *Ember Court*

Synthetic. Eight players. Two-cost units: 12 kinds, 18 copies each, 216 in all. At level 6 a shop slot is a two-cost 35% of the time; a shop has 5 slots; a reroll costs 2 gold. A player holds 4 copies of *Tidecaller* and needs 9 for three stars. Other players have bought 40 other two-cost units.

**Finding 1 (calculation).** If nobody else wants *Tidecaller*, 14 copies are left of 172 two-costs: p = 0.35 × 14 ÷ 172 ≈ 0.028 per slot, 13.5% per shop. Five more copies take about 41 shops, 82 gold. If two other players hold 4 and 3, only 7 are left of 165: p ≈ 0.015, 7.2% per shop, and five more copies take about 101 shops, 203 gold. The same plan costs about two and a half times as much when contested. (Shop counts sum 1 ÷ (5p) as copies run out.)

**Finding 2 (calculation, then judgement).** Five-cost units have 2.5 times the stats of two-costs; a full trait gives +50%. Four two-costs with the trait come to 4 × 1.5 = 6 two-cost units' worth; four five-costs with no trait come to 10. Late in the game traits stop mattering, the *Fates* problem. Narrow the stat gap or make top-tier units need traits.

**Finding 3 (judgement).** *Ashblade* deals 60% less damage without the *Cinder Edge* item. By Riot's standard it is not worth playing without it; give it a second item that works or lower its dependence.

**Finding 4 (judgement).** Testers love the new *Crowned* units, which appear with a star already. Before keeping it, run testers past their first hundred games and ask whether wins still feel earned.

## Sources (paraphrased, not quoted)

- Volty, "/dev: Design Pillars of TFT", Teamfight Tactics news, June 18, 2019 ([post](https://teamfighttactics.leagueoflegends.com/en-gb/news/dev/dev-design-pillars-of-tft)). Read.
- David Jang, "[TFT] Champion Pool Sizes and Probabilities Revealed!", Inven Global, June 20, 2019 ([article](https://www.invenglobal.com/articles/8481/champion-pool-sizes-and-probabilities-revealed)). Read.
- Joshua Calixto, "The People Behind Teamfight Tactics Talk Player Expectations And 'Garbage' Characters", Kotaku, August 22, 2019 ([article](https://kotaku.com/the-people-behind-teamfight-tactics-talk-player-expecta-1837475380)). Read.
- Riot_Mort, Llord Llama and Statikk, "/dev: Teamfight Tactics: Galaxies Systems Update", Teamfight Tactics news, March 4, 2020 ([post](https://teamfighttactics.leagueoflegends.com/en-au/news/dev/dev-teamfight-tactics-galaxies-systems-update/)). Read.
- Riot_Mort, "/Dev Teamfight Tactics: Fates Learnings", Teamfight Tactics news, April 5, 2021 ([post](https://teamfighttactics.leagueoflegends.com/en-us/news/dev/dev-teamfight-tactics-fates-learnings/)). Read.
- Riot Mort, "Talking Tactics: The Game Dev's Dilemma", Teamfight Tactics news, February 11, 2022 ([post](https://teamfighttactics.leagueoflegends.com/en-ph/news/dev/talking-tactics-the-game-dev-s-dilemma/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
