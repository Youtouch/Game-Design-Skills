# Animals and mounts

For companions that are animals, above all the ones the player rides: how they steer, when they refuse, how a bond grows, whether they can be lost, and how the player gets them back. This reference expands [companion-design](SKILL.md) steps 2 to 5; the burden table and the never-take list still apply. Riding as movement feel is in `game-feel` ([traversal](../game-feel/traversal.md) and [vehicles](../game-feel/vehicles.md) cover controlled machines).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Stanton 2021 (PC Gamer; read) | report of Tobias Kleanthous's GDC 2021 talk on the horses of *Red Dead Redemption 2* (Rockstar) | an early prototype felt too mechanical; input lag, leaning and side-steps were added so players feel they guide an animal rather than steer a vehicle; gaits blend continuously; horses steer around trees and rocks and stop at marked cliffs; gunfire, predators and bad riding raise agitation until a horse can throw its rider; the team worked on the negative interactions and expected the positive bond to grow through ordinary riding; 19 breeds trade stats so none is best | player outcomes |
| Thompson 2021 (Game Developer blog; read) | Tommy Thompson's account of the same talk, quoting Kleanthous (lead AI and gameplay programmer) | the aim was emotional attachment; a motivation system lets the horse ignore or resist input when agitated, tired or hurt, or to protect itself; obstacle avoidance worked so well it was toned down so players can still hit a tree; patting lowers agitation; a stopping routine keeps the horse responsive while leaving room to change course | the same |
| Weber 2018 (GamesRadar+; read) | interview with Phil Hooker, director of technology at Rockstar North | the bond grows by caring, feeding, calming and naming; the horse can die for good, and Hooker gives that vulnerability as a reason players respect and look after it | evidence that it worked |
| Hussain 2018 (GameSpot; read) | hands-on report, no interviewee quoted | four bond levels, each improving response and control and adding abilities; a bonded horse is calmer and can be called from farther away; a level-three horse still bolted when startled | how levels are earned |
| Killingsworth 2022 (GamesRadar+, with Edge; read) | interview with Hidetaka Miyazaki on *Elden Ring* | mounted combat may be suggested by an encounter but is never forced; the world's scale is built for travel on the mount | anything about the mount's behaviour |
| Freeman 2017 (Zelda Universe; read) | report of a Nintendo interview with Eiji Aonuma and Hidemaro Fujibayashi on *Breath of the Wild* | a saddle added later lets the horse warp to Link when whistled for, where it can be called; the team chose to strengthen what horses already did rather than add new abilities | why players asked for it (Eletha 2017 gives that writer's own experience of leaving the horse far away) |
| Diver 2016 (Vice; read) | interview with Fumito Ueda plus the writer's play of *The Last Guardian* | Ueda builds the game around a character that acts on its own will; the writer found Trico's delays infuriating at first, especially before a risky leap, and learned to read its behaviour | that players in general came round |

## Procedure

1. **Name the animal's jobs**: travel, a fighting partner, a puzzle partner, company. For each, decide whether the game requires it or only offers it; Miyazaki keeps mounted combat optional. A job that is required makes every refusal and every loss in step 4 and step 6 a block on progress.
2. **Choose how much it feels like an animal to steer.** Lag, leaning, side-steps and gaits make guiding read as guiding an animal; each costs responsiveness. Write which moments need precise control (narrow paths, chases, combat) and keep the stopping and turning there quick enough to change course (Kleanthous).
3. **List what it protects itself from**, and how strongly. Steering round trees, stopping at cliffs and refusing deep water save the player from mistakes, but too much takes control away; Rockstar turned its avoidance down. For each rule, say whether the player can override it.
4. **Decide when it ignores the player, and show why.** Fear, tiredness and injury are believable reasons. Give each a visible or audible cause, a way to fix it (calming, rest), and a rate. Then work out how often a refusal lands in a moment that matters: a chance per event becomes near-certain over an hour of events. Ueda's Trico shows that a will of its own can be the point; it also shows the cost in moments where the player needs it to act now.
5. **Define the bond**: what builds it (riding, care, feeding, calming, naming) and what it changes (response, abilities, calm, call distance). Check that basic control is good at the lowest bond, so the bond rewards care without punishing new players.
6. **Decide whether it can be lost for good.** Permanent loss can make players look after it (Hooker), and it adds a burden and a risk of quitting after a loss. Say what the player keeps (a new animal, the bond level, nothing) and test it with players who lose one.
7. **Make getting it back cheap.** Players leave a mount behind to explore on foot. Set a call range, an arrival time, and a rule for when it cannot reach the player; work out the walk back from a typical distance. *Breath of the Wild* later let the horse warp to the player on a whistle.
8. **Test.** Log time spent fetching or waiting for it, refusals by cause and by situation, throws and deaths, and the share of travel done riding versus on foot; ask what players think it wanted when it refused (`playtest-plan-and-report`, `telemetry-plan`).

## Worked example: *Cindermoor Run*

Synthetic. *Cindermoor Run* is an open-world adventure with a horse. Players run on foot at 6 m/s. A whistle calls the horse from 150 m at bond level 1 and from 400 m at level 4. When exploring a ruin on foot, players typically leave the horse about 800 m away. Wolves meet a rider about once per 10 minutes of riding, and a level-1 horse throws its rider in 40% of wolf encounters. The team wants the horse to die for good if it is killed.

**Finding 1 (calculation).** From 800 m, a level-1 player walks 650 m before the whistle reaches: about 108 s. At level 4 it is 400 m, about 67 s. New players pay the most. Raise the base call range, or add a way to call from anywhere once found (step 7).

**Finding 2 (calculation).** Over an hour of riding at level 1 there are about 6 wolf encounters; the chance of at least one throw is 1 − 0.6⁶ ≈ 95%. Being thrown becomes an hourly event for new players. Lower the base throw chance, let calming in time prevent it, and show agitation before the throw (steps 4 and 5).

**Finding 3 (judgement).** A throw with no warning reads as the game failing, not as the horse's fear. Show rising agitation (ears, sounds, sideways steps) and give calming a button, as Rockstar did with patting.

**Finding 4 (judgement).** With throws this common early, many fights with wolves will happen beside a fallen rider's horse, so permanent death could take many players' first horse. Decide what a player keeps after a loss, and test with players who lose a horse in the first two hours whether they carry on.

## Sources (paraphrased, not quoted)

- Rich Stanton, "The mind-boggling work that went into Red Dead 2's incredibly lifelike horses", PC Gamer, July 23, 2021 ([article](https://www.pcgamer.com/the-mind-boggling-work-that-went-into-red-dead-2s-incredibly-lifelike-horses)). Read.
- Tommy Thompson, "Rockstar's quest for the ultimate video game horse", Game Developer featured blog, November 18, 2021 ([post](https://gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse)). Read.
- Rachel Weber, "Rockstar talks Red Dead Redemption 2 horse permadeath: "It's your closest, trusted companion"", GamesRadar+, October 17, 2018 ([article](https://www.gamesradar.com/red-dead-redemption-2-horse-permadeath)). Read.
- Tamoor Hussain, "Red Dead Redemption 2: Here's How The Horses Work", GameSpot, October 2018 ([article](https://www.gamespot.com/articles/how-red-dead-redemption-2s-horses-level-up/1100-6462200/)). Read.
- Jason Killingsworth with Edge staff, "Hidetaka Miyazaki interview: FromSoftware's president explores the unknowns of Elden Ring", GamesRadar+, last updated August 11, 2022 ([article](https://www.gamesradar.com/elden-ring-fromsoftware-hidetaka-miyazaki-interview)). Read.
- Michael Freeman, "Breath of the Wild devs discuss the Master Cycle Zero and Ancient Saddle/Bridle", Zelda Universe, December 12, 2017 ([article](https://zeldauniverse.net/2017/12/12/breath-of-the-wild-devs-discuss-the-master-cycle-zero-and-ancient-saddlebridle/)). Read.
- Alasyn Eletha, "Check Out What Aonuma and Fujibayashi Have to Say About the New Ancient Horse Gear", Zelda Dungeon, December 9, 2017 ([article](https://www.zeldadungeon.net/?p=126091)). Read.
- Mike Diver, "Discussing 'The Last Guardian' with Director Fumito Ueda", Vice, November 12, 2016 ([article](https://www.vice.com/en/article/discussing-the-last-guardian-with-director-fumito-ueda)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
