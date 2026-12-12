# Moral choices and reputation

How to plan and check moral choices in a game, and the systems that track them (morality meters, karma, reputation with groups): what the choices are for, whether the rewards make one side the right strategy, whether a meter helps or gets in the way, how the world reacts, and how to read what players chose. Companions' approval of the player is in [romance and relationships](relationships.md); branch costs are in [structures](structures.md), section 2; flags and quest state are in `quest-design`.

## What the sources support

One small qualitative study with a purpose-built game, one exploratory study of play in a commercial game (abstract read), one design analysis, and developer interviews. None measures how a change to a morality system changed what players chose.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Weaver and Lewis 2012 (*Cyberpsychology, Behavior, and Social Networking*; abstract and a university news report read) | 75 participants took a moral foundations questionnaire, then played the first act of *Fallout 3* on record and rated enjoyment and emotions | most players made moral choices and treated non-player characters as if they were real people; the questionnaire predicted differences in choices; antisocial choices raised guilt but did not lower enjoyment | other genres or later acts; the authors' own detailed figures, not read |
| Formosa and colleagues 2022 (*Games and Culture*; read) | 25 university students played a short visual novel with an always-visible good-to-evil meter, either matching common intuitions or reversed, then talked in small focus groups | indifference to the meter or rejection of it made up about half of what players said in both versions; with the intuitive meter more players used it as a moral guide, with the reversed one more treated it as a score and some found it confusing; players treating it as a score did not always maximise it; moral grounds were the commonest reason players gave for choices, and many chose what they would do in life; some disengaged (excusing theft, discounting victims they could not see) | other genres or samples; the authors list the small, narrow sample and self-reports as limits |
| Perdue 2011 (Game Developer blog; read) | a graduate student's analysis of several games | where one side's rewards beat a mix, the choice becomes strategy ("dominant moral strategy"): top powers gated by alignment in *inFamous*, dialogue options unlocked by high Paragon or Renegade scores in *Mass Effect*; choices without stats or power rewards (*Heavy Rain*, *Tactics Ogre*) are decided on their content; branching multiplies content cost; Perdue favours choices set in story context over scores | measured effects on players |
| Mirowski 2021 (Gamepressure; read) | an interview with Maciej Sulecki, designer at 11 bit studios, on *This War of Mine* | the team chose not to judge the player and dropped meters and coloured dialogue options; hard choices came from the setting's danger and scarcity; an act such as robbing takes time, giving room to hesitate, unlike a yes-or-no prompt; meaning comes from other characters' reactions, not cutscenes; some characters accept a killing that helps the group | the Frostpunk side the headline names: no Frostpunk developer is quoted |
| Mudgal 2012 (GamingBolt; read) | reports Josh Sawyer of Obsidian in a Reddit AMA | the *Fallout: New Vegas* reputation system let the world react in ways players could understand, and moved away from abstract good-and-evil scoring towards how characters and groups treat the player | how the system works in detail |
| BuckGB 2010 (GameBanshee; read) | relays an Xbox360Achievements.org interview with Josh Sawyer | each community and organisation in *New Vegas* tracks its own reputation; members notice the player's good and bad acts; standing changes how they treat the player, with benefits and penalties; a mixed standing has its own consequences, and some outcasts treat a mixed player better | the reasoning behind it |

## Procedure

1. **Say what the choices are for**: the player expressing who their character is, reflection on a hard question, or tension in a story. Decide whether the game judges choices (a meter, karma, labelled options) or leaves the judgement to the player, as *This War of Mine* does.
2. **Look for a dominant moral strategy.** List every reward tied to a side: powers, dialogue options, items, endings. Compute what a player who mixes choices can reach. If the best rewards need one extreme, many players will choose by reward rather than conscience (Perdue's argument). Remove the gate, reward each path differently in kind, or give mixed play rewards of its own.
3. **If a meter is shown, make it match intuition and expect it to be ignored.** In Formosa's study about half of what players said was indifference or rejection; a meter that matches common intuitions served more players as a guide, and a reversed one became a score. Write down, for each choice, which way the meter moves and whether most players would agree.
4. **Prefer reactions from people and groups to one score.** Track standing with each group or character, as *New Vegas* does, and let mixed standing mean something. Write what each group notices, what changes at each standing, and which characters prefer which standing.
5. **Build dilemmas from the setting's pressures.** Scarcity, danger and obligations to others make choices hard without labels. Where possible make the act itself take time (approaching, taking, leaving), not one prompt.
6. **Show consequences through reactions.** Characters' responses, changes in what others will do, who stays and who leaves. Let some characters disagree with the majority, as some *This War of Mine* characters accept a killing.
7. **Budget for what players will choose.** Players tend to choose as they would in life (Weaver and Lewis; Formosa), so expect fewer of them on cruel paths (a judgement from those studies, not a measured split), though choosing cruelly did not lower enjoyment in the 2012 study. Count the content on each branch against the share you expect to see it ([structures](structures.md)).
8. **Measure.** Log the split at each choice and where players reload to change a choice. Ask players afterwards why they chose; Formosa's players gave moral, emotional, self-interested, story and disengaged reasons. Treat such answers as reports, which may be rationalised after the fact.

## Worked example: *Larkspur Vale*

Synthetic. A fantasy role-playing game with 30 moral choices. Each moves karma by +10 (merciful) or −10 (ruthless), from 0. Tier 3 powers need karma of +200 or more, or −200 or less. Two towns, Ashby and Corrow, react only to karma. In testing, 85% of players spared a deserter in chapter 2; the execution branch leads to a 2-hour storyline. The meter moves +10 for executing a looter who stole medicine from a hospital.

**Finding 1 (calculation, then judgement).** With m merciful choices out of 30, karma ends at 10m − 10(30 − m) = 20m − 300. Reaching +200 needs m ≥ 25, so tier 3 asks for 25 of 30 choices on one side. A player who chooses mercy 70% of the time (21 of 30) ends at 120 and never gets there. That is a dominant moral strategy: make tier 3 depend on something else, or give each side and a mixed path its own tier 3.

**Finding 2 (calculation, then judgement).** At an 85 to 15 split, the 2-hour execution storyline is seen by about 15% of players, about 0.3 player-hours per player against 2 hours of work. Keep it if the choice needs a real alternative; otherwise shorten it and let its effects show through reactions.

**Finding 3 (judgement).** Executing a hospital thief as the "good" act will strike many players as wrong. Remove the meter change from that choice, or remove the meter and let the consequences carry it.

**Finding 4 (judgement).** Ashby and Corrow react to one karma number, so a player cannot be trusted by one and feared by the other. Give each town its own standing, with what each notices, and a mixed standing that some characters prefer.

## Sources (paraphrased, not quoted)

- Andrew Weaver and Nicky Lewis (Indiana University), "Mirrored Morality: An Exploration of Moral Choice in Video Games", *Cyberpsychology, Behavior, and Social Networking* 15(11), 610–614, November 2012 ([abstract](https://pubmed.ncbi.nlm.nih.gov/23017118/)); authors and affiliation from the university's news release, as reported by Phys.org, October 2012 ([report](https://phys.org/news/2012-10-moral-decision-making-video-games-mirror.html)). Abstract and report read; the full paper not read.
- P. Formosa, M. Ryan, S. Howarth, J. Messer and M. McEwan, "Morality Meters and Their Impacts on Moral Choices in Videogames: A Qualitative Study", *Games and Culture* 17(1), 89–121, 2022 ([full text on PhilArchive](https://philarchive.org/archive/FORMMA-5)). Read.
- Brandon Perdue, "Ethical Dilemmas and Dominant Moral Strategies In Games", Game Developer, August 18, 2011 ([post](https://www.gamedeveloper.com/design/ethical-dilemmas-and-dominant-moral-strategies-in-games)). Read.
- Jakub Mirowski, "On Moral Choices in Video Games - With Developers of Frostpunk and This War of Mine", Gamepressure, November 18, 2021 ([article](https://www.gamepressure.com/e.asp?ID=1512)). Read.
- Kartik Mudgal, "Project Eternity Dev: Fallout NV's Rep System and Alpha Protocol's dialogue system in consideration", GamingBolt, October 18, 2012 ([article](https://gamingbolt.com/?p=116939)). Read; the AMA itself not read.
- BuckGB, "Fallout: New Vegas Interview", GameBanshee, June 5, 2010 ([post](https://gamebanshee.com/kwwc8)), relaying an Xbox360Achievements.org interview. Read; the original interview not read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
