# Collectibles

For items scattered through a world for players to find: shards, seeds, orbs, pages, notes, backpacks. This reference covers what each type is for, what finding them gives, how many there are, and how players find them. Achievement lists that count collectibles are in [achievements.md](achievements.md); cues that lead players across a world are in the [wayfinding reference](../level-metrics-sheet/wayfinding.md); travel and points of interest across a large map are in the [open worlds reference](../level-beat-chart/open-worlds.md); and an inventory that the rewards expand is in the [inventory reference](../economy-model/inventory.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Randall and Clark 2025 on Morrissey (PC Gamer; read) | report of Joe Morrissey's GDC 2025 talk "Making Collectibles Count"; Morrissey designed on *Ghost of Tsushima*, *inFAMOUS Second Son* and *Diablo* | criteria in three weights: fundamentals (players can find them without searching blindly, or they look locations up online; rewards that are useful and ideally open the way to harder-to-reach collectibles, as *Crackdown*'s orbs raise the jump; collecting that is skilful fun or breaks up the flow); elevating qualities (worldbuilding, a reason in the fiction, a tie to the character); lowest weight (placement players can learn to predict, a reasonable count); Morrissey's account that directors dropped rewards and early testers then asked why they should bother | a measured effect of any criterion; the scores behind the tier list |
| Lewis 2025 on Morrissey (GamesRadar+; read) | second report of the same talk | the first three criteria are the most important; Korok seeds rate C, failing on discoverability, reward, character tie, consistent placement and count; *Marvel's Spider-Man* backpacks and *inFAMOUS* blast shards rate A, each missing one criterion | the same limits |
| Franey 2025 on Robinson-Yu (GamesRadar+, from Edge 413; read) | interview with Adam Robinson-Yu, creator of *A Short Hike* | small finds that catch the eye along a path keep travel from becoming tedious and make players curious about what is next; play should come from noticing things, so attentive players feel acknowledged and get new opportunities and rewards | counts or spacing |
| Rosario 2018 on Fujibayashi (Zelda Dungeon, from an IGN interview; read) | *Breath of the Wild*'s director | 900 Korok seeds, with a deliberately joking reward for finding all of them; the seeds are a hidden piece of backstory; the article reckons about 441 seeds fill the inventory upgrades, so the rest give no gameplay reward | that players were meant to find a given number |
| Brotherson 2016 on *Yooka-Laylee* (PlayStation Blog; read) | Playtonic's writer Andy Robinson | the aim was to keep the appeal of older collect-a-thons without their tedium, so every collectible changes play: quills buy moves, butterflies refill meters, pagies open new areas and challenges | how well that worked |
| de Matos 2010 on *Crackdown 2* (Engadget, from Joystiq; read) | Ruffian's creative director Billy Tomson and producer James Cope | agility orbs were kept so that players must choose a route up to each one, keeping traversal part of the challenge | counts or placement |
| Hilliard and Reeves 2017 on *Super Mario Odyssey* (Game Informer; read) | interview with director Kenta Motokura and producer Yoshiaki Koizumi | the sandbox spaces pack many play elements into a small area; levels draw players toward places so they can find the moons; the team was considering help for players less comfortable exploring | moon counts |

## Procedure

1. **Say what each type is for**: a reward that changes play, a story fragment, a skill test, or something to notice on the way. A type that is none of these is a candidate to cut. Give every type a reward players can name before they start (Robinson in Brotherson; Morrissey's account of testers asking why they should bother).
2. **Write the reward ladder.** For each type, list what each find or each batch gives, and mark where useful rewards stop. Prefer rewards that open the way to more finds (a higher jump, a new area) over ones that only add a number (Morrissey on *Crackdown*; *Yooka-Laylee*'s pagies).
3. **Count the cost.** Total count × average minutes per find (travel included) gives the time to collect all of them; do the same up to the last useful reward. Decide on purpose what finding everything gives, and say so if it is a joke or a badge (*Breath of the Wild*). Morrissey treats count as a real but lower-weighted criterion.
4. **Make them findable without a guide.** Give each type a cue that reaches further than the item itself (smoke, birds, sound, a scanner) and placement rules players can learn ("always on rooftops", "always beside shrines"). With items scattered at random at density λ per km², the mean distance to the nearest one is 1 / (2√λ); compare it with the cue's range to see how often a player who is not searching will notice one.
5. **Make collecting itself play**: a route to work out (*Crackdown*'s orbs), a skill to show, or a short break in the main flow. Collecting that only means walking to a marker leans entirely on its reward.
6. **Ground them in the world.** Give each type a reason in the fiction, and where possible tie it to the main character or story so players feel the character would want it (Morrissey's elevating qualities).
7. **Place them along travel.** Put small, eye-catching finds where players already go, so travel has things to notice (Robinson-Yu), and pull players toward areas you want explored (Motokura). Plan help for players who are less comfortable exploring: a stronger cue, a counter per area, or a shop that sells hints.
8. **Test what players understand and do**: whether testers can say why they collect a type, minutes between finds, finds per type by the end of the main path, and, by asking, whether they went to an online guide. Morrissey's criteria are a working designer's checklist, not measured effects, so judge them by these observations.

## Worked example: *Harrowdeep*

Synthetic. *Harrowdeep* is an open-world game on a 40 km² island. It has 300 sea-glass shards placed at random. Each takes about 2.5 minutes to find and reach. Every 10 shards add one inventory slot, up to 20 slots. A shard has no cue beyond its own glint, visible within 30 m.

**Finding 1 (calculation).** Collecting all 300 takes about 300 × 2.5 = 750 minutes, 12.5 hours. The last slot comes at shard 200, so the final 100 shards (about 4.2 hours) give nothing but a full count. Decide whether that last stretch is meant for completionists alone, and say what it gives (step 3).

**Finding 2 (calculation).** 300 shards over 40 km² is 7.5 per km², so the nearest shard is on average about 1 / (2√7.5) ≈ 0.18 km away. Walking 1 km sweeps a strip 60 m wide, 0.06 km², which holds about 0.45 shards: a player who is not searching notices one about every 2.2 km. Either add a longer-range cue (a sound, a gull that circles shards) or cluster shards along paths and landmarks with a rule players can learn.

**Finding 3 (judgement).** Shards have a reward but no place in the fiction. Tying them to a story thread (the drowned town's windows, for instance) would meet Morrissey's elevating qualities at little cost.

**Finding 4 (judgement, to test).** Ask testers after two hours why they pick up shards and how many slots they expect, log minutes between finds, and ask whether they would look locations up. If most cannot name the reward, show it on the first pickup.

## Sources (paraphrased, not quoted)

- Harvey Randall, with Tim Clark, "Videogame collectibles don't have to suck, argues seasoned dev: 'I'm lookin' at you, Korok Seeds'", PC Gamer, March 31, 2025 ([article](https://www.pcgamer.com/games/adventure/videogame-collectibles-dont-have-to-suck-argues-seasoned-dev-im-lookin-at-you-korok-seeds)). Read.
- Catherine Lewis, "'I'm lookin' at you, Korok Seeds': Former Diablo and Ghost of Tsushima dev outlines what makes a good collectible", GamesRadar+, March 31, 2025 ([article](https://www.gamesradar.com/games/the-legend-of-zelda/im-lookin-at-you-korok-seeds-former-diablo-and-ghost-of-tsushima-dev-outlines-what-makes-a-good-collectible-and-dunks-zelda-breath-of-the-wilds-worst-grind-into-c-tier)). Read; headline shortened here.
- Joel Franey, "A Short Hike dev says 'Where's Waldo moments' like Zelda: Breath of the Wild's Korok Seeds help 'to stop you getting too bored' when traveling around in open world games", GamesRadar+, July 17, 2025 ([article](https://www.gamesradar.com/games/open-world/a-short-hike-dev-says-wheres-waldo-moments-like-zelda-breath-of-the-wilds-korok-seeds-help-to-stop-you-getting-too-bored-when-traveling-around-in-open-world-games)). Read.
- Kristen G. Rosario, "Thanks to Hestu's Gift, Breath of the Wild Director Confirms that Korok Seeds are Actually Just Korok Poop", Zelda Dungeon, January 1, 2018 ([article](https://www.zeldadungeon.net/?p=126854)). Read.
- Corey Brotherson, "Developers Reveal How Yooka-Laylee Reinvents the 90s Platformer", PlayStation Blog, July 11, 2016 ([article](https://blog.playstation.com/?p=177979)). Read.
- Xav de Matos, "Interview: Hunting orbs with Crackdown 2's Billy Tomson and James Cope", Engadget, May 27, 2010 ([article](https://www.engadget.com/2010-05-27-interview-hunting-orbs-with-crackdown-2s-billy-tomson-and-jame.html)). Read.
- Kyle Hilliard and Ben Reeves, "Mario's Developers On Hat Capture And Peach's Love For Mario", Game Informer, June 17, 2017 ([article](https://www.gameinformer.com/b/news/archive/2017/06/17/marios-developers-on-hat-capture-and-peachs-love-for-mario.aspx)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
