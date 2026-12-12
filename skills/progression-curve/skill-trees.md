# Skill trees, talent trees and tech trees

How to check a tree of unlockable nodes bought with points: the budget against the cost of everything, which nodes are real choices, prerequisites, how many builds exist, and whether players can change their minds. Pace when points arrive with the [level table](SKILL.md) in this skill; design what each ability does with `ability-kit-design`.

## What the sources support

All are developer accounts or a writer's argument. None reports measured player outcomes for a tree.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Craddock 2018 (book excerpt on GamesBeat; read) | interviews with the *Diablo 2* team: David Brevik, Stieg Hedlund, Erich Schaefer and others | the tree replaced a design where any class could use any spell and spells came from random books; it borrowed from strategy-game tech trees; class-specific skills gave each hero a clearer identity; advanced skills needed points in earlier ones, and more points made a skill stronger, so early skills stayed useful; planning a build was meant to be part of the fun; 5 classes, 3 trees of 10 skills each, 1 point per level, and no character could max every skill; no reallocation until patch 1.13, about ten years later; the developers saw players feel only one build was viable, hoard points, and, in Brevik's words, become paralysed by the choice | why respec was left out (not stated); any measured effect |
| Holisky 2011 (Engadget; read), summarising Greg Street, lead systems designer on *World of Warcraft* | Street's Battle.net post on replacing the talent trees for *Mists of Pandaria* | percentage increments (10% damage against 5%) are not interesting choices; when most tiers hold an obvious pick for each role, choosing becomes a test with right answers; many specs had standard builds that left about 1 to 4 points free; one point per level stopped working as the level cap grew; the number of combinations made balancing every tree unrealistic; aim for fewer choices that each matter, situational choices (crowd control, movement, defence), and some abilities granted automatically | that fewer choices suits every game; player data |
| Grayson 2011 (PC Gamer; read) | the same post | Street's reasons stated the same way: the combinations, not a lack of fun talents, made the old model unfixable; standard builds copied from websites do not test player skill | anything beyond the post |
| Park 2026 (PC Gamer; read) | Aleksander Grøndal, executive producer of *Arc Raiders*, in a press Q&A | the reworked tree removes and adds skills and has players pick between alternatives instead of unlocking everything, which the team believes makes for more interesting choices and more playstyles; respec remains available | point totals; results of the change |
| Madigan 2013 (Game Developer blog; read) | a writer on psychology in games, citing a consumer study the post summarises (Mogilner, Shiv and Iyengar 2012, *Journal of Consumer Research*; not read here) | an argument that showing all options at once (as *Syndicate*'s tree does) produces more commitment and less regret than showing them one at a time (as *Tomb Raider* 2013 does); in the summarised study, people shown chocolates one at a time were about twice as likely to switch their pick | that the effect holds for skill trees; the study's size or statistics |

## Procedure

1. **Say what the tree is for**: class identity, build variety, a reward for levelling, a long-term plan, or several. Each check below weighs differently by purpose.
2. **Compare the budget with the cost of everything.** Total points a player can earn by the cap (levels, quests, other sources) against the points to buy every node at every rank. The ratio says how much of the tree is chosen and how much is just collected. Then count the points needed to reach each deep node with its prerequisites, and how many deep nodes one budget can reach. A budget a point or two short of a second capstone reads differently from one that is clearly short.
3. **Sort the nodes**: real alternatives (they change how the player plays), increments (a bigger number), gates (bought only to reach something), and abilities that could be granted automatically. Street's complaint was about increments presented as choices.
4. **Look for dominance in each tier**, for each role or playstyle: when one option is better for that role, the tier is a test, not a choice. Compare options in the same unit (expected damage, time saved) before calling them alternatives. Count the points left free once the obvious picks are taken.
5. **Count builds**: options per tier multiplied across tiers, or point distributions across branches. That is the number a team would have to keep in balance; Street called the old count unrealistic. Decide how many builds are meant to be competitive, and for what.
6. **Set the cost of changing your mind**: free respec, a price, a reset at a milestone, or none. *Diablo 2* shipped with none and its developers saw hoarding and paralysis; *Arc Raiders* keeps respec while limiting what one build can hold. Decide what a wrong pick costs a new player.
7. **Decide how the tree is shown**: all options at once, or revealed in sequence. Madigan's argument for showing all at once rests on a consumer study, not a game test; treat it as a hypothesis.
8. **Measure in play** (`telemetry-plan`): pick rate per node within each tier, points held unspent by level, respec rate, and outcomes by build. A node nobody picks and a node everybody picks are both findings.

## Worked example: *Thornhold*'s tree

Synthetic. *Thornhold* is an action RPG with a level cap of 30. Players earn 1 point per level from level 2 (29 points) and 2 from quests: 31 in all. The tree has three branches. Each has five nodes of 3 ranks and a 1-rank capstone, unlocked after 15 points in that branch. No respec. Crits deal 1.5× damage.

**Finding 1 (calculation).** One branch costs 5 × 3 + 1 = 16 points; the tree costs 48. The budget buys 31 / 48 ≈ 65% of it. One capstone costs 16, so two cost 32: one point more than the 31 available. Players will notice the missing point and may look for it. **Levers:** if two capstones are meant to be impossible, make that clear (raise the unlock to 20 points, or say "one capstone"); if they are meant to be possible late, add one quest point.

**Finding 2 (calculation).** Blade, tier 1: *Keen Edge* gives +10% damage per rank; *Fine Point* gives +5% crit chance per rank. Each crit adds 0.5× damage, so 5% more crits adds 0.05 × 0.5 = 2.5% expected damage at most. *Keen Edge* gives at least four times as much for a damage build: a test, not a choice. **Lever:** turn them into alternatives that change play (damage after a dodge against damage on a charged attack) rather than tuning the numbers closer.

**Finding 3 (calculation, then judgement to test).** With no respec, points spent in a branch a player later leaves stay there. A player who puts their first 5 points into Blade and then switches still has 26, enough for one capstone (16) and 10 more; the cost is ranks, not the capstone. Whether players know that is another matter: *Diablo 2*'s developers saw hoarding without respec. Log points held unspent at levels 5 and 10 and whether players restart characters; if either is high, show the capstone cost in the tree, or test a free respec until level 10.

## Sources (paraphrased, not quoted)

- David L. Craddock, *Stay Awhile and Listen: Book II*, excerpt "Branching out: How limiting skill choices made Diablo 2 more fun", GamesBeat, July 1, 2018 ([excerpt](https://gamesbeat.com/branching-out-how-limiting-skill-choices-made-diablo-2-more-fun/)). Read.
- Adam Holisky, "Ghostcrawler on the philosophy behind the Mists of Pandaria talent trees", Engadget, December 8, 2011 ([article](https://www.engadget.com/2011-12-08-ghostcrawler-on-seeing-the-forest-for-the-talent-trees.html)). Read; Street's original Battle.net post not read.
- Nathan Grayson, "Blizzard tackle World of Warcraft talent revamp criticisms, say old model is 'unfixable'", PC Gamer, December 9, 2011 ([article](https://pcgamer.com/blizzard-tackle-world-of-warcraft-talent-revamp-criticisms-say-old-model-is-unfixable)). Read.
- Morgan Park, on the *Arc Raiders* skill tree rework, PC Gamer, September 23, 2026 ([article](https://www.pcgamer.com/games/third-person-shooter/you-cant-have-everything-in-arc-raiders-reworked-skill-tree-we-believe-that-creates-more-interesting-choices-and-supports-more-playstyles/)). Read.
- Jamie Madigan, "A Tale of Two Talent Trees", Game Developer blog, May 13, 2013 ([post](https://gamedeveloper.com/business/a-tale-of-two-talent-trees)). Read; the consumer study it summarises was not read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
