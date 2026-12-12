# Type charts and creature rosters

How to check the parts of a creature-collecting or team-building game that a single stat table misses: a type chart where one type has too few counters, a roster with gaps, combinations too many to test by hand, and the time it takes to raise a new team member. The cost-curve and dominance checks are in the [main procedure](SKILL.md); one character's abilities are in `ability-kit-design`; pick-rate data in `telemetry-plan`.

## What the sources support

Developer interviews and reports of them. None gives measured outcomes for a change.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Iwata Asks in Motion, *Pokémon X and Y*, "New Battles" (Nintendo, 2013; read) | a conversation between Satoru Iwata, Junichi Masuda and Tsunekazu Ishihara | Masuda: adding a new type let the team review the overall balance from the ground up, and raising Pokémon became easier; Ishihara: the Dragon type was very strong, even in the card game, and existing Pokémon such as Jigglypuff were retyped as the new Fairy type; Iwata: if players find a sure way to win, it stops being fun; Ishihara: a new battle format makes players adapt teams they thought could not be beaten | how the new balance was tested |
| Sahdev 2013 (Siliconera; read) | a report of the same interview series | Masuda: the Dragon type stayed strong however the team adjusted it, and weakening it would have been sad, so the team considered adding a type; the whole type balance was remade from scratch | that the change worked |
| Sato 2013 (Siliconera; read) | a report of a Masuda interview in *Famitsu* | Masuda: players spend less time on games now, so raising Pokémon was made much easier and catching one gives experience; Dragon types were strong and tournament teams varied little, so a type strong against Dragon was added | usage numbers |
| Hernandez 2013 (Kotaku; read) | a report of a Game Freak presentation at E3 | the first new type in 14 years; before it, Dragon types were weak only to Dragon and Ice moves; Game Freak said Dragon had the advantage and it hoped the new type would restore balance | the result |
| Nutt 2013 (Game Developer; read) | an interview with Hironobu Yoshida and Junichi Masuda | 18 types fill the roster and support balanced play; planners and the director sometimes order a specific kind of Pokémon; a committee picks designs and gives feedback on rejected ones; Yoshida estimates five to ten times as many ideas are rejected as kept | how roster gaps are counted |
| Bell 2023 (Nintendo Life; read) | an interview with Jay Baylis of Bytten Studio on *Cassette Beasts* | 120 monsters, each able to fuse with every other, and the order changes the result, giving over 14,000 combinations; every monster is animated a second time as its fusion form; skilled players can reach late areas early | balance of the combinations |
| Couture 2023 (Game Developer; read) | an interview with Baylis | fused monsters almost always have two types and their stats are added, so fusion works as a mid-battle power-up; type combinations cause status effects that players can discover but need not memorise; the team welcomed builds that turn out unexpectedly strong if players stay engaged | multiplayer balance (the game has none) |
| Mejia 2022 (Shacknews; read) | an interview with Lucía Prieto and Guillermo Andrades of Crema on *Temtem* 1.0 | the entry barrier was lowered for many mechanics; co-op bonuses and changes to experience gain; a dedicated balance team with community input; a draft mode where players build a four-creature squad and keep adapting it | what the changes did to play |

## Procedure

1. **Write the type chart as a matrix.** Rows attack, columns defend, cells the multiplier. For each type count its weaknesses and resistances, on defence and on attack. A type with few weaknesses and wide coverage is a candidate for the Dragon problem (two weaknesses in Hernandez's report); confirm with step 6 before acting.
2. **Lay the roster against the chart.** Count creatures per type, per role and per stage of the game where they can be caught. Empty or thin cells are orders for the creature designers, as Game Freak's planners give (Nutt). Plan for many rejected ideas per kept design.
3. **Choose the lever for a dominant type.** Weakening it, or adding a counter. Masuda chose a new type because weakening Dragon felt wrong; a new type changes every row and column and retyped existing creatures, so the whole chart is redone (step 1 again) and players' teams change.
4. **Count the combinations.** Dual types, fusions, held items and moves multiply. Write the count (ordered pairs: n × (n − 1)). When it is too large to check by hand, check the rule that builds each combination instead: if stats add, a combination is about twice a single creature, and every encounter must allow for that.
5. **Decide where strong builds are welcome.** In single player, unexpectedly strong builds can be a reward (Baylis). In competitive play, look for one sure way to win (Iwata) and use formats that make players adapt (drafts, banned lists, team limits).
6. **Measure usage.** Record which types and creatures appear on teams, by format and skill level (`telemetry-plan`). Low variety at the top is the sign Masuda reported; a chart count alone is not.
7. **Time how long a new creature takes to raise.** From catch level to the team's level, in battles and minutes. Masuda made raising faster because play time shrank, including experience for catching; if a new catch takes far longer to raise than the team took, players stop catching.
8. **Separate depth from the entry barrier.** List what a player must know to finish the main game and what is optional discovery (Baylis's status combinations; Crema's lowered entry barrier). Keep the type chart learnable before the optional layers.

## Worked example: *Mossling League*

Synthetic. A creature-collecting game with 8 types and 40 creatures. Any two creatures can fuse; a fusion adds both creatures' stats. Tournament data: Storm types appear on 45% of teams, and no other type passes 15%.

**Finding 1 (calculation).** Defensive weaknesses per type: Storm 1, two types 2, five types 3. Storm also resists 3 types. Its single weakness is a type with only 3 catchable creatures, all after the fourth town. Together with the 45% usage, Storm is the dominant type.

**Finding 2 (calculation, then judgement).** Adding a ninth type grows the chart from 64 to 81 cells, 17 new ones, and needs creatures to fill it (or retyped old ones). Making Storm's existing weakness more available (three creatures of that type moved before the second town) changes no cells. Try the cheaper lever first and re-measure usage.

**Finding 3 (calculation).** Fusions: 40 × 39 = 1,560 ordered pairs. With stats added, two average creatures (stat total 300 each) make 600, while late wild creatures total 450. Every fusion beats late wild creatures on stat total, so fusion needs a limit in battle (a meter, a turn count) or encounters built for 600.

**Finding 4 (calculation).** A new catch arrives at level 5 when the team is level 30. It needs 4,000 experience; a battle gives 100 to the creature that fights, so 40 battles of about a minute. Tripling experience until it reaches the team's average level cuts that to 14 battles (4,000 ÷ 300 = 13.3).

## Sources (paraphrased, not quoted)

- Nintendo, "Iwata Asks in Motion: Pokémon X & Pokémon Y", section "New Battles", 2013 ([page](https://iwataasks.nintendo.com/interviews/3ds/pokemonxy/0/2)). Read.
- Ishaan Sahdev, "Dragon Type Was Overpowered Admits Pokémon Director", Siliconera, November 4, 2013 ([article](https://www.siliconera.com/dragon-type-overpowered-admits-pokemon-director/)). Read.
- Sato, "How The Internet And Smartphones Affected Pokémon X And Pokémon Y's Design", Siliconera, October 14, 2013 ([article](https://www.siliconera.com/internet-smartphones-affected-pokemon-x-pokemon-ys-design/)). Read.
- Patricia Hernandez, "Why Game Freak Introduced The Fairy Type In Pokemon", Kotaku, June 11, 2013 ([article](https://kotaku.com/why-game-freak-introduced-the-fairy-type-in-pokemon-512779904)). Read.
- Christian Nutt, "How Pokemon are born: Designing the series' iconic monsters", Game Developer, October 10, 2013 ([article](https://gamedeveloper.com/production/how-pokemon-are-born-designing-the-series-iconic-monsters)). Read.
- Lowell Bell, "Cassette Beasts Dev On Doing What Pokémon Doesn't In A Zelda-Inspired Overworld", Nintendo Life, April 26, 2023 ([article](https://www.nintendolife.com/features/cassette-beasts-dev-on-doing-what-pokemon-doesnt-in-a-zelda-inspired-overworld)). Read.
- Joel Couture, "Cassette Beasts is a fun RPG that turns monsters into mixtapes", Game Developer, June 15, 2023 ([article](https://gamedeveloper.com/design/cassette-beasts-is-a-fun-rpg-that-turns-monster-into-mixtapes)). Read.
- Ozzie Mejia, "Temtem developers discuss the long journey to 1.0 and what's next", Shacknews, September 6, 2022 ([article](https://shacknews.com/article/132158/temtem-1-release-interview-early-access-switch)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
