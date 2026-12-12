# Environmental storytelling

How to plan and check story told through a space: scenes staged with objects, damage, light and layout that the player pieces together, and traces that players' own actions leave behind. Covers what a scene is for, the one reading it is meant to give, the chain of clues, where players will look, scenes that imply actions the game cannot do, traces of play, how much may be missed, and how to test whether players read it. Choosing this channel among the others (told, enacted, evoked, emergent) is [narrative-design](SKILL.md) step 4 and [structures](structures.md); guiding movement with layout is in `level-metrics-sheet`.

## What the sources support

Practitioner accounts and one conceptual paper, plus two small player studies. None tests a staging technique against an alternative.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Carson 2000 (Game Developer; read) | Don Carson, formerly a show designer at Walt Disney Imagineering, applying theme park design to 3D games | the space carries much of the story; players should be able to tell where they are within about 15 seconds; staged scenes (broken doors, wrecks) lead players to their own conclusions about past events; places can change to show time passing; a trail of clues pulls players on; set rules for the world and do not break them; avoid elements added only because they look good; light, contrast and one detail at the end of a corridor guide attention; avoid clutter | measured effects |
| Worch & Smith 2010 (GDC slides; read through a third-party copy; Smith's blog confirms the talk) | Matthias Worch (Visceral Games) and Harvey Smith (Arkane Studios), level design workshop | definition: staging the space so the player can read its elements as a meaningful whole; the player pulls the story and brings their own experience to it; give a clear chain of cause and effect, use objects with meaning to the player, echo the game's premise, suggest who people were, and avoid scenes that imply actions the game cannot support; systems that keep traces (decals, breakage, bodies) let players see their own history, which needs spaces they return to | how often players read scenes as intended |
| Pitzer 2011 (Nieman Storyboard; read) | an interview with Harvey Smith | the player pulls the story from the space rather than having it pushed through dialogue; some things must be missable for finding them to mean something (the article's headline); every anonymous scene wastes a chance to say something about the game | numbers |
| Fernández-Vara 2011 (DiGRA; full text read) | a conceptual analysis of published games | stories built from traces (indices) of events that players reconstruct; traces of the world's history and of players' own history (bloodstains, dropped objects, bodies that guards find); traces need a world that keeps them | player data |
| Schleese 2016 (bachelor's thesis, TU Munich; read) | an online study, 45 players, a 270-second first-person scene based on a short film; gaze approximated by screen centre | players faced the story area about 69% of the time and none watched all of it; 6 overlooked the area at first because it looked unremarkable; a jukebox sharing a model with a story object was taken for something to use by 7; 12 were unsure what to do, expecting a goal; players split 23 to 22 between free exploration and a cutscene of the same story | eye tracking; balanced order (exploration always came first) |
| Brandse 2022 (HCI in Games, Springer; abstract only) | participants explored game environments and described them afterwards | particular elements of the environment conveyed narrative; participants reported more immersion in narrative environments | sample size and methods (not read) |

## Procedure

1. **Say what each scene is for**: the world's history, a character, a reminder of the premise, or showing the way. Mark whether its content is required to follow the game. Required understanding needs another channel too ([narrative-design](SKILL.md) step 6); a scene that only adds depth can be missable.
2. **Write the intended reading in one sentence**, then the clues that lead to it as a chain of cause and effect: what happened first, what followed, what was left. Each clue should be a consequence of the event, not a label for it.
3. **Choose clues the player can read and the game cares about.** Use objects whose meaning players already know, and tie the scene to the premise; a scene that could appear in any game says nothing about this one.
4. **Place clues where players will look.** Check what is visible from each entrance, in the first seconds and under the scene's lighting; lead the eye with one detail rather than clutter. Players will not look at everything, so give each step of the chain more than one clue and estimate the share of players who will see a full chain.
5. **Remove disconnects.** For each prop, ask what it suggests the player can do. A prop that looks usable but is not, or a scene that implies an action the game does not allow, sends players to test it. Keep non-interactive props visibly different from interactive ones, and keep the world's own rules.
6. **Let play leave traces where players return.** Decide which marks of the player's actions persist (damage, bodies, dropped objects), how long, and whether the route brings players back past them. Keep authored and player-made traces in the same visual language.
7. **Decide how much may be missed.** Optional scenes reward looking only if some players miss them; required content must not depend on them. Write down which scenes are optional on purpose.
8. **Test the reading.** After play, ask players what happened in the space before giving any hint, and compare with the sentence from step 2. Log time spent near each scene and which clues entered view, and count misreads and attempts to use props (`playtest-plan-and-report`, `telemetry-plan`).

## Worked example: *Wrenfield Mill*

Synthetic. A first-person exploration game set in a flooded valley. The miller's cottage should read: "the family left in a hurry when the dam broke, and the youngest went back for the dog." The chain has three steps, one clue each: a table set for a meal (step 1), a water line high on the walls with the door torn off (step 2), and a child's boot by the dog's empty kennel up the hill (step 3). In a playtest of 20, logs show the clues entered view for 70%, 60% and 40% of players. Asked what happened, 4 of 20 told the intended story. Six players tried to open a cupboard that has handles but no interaction.

**Finding 1 (calculation).** If players see clues independently, 0.7 × 0.6 × 0.4 = 17% see the whole chain, close to the 4 of 20 who retold it. The kennel clue is the weakest step.

**Finding 2 (calculation, then judgement).** With two clues for each step, each seen by 60% of players, a step is covered for 1 − 0.4² = 84% and the full chain for 0.84³ = 59%, under the same independence assumption. Put the second step-3 clue on the path from the cottage door, such as the dog's lead caught on the fence, rather than adding clutter inside.

**Finding 3 (judgement).** The cupboard is a disconnect: handles suggest it opens. Make it open to something small or remove the handles, and recheck attempts in the next test.

**Finding 4 (judgement).** The scene is optional, so missing it is acceptable, but the dam breaking is the premise of the game and must reach every player through another channel. Rerun the retelling question after the changes and compare with Finding 1; the independence assumption may not hold, since players who stop to look tend to see more.

## Sources (paraphrased, not quoted)

- Don Carson, "Environmental Storytelling: Creating Immersive 3D Worlds Using Lessons Learned from the Theme Park Industry", Game Developer (Gamasutra), March 1, 2000 ([page](https://www.gamedeveloper.com/design/environmental-storytelling-creating-immersive-3d-worlds-using-lessons-learned-from-the-theme-park-industry)). Read in full.
- Matthias Worch and Harvey Smith, "What Happened Here? Environmental Storytelling", Level Design Workshop, GDC 2010 ([slides, third-party copy](https://slidetodoc.com/level-design-workshop-what-happened-here-environmental-storytelling/)). Read in full; Harvey Smith, "GDC 2010", witchboy.net, March 14, 2010 ([post](https://www.witchboy.net/?p=621)), confirms the talk.
- Andrea Pitzer, "Harvey Smith on environmental storytelling and embedding narrative: 'It has to be possible to miss some things to make finding them meaningful'", Nieman Storyboard, January 14, 2011 ([page](https://niemanstoryboard.org/2011/01/14/harvey-smith-on-environmental-storytelling-and-embedding-narrative/)). Read in full.
- Clara Fernández-Vara, "Game Spaces Speak Volumes: Indexical Storytelling", DiGRA 2011 ([PDF](https://dspace.mit.edu/bitstream/handle/1721.1/100274/Game-Spaces-Speak-Volumes.pdf)). Full text read.
- René Schleese, "Observing the effects of first-person exploration in narrative gaming environments", bachelor's thesis, Technische Universität München, 2016 ([PDF](https://www.inf.uni-hamburg.de/en/inst/ab/hci/people/nikolaos-katzakis/schleese.pdf)). Read in full.
- M. Brandse, "Conveyance of Narrative Through Digital Game Environments", *HCI in Games* (HCII 2022), LNCS 13334, Springer, 2022 ([abstract](https://link.springer.com/chapter/10.1007/978-3-031-05637-6_9)). Abstract only.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
