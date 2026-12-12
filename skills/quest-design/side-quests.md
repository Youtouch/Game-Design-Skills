# Side quests

How to plan and review the side content of a game as a whole: what each side quest is for, how it relates to the main story, what it costs to make, and which kinds of quest to make by hand or generate. The structure and state of each quest is in [quest-design](SKILL.md); where activities sit in an open world and how far apart they are is in [open-world activity density](../level-beat-chart/open-worlds.md).

## What the sources support

Developer accounts from forum Q&As, interviews and a GDC talk. None reports measured player behaviour.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| MCV staff 2016 (MCV/DEVELOP; read) | a forum Q&A with Pawel Sasko and Mateusz Tomaszkiewicz, quest designers on *The Witcher 3* | the team opposed fetch quests, defined as quests with little story that mainly add hours, and removed most of them; asking the player to bring something is fine when it leads to a meaningful conversation or choice; in an open world, paths and unusual solutions must be planned from the start, and the team preferred supporting more paths to blocking them; stories that could only be told through long cutscenes or dialogue were avoided | quest counts or measured results |
| Craddock 2016 (Shacknews; read) | the same Q&A | most side quests came from quest designers; designers pitch briefly and the team culls the list; a chosen pitch becomes a scenario that goes through several revisions, sometimes restarted; the designer lists the assets needed and builds a first version with placeholders | how many pitches were cut |
| Klepek 2015 (Kotaku; read) | interviews with Kuba Szamałek, senior writer, and Miles Tost, level designer, at CD Projekt Red | the team did not want quests to feel like chores; the quest team decided how many quests each area needed, and quest content set the size of the world rather than the other way round; a guideline of no more than 15 dialogue lines per quest was exceeded several times; writing had to be finished about six months before release; generated monster contracts were tried and replaced with hand-written ones because the results were unsatisfying | that the guideline was usually met |
| GamesBeat 2012 (read; byline is the outlet) | Bruce Nesmith, director of design at Bethesda, on *Skyrim*'s Radiant Story | generated quests can be placed in places the player has not been and tied to earlier events; using the system for the main quest was rejected as likely to play badly; job quests were limited to suitable givers such as innkeepers; players want only so many quests that do not advance the main story, so the team made many more hand-made pieces; Nesmith does not expect generated stories to match hand-made quality soon | how often players took generated quests |
| Fenlon 2025 (PC Gamer; read) | Ryosuke Horii, director of the *Like a Dragon* series, at GDC | side content linked to the main story; side stories that balance the player's emotions, lighter when the main story is serious and the other way round; side stories that deepen characters; letting players take a linear story at their own pace; players may spend more time on side stories than the main story | numbers of side stories |

## Procedure

1. **List every side quest with its purpose** (`quest-design` step 1): a place, a character, a mechanic, a choice, relief from the main story's mood. A list where most entries have only a reward as purpose is a list of chores.
2. **Mark each quest's link to the main story**: none, a character, a place, a theme, or a consequence. Decide how many should link and where.
3. **Lay the tone of side quests against the main story's chapters.** Where the main story is at its heaviest, check what the side quests nearby feel like.
4. **Find the fetch quests**: quests whose only content is collecting or delivering, with no conversation, choice or discovery. Add one of those, merge them, or cut them.
5. **Budget the slate**: dialogue lines, scenes, assets and testing for each quest, against what the team can make before writing must lock. Set a guideline per quest and expect some quests to exceed it.
6. **Decide what to generate.** Generated jobs suit repeatable work from fitting givers; anything meant to carry story is made by hand. Limit how many generated jobs are on offer at once.
7. **Pitch, cull, then build**: short pitches, a cull, a scenario with revisions, and a placeholder version before final assets. Plan for different routes and unusual solutions from the scenario stage.
8. **Playtest the slate** (`playtest-plan-and-report`): which quests players start, finish and abandon, and what they say each was about. Do not claim the slate raised play time without a comparison.

## Worked example: *Saltwind*

Synthetic. *Saltwind* is an open-world adventure with 40 side quest pitches. The writers can produce about 1,200 voiced lines of side quest dialogue before writing locks. Drafts average 45 lines per quest. 12 pitches have the player gather or deliver items with no conversation or choice beyond the hand-in. Chapter 3 of the main story is the darkest, and 8 of the 10 side quests in its region are also grim. A tavern board will offer generated hunting jobs.

**Finding 1 (calculation).** 40 quests × 45 lines = 1,800 lines, 50% over capacity. At 45 lines the budget fits 26 quests (1,200 ÷ 45 ≈ 26.7). Keeping all 40 means 30 lines each, which is still twice the *Witcher 3* team's guideline that it exceeded several times.

**Finding 2 (calculation, then judgement).** Cutting the 12 gather-or-deliver quests leaves 28, close to the 26 that fit, and removes the quests that match Tomaszkiewicz's definition of a fetch quest. Before cutting, check whether any of them can gain a conversation or choice cheaply; those may be the best value in the slate.

**Finding 3 (judgement).** Chapter 3's region offers grim side quests on a grim main story. Following Horii's practice, move one or two lighter quests into that region, or move grim ones elsewhere, and see in playtests whether players there take a break from the main story.

**Finding 4 (judgement).** Keep the tavern hunting jobs generated, given by the tavern keeper only, and limited to a few at a time. Do not let them carry story; Bethesda found that players want only so many quests that do not advance anything, and CD Projekt Red replaced its generated contracts with written ones.

## Sources (paraphrased, not quoted)

- MCV staff, "The Witcher 3 quest designers talk balancing story with gameplay and declaring war on 'fetch quests'", MCV/DEVELOP, May 5, 2016 ([article](https://mcvuk.com/the-witcher-3-quest-designers-talk-balancing-story-with-gameplay-and-declaring-war-on-fetch-quests/)). Read.
- David Craddock, "Witcher 3 quest designers talk design process, most difficult quest to create", Shacknews, May 5, 2016 ([article](https://www.shacknews.com/article/94509/witcher-3-quest-designers-talk-design-process-most-difficult-quest-to-create)). Read.
- Patrick Klepek, "How *The Witcher 3*'s Developers Ensured Their Open World Didn't Suck", Kotaku, October 6, 2015 ([article](https://kotaku.com/how-the-witcher-3s-developers-ensured-their-open-world-1734855380)). Read.
- GamesBeat, "Bethesda's Nesmith reflects on the difficult birth of Skyrim's 'Radiant Story' system", January 27, 2012 ([article](https://gamesbeat.com/bethesdas-nesmith-reflects-on-the-difficult-birth-of-skyrims-radiant-story-system/)). Read.
- Wes Fenlon, "Like a Dragon series director sums up why sidequests are essential to a great RPG with a single metaphor: 'a good main dish alone will not earn you a Michelin star'", PC Gamer, March 21, 2025 ([article](https://www.pcgamer.com/games/rpg/like-a-dragon-series-director-sums-up-why-sidequests-are-essential-to-a-great-rpg-with-a-single-metaphor-a-good-main-dish-alone-will-not-earn-you-a-michelin-star)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
