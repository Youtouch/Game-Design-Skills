# Achievements and trophies

How to design and check a game's list of achievements or trophies: what the list is for, how each one is built and completed, how its counts compare with the game itself, which ones hide or push unwanted play, and how to read unlock rates. The main progression curve is in [SKILL.md](SKILL.md); why players want goals at all is in `core-loop-analysis` (motivation reference).

## What the sources support

Two peer-reviewed studies of achievement systems, one large observational study of trophy data, two developers' accounts, and one developer's opinion. None tests whether a change to an achievement list changed how long people play.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Hamari and Eranti 2011 (DiGRA; paper read) | over 1,000 hours of play in 9 Steam games (475 of their 720 achievements completed by the authors), a review of other systems, and interviews | an achievement has a signifier (name, image, description), completion logic and rewards; the logic has a trigger (by the player or the system), pre-requirements set before play (mode, difficulty, class), conditions during play, and a multiplier (how many times); rewards count in the achievement system, in the game, or outside both; check the description against the logic, since a description can be vague on purpose; more conditions make a handicap challenge; achievements that do not fit the game can lead to disruptive play | effects on play, which the authors leave to future research |
| Jakobsson 2011 (*Game Studies*; read) | two years of ethnographic study of an Xbox 360 player community, mostly Swedish, through podcasts, forums, interviews and play | achievements work as a metagame across games; three loose approaches: casual players use them to extend a game, hunters chase points and grind easy ones, completists aim for every one in a game; players compare public records; many care about achievements and dislike that they shape their play; harms include playing disliked games for points, grinding, and boosting with other players or paid services | how common each approach is |
| Kwak 2022 (WebSci '22; arXiv version read) | trophy data for 13,792 PlayStation games and 377,938 trophies, with self-reported play times for 7,979 games | the commonest conditions are completing something, collecting something and defeating something; hidden trophies peaked above 25% per game in 2013 and 2015 and were about 10 to 15% by 2021; the typical number of trophies in full-price games fell from 51 to 13 by 2021; completion rates rose over time; completion falls as conditions get more repetitive, and shorter games have higher completion rates | causes: the data are observational |
| Barker 2011 (Push Square; read) | Dylan Cuthbert, head of Q-Games, in an interview with PlayStation Universe, reported | trophies are designed at about 70 to 80% of development, once features are known; *PixelJunk Eden*'s trophies needed patience and skill, and after release players preferred earning trophies through normal play, so the studio changed its aim to let good players collect almost all of them naturally; well-made trophies can lead players to parts of the game they would otherwise miss | completion figures |
| Nelson 2020 (Xbox Wire; read) | how solo developer Charles McGregor used feedback from the ID@Xbox community for *HyperDot* | players preferred achievements that unlock gradually, a mix of progression goals and playstyle goals, and skill-heavy ones only alongside others; requirements should fit the game (no 50-hour achievement in a 5-hour game, no 5,000 kills when the campaign has 500); mild extra counting is acceptable with a progress tracker; secret achievements only for spoilers, since players look up the rest; achievements can point players to a feature such as a level editor if they do not force grinding | that this community speaks for all players |
| Kessler 2023 (80.lv; read) | Fredrik Thailander, lead gameplay designer at Ubisoft Massive, on Twitter, reported, with replies | opinion that platform achievements narrow games, draw attention from the core experience and cost resources, and that each game should use rewards suited to it; others replied that achievements add a metagame and encourage replays | evidence either way |

## Procedure

1. **Say what the list is for.** A record of what the player did, a reason to explore, a challenge for players who have finished, a pointer to a feature. Ask whether the game's own progression would do the job better than a platform list, as Thailander argues, and keep anything required for progress out of a list players may ignore.
2. **Write each achievement in parts**: name, image and description; trigger; pre-requirements (mode, difficulty, character); conditions during play; multiplier; reward. Check the description against the logic: a player should be able to tell from the text what counts, unless vagueness is the point.
3. **Sort the list by how it is earned**: by playing normally, by exploring, by playing a different way (a handicap), by skill, by repetition, by luck, or with or against other players. Count each kind. If few come from normal play, good players will not collect most of them naturally, which was Q-Games' later aim.
4. **Compare every count with the game.** For each multiplier, find how many the main game provides (enemies, items, matches) and how long reaching it takes beyond the main game. Requirements far above the game's own amounts are grind; completion tends to fall as repetition rises. Add progress counters for any count.
5. **Trace what each achievement makes players do.** To each other: throwing matches, boosting with friends or paid services, griefing in public matches. To themselves: playing in ways they dislike. Achievements that do not fit the game can lead to disruptive play; change or remove those.
6. **Decide what is hidden.** Hide only what would spoil the story; show the rest with clear instructions, since players will look them up anyway.
7. **Plan when and at what cost.** Write the list once features are fixed (Q-Games starts at 70 to 80% of development), and budget the work, since Thailander counts it against work on the game.
8. **Measure.** Unlock rates for each achievement after launch, against what the list intended: story achievements should track how far players get, and a skill achievement that nobody earns or everybody earns has the wrong bar. Platform-wide rates are observational; do not read causes into them (`telemetry-plan`).

## Worked example: *Featherfall*

Synthetic. An 8-hour puzzle platformer with 40 achievements: 10 for finishing chapters, 12 for collections, 8 for skill (such as finishing a chapter without dying), 4 for counts, and 6 secret ones. The campaign has 300 feathers and about 400 beetles. One count achievement asks for 2,000 beetles defeated; after the campaign, a player can find and defeat a beetle about every 20 seconds. Two of the secret achievements cover story twists; four are for finding hidden rooms.

**Finding 1 (calculation, then judgement).** The beetle achievement needs 2,000 − 400 = 1,600 beetles beyond the campaign. At 20 seconds each, that is 32,000 seconds, about 8.9 hours, longer than the game. Lower it to a stretch just past the campaign's own count, such as 500, and add a counter.

**Finding 2 (calculation, then judgement).** Only the 10 chapter achievements come from playing normally: 10 / 40 = 25% of the list. A good player who does not hunt will miss most of it. Tie some collection achievements to amounts a careful first playthrough finds, and keep the skill ones as the challenge for those who want it.

**Finding 3 (judgement).** Four of the six secret achievements hide nothing about the story. Show them with descriptions that say what to find, and keep the two story ones hidden.

**Finding 4 (judgement).** "Finish a chapter without dying" does not say whether restarting from a checkpoint counts. Write down the logic (pre-requirement: chapter start; condition: no death and no checkpoint reload; multiplier: 1) and make the description say the same.

## Sources (paraphrased, not quoted)

- Juho Hamari and Veikko Eranti, "Framework for Designing and Evaluating Game Achievements", Proceedings of DiGRA 2011: Think Design Play ([paper page](https://dl.digra.org/index.php/dl/article/view/545)). Read in full.
- Mikael Jakobsson, "The Achievement Machine: Understanding Xbox 360 Achievements in Gaming Practices", *Game Studies* 11(1), February 2011 ([article](https://gamestudies.org/1101/articles/jakobsson)). Read.
- Haewoon Kwak, "You Have Earned a Trophy: Characterize In-Game Achievements and Their Completions", WebSci '22; arXiv version, May 2022 ([paper](https://arxiv.org/pdf/2205.15163)). Read.
- Sammy Barker, "Future PixelJunk Releases Will Feature Easier To Obtain Trophies", Push Square, August 28, 2011 ([article](https://www.pushsquare.com/news/2011/08/future_pixeljunk_releases_will_feature_easier_to_obtain_trophies)). Read; the PlayStation Universe interview itself not read.
- Mike Nelson, "How the ID@Xbox Community Influenced HyperDot's Xbox Achievement Design", Xbox Wire, January 31, 2020 ([article](https://news.xbox.com/en-us/2020/01/31/how-community-influenced-hyperdot-achievement-design/)). Read.
- Ana Kessler, "Achievements & Trophies Are "Bad for Gaming", a Ubisoft Designer Says", 80.lv, January 12, 2023 ([article](https://80.lv/articles/achievements-trophies-are-bad-for-gaming-a-ubisoft-game-designer-says)). Read; the original posts not read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
