# Player-made levels and sharing

How to plan and check a game where players build levels or games and share them: how much the editor offers, what a creation must pass before it is published, how players find good creations among many, and what a team must do by hand. Player creations are a second supply of content next to the team's own (step 3 of the [live content plan](SKILL.md)). Level layout itself is in `level-brief` and `level-metrics-sheet`; moderation rules for chat and other player behaviour are outside this file.

## What the sources support

Developer interviews and talks, and one designer's account of using an editor. Upload figures are studio statements without method.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Sheffield 2012 (Game Developer; read) | a report of a GDC Taipei talk by James Spafford, community manager at Media Molecule, on *LittleBigPlanet* | about 30% of players uploaded levels; within a month there were a million, and finding a good one meant going through about 30,000 pages; an automatic "cool levels" pick was learned and gamed by players; an achievement for collecting hearts led players to beg for hearts; forced star ratings were skipped, so most levels kept the default (Spafford: people rate only what they love or hate); only 5 of 40 tags were shown and players used the same ones; the sequel added simple lists, new tags, studio picks (a time bottleneck) and a web page for every level; the team regretted keeping the automatic picks; by 2012 about 5,000 levels were published a day | that the changes improved discovery in measured terms |
| Kerr 2021 (Game Developer; read) | an interview with Jen Simpkins, editorial manager at Media Molecule, on *Dreams* | a dedicated team plays new creations by sorting by "New", and its finds go into themed front-page playlists and weekly streams; players and creators do not want the same creators featured again and again; five things the team looks for (realism, polish, novelty, functionality, heart); recreations of other companies' games cannot be promoted, for copyright | how much play the picks bring |
| Calvert 2015 (Nintendo Life; read) | an interview with Yosuke Oshino, director of *Super Mario Maker* | buttons were cut to a minimum so anyone could use the editor; advanced features were held back because they would raise the barrier for new creators and make the editor intimidating; courses are shared on a server and rated with stars; spots where other players failed are marked; courses are found through a random challenge mode, featured lists and an "up and coming" list | how players used those lists |
| USgamer staff (undated; read; no author or date on the page) | an interview with Takashi Tezuka, Oshino and Yamashita of the *Super Mario Maker* team | to upload a course, its maker has to clear it; one course took its maker 50 hours to clear; the game does not force polished or balanced courses; more than three million courses had been uploaded at the time | anything about curation |
| Vogel 2015 (Nintendo Life; read) | a report of an Edge interview with Tezuka | makers know the layout and traps of their own course, so it ends up harder than they meant; very hard courses should be a small share of a product made for many players | data on player courses |
| Nutt 2015 (Game Developer; read) | the author's account of building and playtesting *Super Mario Maker* levels with other developers | the editor allows fast iteration; first versions were too long and repetitive and were cut down after testers' critique; completion percentages and stars are shown for each level; the author's view that strong curation is needed for the game to work | that the author's levels or views are typical |

## Procedure

1. **Set the editor's scope.** List what creators can build and what they cannot. Each advanced feature raises the barrier for a first-time creator (Oshino); decide which features wait, and how creators reach them.
2. **Set the gate to publishing.** What must a creation pass: the maker clears it (*Super Mario Maker*), a size or content check, a copyright rule. A maker's own clear proves the course can be beaten, not that it is fair: makers know their traps (Tezuka). Show players what others did, such as clear rate and where they failed.
3. **Estimate the supply.** Players × share who publish × creations each, per week. Compare it with how many creations players actually look at. Use your own data where it exists; the *LittleBigPlanet* 30% is one studio's figure.
4. **Plan discovery for new creations.** How long does a new creation stay where players will see it? Compute it from publishing rate and the size of the "new" list. Decide how unseen creations get a first audience.
5. **Check every rating and ranking for gaming.** For each signal (likes, ratings, plays, automatic picks, achievements tied to ratings), ask how a player would inflate it and what lazy use does to it. *LittleBigPlanet*'s forced ratings, heart achievement and learnable picks each broke this way.
6. **Plan human curation and its cost.** Who plays new creations, how many a day, and what they look for (*Dreams*' five qualities are one list). Studio picks are a bottleneck (Spafford); state how many creations the team can review against the supply from step 3, and rotate featured creators.
7. **Let creations leave the game.** A link or page for each creation, so players can share it outside the game, as *LittleBigPlanet 2* and *Dreams* did.
8. **Watch the whole funnel** (`telemetry-plan`): creators who start the editor, who publish, plays per new creation in its first day, and how plays spread across creations.

## Worked example: *Tilecraft*

Synthetic. A platformer with an editor has 200,000 monthly players. The team assumes, for planning, that 20% publish 2 levels a month. The "New" list shows 20 levels a page; 10,000 players browse it each day and most stay on the first page. One curator can play about 40 levels a day. The front page ranks by likes, and only players who finish a level can like it.

**Finding 1 (calculation).** Supply: 200,000 × 0.2 × 2 = 80,000 levels a month, about 2,700 a day. One curator reviews about 1,200 a month, 1.5% of what is published.

**Finding 2 (calculation).** With 2,700 new levels a day passing through a 20-slot first page, each level stays on that page for about 20 ÷ 2,700 of a day, roughly 11 minutes. A level published at night, when few browse, may get almost no plays.

**Finding 3 (calculation, then judgement).** If finishers like levels at the same rate, a level that 5% of players finish collects likes at a fifth of the rate of one that 25% finish, from the same number of plays. Ranking by likes alone pushes hard levels down, which may suit Tezuka's view that hard courses should be a small share, or may bury a community the game wants. Decide, then consider ranking by likes per finish or by likes per play.

**Finding 4 (judgement).** Give each new level a minimum number of plays (for example, through a random play mode) before it leaves "New", have the curator rotate featured makers, and give every level a shareable page.

## Sources (paraphrased, not quoted)

- Brandon Sheffield, "Media Molecule finds success and failure alike in Little Big Planet's sharing systems", Game Developer, June 27, 2012 ([article](https://gamedeveloper.com/business/media-molecule-finds-success-and-failure-alike-in-i-little-big-planet-i-s-sharing-systems)). Read.
- Chris Kerr, "Ad infinitum: Handling community curation on a cosmic scale in Dreams", Game Developer, October 14, 2021 ([article](https://www.gamedeveloper.com/marketing/ad-infinitum-handling-community-curation-on-a-cosmic-scale-in-dreams)). Read.
- Darren Calvert, "Interview: Yosuke Oshino On The Origins And Evolution Of Super Mario Maker", Nintendo Life, September 10, 2015 ([article](https://www.nintendolife.com/news/2015/09/interview_yosuke_oshino_on_the_origins_and_evolution_of_super_mario_maker)). Read.
- "The Super Mario Maker Team Speaks on the Game's Update, and the Future", USgamer, undated, page 2 ([article](https://www.usgamer.net/articles/takashi-tezuka-and-the-super-mario-maker-team-on-the-games-update-and-future?page=2)). Read; no author or date on the page.
- Mitch Vogel, "Takashi Tezuka Gives His Opinion on Hard Levels Made with Super Mario Maker", Nintendo Life, October 12, 2015 ([article](https://www.nintendolife.com/news/2015/10/takashi_tezuka_gives_his_opinion_on_hard_levels_made_with_super_mario_maker)). Read.
- Christian Nutt, "Super Mario Maker: Nintendo's essence, in your hands", Game Developer, September 2, 2015 ([article](https://gamedeveloper.com/design/-i-super-mario-maker-i-nintendo-s-essence-in-your-hands)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
