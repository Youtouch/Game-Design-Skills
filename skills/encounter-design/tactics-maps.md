# Turn-based tactics maps

How to check a map and encounter for a turn-based tactics game (squads on a grid or with cover): how long a mission takes in turns and minutes, how much of it is spent walking, how the turn structure changes what is safe, and whether the player can read what will happen. The pressure check and arena layout in [encounter-design](SKILL.md) still apply; the value of going first is in [turn order](../balance-table-check/turn-order.md), and shown hit chances in [displayed odds](../feedback-and-readability/displayed-odds.md).

## What the sources support

Developer accounts: a postmortem and interviews. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| DeAngelis 2013 (Game Developer magazine, reprinted 2017; read) | the *XCOM: Enemy Unknown* postmortem by Garth DeAngelis, lead producer and a level designer | squad capped at six after playtesting showed each decision then mattered; battles meant to average about 20 minutes and not exceed 50 on the longest missions; decisions per turn tuned toward a sweet spot; sightlines drawn from every unit were removed after months because the clutter was hard to read; time units were dropped; more than 70 unique maps, with weeks of playtesting per map | cover and flanking values; how the targets were measured |
| Wawro 2020 (Game Developer; read) | an interview with Mark Nauta, lead designer of *XCOM: Chimera Squad* at Firaxis | squads of four on maps much smaller than earlier games, one to three encounters per mission; every unit takes its own turn on a visible timeline that shows when each acts but not what it will do; a breach at the start of each encounter makes entry order and point matter; overwatch and large area attacks were toned down because, with interleaved turns, they became oppressive without teammates nearby to help; the sniper was dropped because it suited the confined maps poorly | measured results |
| Wiltshire 2018 (Game Developer; read) | interviews with Justin Ma and Matthew Davis of Subset Games on *Into the Breach* | players always see where enemies will attack next and can act to stop it; the real stakes are cities, not the expendable mechs; an 8 by 8 grid with three mechs; about 100 maps hand-made because that was cheaper at this size and allowed quality control; layouts that left players no way to resolve a threat were avoided, such as nooks where an enemy cannot be pushed out; flooding the board with enemies made it too complex | randomness or measured outcomes |
| Wawro 2018 (Game Developer, from a Rock, Paper, Shotgun interview; read) | Justin Ma and Matthew Davis on *Into the Breach*'s interface | cool ideas were cut whenever they hurt clarity; the team understood many damage indicators at once, but outside testers couldn't tell who was doing what; written weapon descriptions confused testers, and short animations replaced them | numbers |

## Procedure

1. **Set the mission budget**: target minutes, turns, and decisions per turn (units × actions). Estimate seconds per decision from play, and add the enemy phase.
2. **Measure the approach**: distance from the start to the first fight or objective, against movement per turn. Turns spent walking are turns not spent deciding anything hard.
3. **Write the turn structure**: whole sides in turn, interleaved units, or something else, and what it makes safe or dangerous (reaction fire, area attacks, focus fire). Recheck those abilities whenever the structure changes.
4. **Lay out cover, lines of sight and entries**: where each side can stand safely, how the player can reach a better angle, and where enemies wait or appear. Decide what the player sees before they commit. For fog of war, scouting, sight against threat range and showing enemy intent: [hidden information](hidden-information.md).
5. **Count what the player must read each turn**: enemy intentions, previews, hazards, timers. Test with people outside the team, since designers read their own indicators easily.
6. **Check for no-win layouts**: starting positions or enemy placements where every option loses, or where an enemy sits where nothing the player has can reach or move it. Fix the map rather than relying on the player to find a trick.
7. **Choose hand-made or generated maps** by map size, number needed and how much quality control each map needs (`procedural-generation`).
8. **Playtest each map** (`playtest-plan-and-report`): mission time, turns to first contact, units lost and where, and moments testers misread.

## Worked example: *Ironfen*

Synthetic. *Ironfen* is a squad tactics game: four units with two actions each, whole sides taking turns. Missions should take about 20 minutes. Testers spend about 15 seconds per action, and the enemy phase takes about 30 seconds. The first map is 30 tiles from the start zone to the enemy, and units move 6 tiles per action.

**Finding 1 (calculation).** A turn is 8 actions × 15 s + 30 s = 150 s, so 20 minutes is about 8 turns. Walking 30 tiles with one move and one other action per turn takes 5 turns, leaving about 3 turns for the fight. Using both actions to move takes 2.5 turns but means no shooting or watching. Most of the mission is approach.

**Finding 2 (judgement).** Shorten the approach or start nearer the enemy, as *Chimera Squad* and *Into the Breach* did with small maps, rather than lengthening the mission to fit a real fight.

**Finding 3 (judgement).** The team plans to try interleaved turns. Recheck overwatch and area attacks first: Nauta says both became oppressive when units acted one at a time.

**Finding 4 (judgement).** Each enemy shows an attack preview, and the first fight has six enemies. Test whether people outside the team can say which enemy will hit which unit; the *Into the Breach* team found its own reading of busy previews was not a guide.

## Sources (paraphrased, not quoted)

- Garth DeAngelis, "Classic Postmortem: XCOM: Enemy Unknown, which turns 5 today", Game Developer, October 9, 2017, first published in the January 2013 *Game Developer* magazine ([article](https://www.gamedeveloper.com/design/classic-postmortem-i-xcom-enemy-unknown-i-which-turns-5-today)). Read.
- Alex Wawro, "Q&A: Making *XCOM* tighter and more focused with *Chimera Squad*", Game Developer, May 19, 2020 ([article](https://gamedeveloper.com/design/q-a-making-i-xcom-i-tighter-and-more-focused-with-i-chimera-squad-i-)). Read.
- Alex Wiltshire, "Reimagining failure in strategy game design in *Into the Breach*", Game Developer, February 28, 2018 ([article](https://www.gamedeveloper.com/design/reimagining-failure-in-strategy-game-design-in-i-into-the-breach-i-)). Read.
- Alex Wawro, "*Into the Breach* dev on UI design: 'Sacrifice cool ideas for the sake of clarity every time'", Game Developer, March 5, 2018 ([article](https://gamedeveloper.com/design/-i-into-the-breach-i-dev-on-ui-design-sacrifice-cool-ideas-for-the-sake-of-clarity-every-time-)). Read; the original interview not read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
