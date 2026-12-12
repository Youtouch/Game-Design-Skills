# Weapons in player-versus-player shooters

How to check a shooter's weapons when players fight each other: time to kill at each range, whether each weapon has a range or situation where it is the best choice, what accuracy and aim assistance do to those numbers, and how to read data and player feedback after release. Time to kill against computer-controlled enemies is in [encounter-design](../encounter-design/SKILL.md); the general table checks are in [the balance table check](SKILL.md); attack frames and cancels are in [combat timing](../game-feel/combat-timing.md).

## What the sources support

All are developer accounts; none publishes the data behind its decisions.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Lewis 2021 (Game Developer; read) | Matt Lewis, vice president of mobile at Activision, on *Call of Duty: Mobile* | the core problem was weapon types not different enough (snipers used up close, light machine guns at every range, assault rifles in place of submachine guns); changes gave each type a range (submachine guns close, assault rifles aimed at 15 to 30 m, light machine guns able to suppress at 30 m, snipers weaker up close); feedback from dedicated players checked against game data, then a public test with about 30,000 to 40,000 players and surveys | time-to-kill numbers (none given); how survey support was measured |
| Respawn 2026 (EA, *Apex Legends* designer notes for season 28; no individual author; read) | the development team | time to kill had risen over many seasons through weapon nerfs and more armor; higher time to kill made mobility count for too much against positioning; the team lowered it about a year earlier mainly through weapon changes, not health or armor, so specific parts could be tuned; launch-era time to kill used as the reference; the team prefers changes large enough to matter over ones too small | any time-to-kill figure |
| Junyszek 2022 (Halo Waypoint; read) | John Junyszek, senior community manager, on the *Halo Infinite* Winter Update (November 2022) | aim assistance values tuned per weapon: raised on one rifle whose close-range aiming felt loose, lowered on another so the final shot needed more skill and hip fire was weaker at range; a grenade's fuse lengthened 0.2 s to cut trades by players about to die; power on competitive maps should not snowball | that these values suit other games |
| Cole 2020 (*Valorant* dev blog; read) | David Cole, game designer at Riot | upper and lower bounds on win rates by character, map and side, where crossing a bound starts an investigation; power differences measured in tenths of a percent; not aiming for an exact 50/50; human judgement reading the data; the team notes weapons' full effect is hard to see in data | the bounds' values |
| Marino 2020 (*Valorant* dev blog; read) | Sean Marino, art lead at Riot | weapons trade power against in-game cost, with none meant to be best overall; a gun for each situation; guns with no clear use, or redundant ones, cut | any numbers |
| Hamilton 2018 (Kotaku; read) | Josh Hamrick, design lead at Bungie, on *Destiny 2* | players felt opponents took too long to defeat; the response was faster pace: shorter respawns, power ammo respawn timers cut by about 25 to 40% depending on mode, and power ammo dropped on death | the effect of the changes |
| Game Developer 2013 (page for a GDC 2010 talk; author not named; read, talk not watched) | Jaime Griesemer, designer at Bungie, on *Halo 3* | a whole talk on changing the sniper rifle's time between shots from 0.5 to 0.7 s; Griesemer's warning that fairness is not the same as balance | what the change did to play |
| Sheffield 2015 (Game Developer; read) | Brandon Sheffield's first-person account of balancing *Gunsport* | giving each team different weapons multiplied the matchups to balance, against identical weapons where fairness was built in; the team had not checked how each weapon set met the others early enough | shooters with free weapon choice |

## Procedure

1. **Write each weapon as shots and times.** Damage per shot by range band, time between shots, magazine and reload, and multipliers for weak points such as heads. State the health and armor of a standard target.
2. **Compute time to kill per range.** Shots to kill = health ÷ damage, rounded up; time to kill = (shots to kill − 1) × time between shots, with every shot hitting. Do this at each range band the maps produce (see [multiplayer maps](../level-metrics-sheet/multiplayer-maps.md)) and with and without weak-point hits.
3. **Find each weapon's range.** For each band, mark the fastest weapon. A weapon fastest everywhere is the problem *Call of Duty: Mobile* described; a weapon fastest nowhere needs a situation it wins (a one-shot range, a niche) or a reason to exist (*Valorant* cut redundant guns).
4. **Add accuracy and assistance.** Every-shot-hits times favour fast-firing weapons, which lose more to missed shots and recoil. Try assumed hit rates, and list aim assistance values per weapon and input; *Halo Infinite* tuned these per weapon to move close-range and long-range strength. How the assistance itself is built and tuned per input: [aiming](../game-feel/aiming.md).
5. **Choose the overall time to kill on purpose.** Write what a faster or slower time to kill should reward (aim, positioning, movement, teamwork). *Apex Legends*' team found a slow time to kill over-rewarded mobility; *Destiny 2*'s players found fights too long. Then check what changes it: weapon numbers, health, armor or the rate at which power weapons arrive.
6. **Check other kill sources.** Grenades, abilities, melee and power weapons each have their own time to kill and trade rules; check for death trades and snowballing.
7. **Keep asymmetry visible.** Different weapons per team or character multiply the matchups (Sheffield); build the matchup matrix (step 6 of the parent skill).
8. **Plan how to read play.** Set bounds on win rates, pick rates or kills per weapon that start an investigation, expect real differences to be small, and check feedback against data before acting. A public test with surveys is one way to see wider reaction (*Call of Duty: Mobile*). None of the sources publishes thresholds, so set yours provisionally.

## Worked example: *Ironreed* weapons

Synthetic. A 5-versus-5 arena shooter; every player has 150 health and no armor. Map fights happen at about 5 m, 20 m and 40 m. No numbers here were measured.

| Weapon | Time between shots | Damage at 5 / 20 / 40 m |
|---|---|---|
| SMG | 0.07 s | 18 / 12 / 9 |
| Rifle | 0.10 s | 25 / 25 / 25 |
| Marksman | 0.60 s | 60 at all ranges |
| Shotgun | 0.90 s | 108 / 40 / 10 |

**Finding 1 (calculation).** Time to kill with every shot hitting:

| Range | SMG | Rifle | Marksman | Shotgun |
|---|---|---|---|---|
| 5 m | 9 shots, 0.56 s | 6 shots, 0.50 s | 3 shots, 1.20 s | 2 shots, 0.90 s |
| 20 m | 13, 0.84 s | 6, 0.50 s | 3, 1.20 s | 4, 2.70 s |
| 40 m | 17, 1.12 s | 6, 0.50 s | 3, 1.20 s | 15, 12.60 s |

The rifle is fastest at every range, and the marksman and shotgun are fastest at none.

**Finding 2 (calculation, then judgement).** One revision: rifle 0.11 s between shots and 20 damage at 40 m; SMG 20 damage at 5 m; marksman 75 damage; shotgun 150 within 3 m. New times: at 5 m SMG 0.49 s, rifle 0.55 s, marksman 0.60 s; at 20 m rifle 0.55 s, marksman 0.60 s; at 40 m marksman 0.60 s, rifle 0.77 s; within 3 m the shotgun kills in one shot. Each weapon now leads somewhere. The rifle and marksman are within 0.05 s at 20 m, so handling (aiming speed, hip fire) decides that range; test it.

**Finding 3 (calculation).** With 60% of rifle shots hitting at 20 m, its time to kill is about 0.55 ÷ 0.6 ≈ 0.92 s, closer to the SMG than the every-shot table suggests. Hit rates differ by weapon and player, so the table is a starting point, not a ranking.

**Finding 4 (judgement).** The pillar is "positioning beats reflexes". Times around half a second leave little room to react to being flanked; decide whether that suits the pillar before tuning further.

**Finding 5 (judgement).** After launch, set provisional bounds on each weapon's share of kills by range and on win rate when carried, investigate rather than patch when one is crossed, and compare with player feedback.

## Sources (paraphrased, not quoted)

- Matt Lewis, "Weapon balance in Call of Duty: Mobile: A data-based, player-centric approach", Game Developer, May 12, 2021 ([article](https://gamedeveloper.com/design/weapon-balance-in-i-call-of-duty-mobile-i-a-data-based-player-centric-approach)). Read.
- Respawn Entertainment, "Breach Designer's Notes" (season 28), EA, February 6, 2026 ([post](https://www.ea.com/games/apex-legends/apex-legends/news/28-0-designers-notes)). Read; no individual author.
- John Junyszek, "Sandbox Balance Updates | Winter Update", Halo Waypoint, November 2022 ([post](https://www.halowaypoint.com/news/sandbox-balance-updates-winter-update)). Read; exact date not shown on the page.
- David Cole, "How we balance VALORANT", Riot Games, June 26, 2020 ([post](https://playvalorant.com/en-us/news/dev/how-we-balance-valorant/)). Read.
- Sean Marino, "How the VALORANT Arsenal was built", Riot Games, May 12, 2020 ([post](https://playvalorant.com/en-gb/news/dev/how-the-valorant-arsenal-was-built/)). Read.
- Kirk Hamilton, "Bungie Explains How It's Speeding Up Destiny 2 PvP", Kotaku, February 1, 2018 ([article](https://kotaku.com/bungie-explains-how-its-speeding-up-destiny-2-pvp-1822645261)). Read.
- "Video: 0.2 seconds to balancing Halo 3's sniper rifle", Game Developer, November 15, 2013 ([page](https://gamedeveloper.com/design/video-0-2-seconds-to-balancing-i-halo-3-i-s-sniper-rifle)), on Jaime Griesemer's GDC 2010 talk. Page read; the talk was not watched; no author on the page.
- Brandon Sheffield, "Balancing Gunsport: the trouble with asymmetry", Game Developer, April 20, 2015 ([article](https://www.gamedeveloper.com/design/balancing-gunsport-the-trouble-with-asymmetry)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
