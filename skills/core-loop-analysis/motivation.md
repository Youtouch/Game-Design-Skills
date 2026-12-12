# Motivation hypotheses: what the models support

Step 6 of [core-loop-analysis](SKILL.md) asks which need or interest a loop serves. This reference says what three widely cited models rest on, what each can and cannot tell a designer, and how to turn a motivation label into a claim that a rule, a playtest or a measure can check. How to measure need satisfaction is in [playtest-plan-and-report/measurement.md](../playtest-plan-and-report/measurement.md); this file does not repeat it.

## What each model rests on

| Model | How it was built | What it supports | What it does not support |
|---|---|---|---|
| Self-determination theory applied to games (Ryan, Rigby & Przybylski 2006) | Three lab studies (89, 50 and 58 undergraduates, mostly women, playing assigned Nintendo games for 20–40 minutes) and one survey of 730 members of an online gaming forum (mostly men) | In those samples, players' reported competence and autonomy were associated with enjoyment and with wanting to play again; in the survey, relatedness was too. Associations held within and between players in the four-game study. | That any particular design feature produces those feelings. The features the authors list (below) are propositions from theory; the studies measured perceptions, not designs. The scales were new, some subscales had modest reliability, and the authors themselves call for wider samples, genres and longer-term study. |
| Player types (Bartle 1996) | The author's summary of a months-long debate, from 1989 to 1990, among about 30 experienced administrators of one commercial UK text MUD | A vocabulary of four interests (achieving, exploring, socialising, acting on other players) on two axes (players versus world; acting on versus interacting with), and an argument about how the mix of players in a MUD shifts. | Measurement or audience segmentation. The author says he is not taking a rigorous psychological approach and that the types are stereotypes, not descriptions of individual players. |
| Motivation components (Yee 2006) | 40 survey items, partly based on Bartle's types, answered by 3,000 players of four MMORPGs; components extracted statistically | Ten subcomponents grouped under three main components: achievement (advancement, mechanics, competition), social (socializing, relationship, teamwork) and immersion (including discovery, role-playing and customization). The three main components were nearly uncorrelated, so one player can score high on several. | Types that exclude each other, or results for other genres. The sample was self-selected through game portals, the data are self-reported and cross-sectional, and only four games were covered. |

Two findings matter most for design work. First, in Yee's data a player's interest in achievement said almost nothing about their interest in socializing or immersion; a design that serves one component need not lose players who hold another. Second, in Ryan and colleagues' survey, Yee's achievement component predicted lower mood after play, and both achievement and relatedness predicted more weekly hours. That is an association in one forum sample, not a finding that achievement loops harm players, but it is a reason not to treat time played as a sign of a well-served player.

## Features the theory proposes

Ryan, Rigby and Przybylski draw these from self-determination theory. They are hypotheses for a design to state and a playtest to check, not tested effects:

- **Competence:** chances to learn new skills, challenge that fits the player's current skill, feedback that shows progress, and controls that are quick to master.
- **Autonomy:** flexibility in how to move and which strategy to use, choice over tasks and goals, and rewards that inform the player rather than control what they do.
- **Relatedness:** connection with other people, expected to matter most where real players interact. Whether computer characters can serve it was an open question for the authors.

## How to use the models

1. **Tie each label to a rule.** "Competence" is not a finding. "The chain timing tightens across bands while the wilt warning stays readable, so improvement is visible" is a claim a rule trace can test. A label that no rule supports is a wish.
2. **Use player types as a coverage check, not as segments.** Ask which of the interests the design serves and which it leaves out on purpose. Do not assign players or percentages of an audience to types; neither source supports that, and Yee's data argue against exclusive types.
3. **Say which interests are out of scope.** A single-player puzzle game may serve no social interest, and that can be the right choice. Write it down so a later review does not read it as a gap.
4. **Separate the need from the reward.** A reward that tells the player how well they did fits the autonomy proposition above; a reward that exists to make the player return at a set time is a different design claim. Where that second kind is paid or time-gated, see [monetization-review](../monetization-review/SKILL.md).
5. **Name the observation that would contradict the hypothesis.** For competence: players who improve do not report or show it. For autonomy: players say they followed the only route. Then plan the check with [playtest-plan-and-report](../playtest-plan-and-report/SKILL.md), and use a validated measure only with the limits listed in its measurement reference.

## Worked application: Bramblewick sprout seed (synthetic)

Pillars: Plan, then move; Growth is temporary; Kind failure. The hero throws a seed onto moss; after 1.4 s a leaf opens and lasts L seconds (3.0 in bands 1–2, 2.5 in band 3, 2.0 in bands 4–5).

| Loop | Hypothesis | Rule that supports it | Observation that would contradict it |
|---|---|---|---|
| Throw and cross (seconds) | competence | chain slack shrinks across bands (S = L + 0.6 − 1.4: 2.2 s, 1.7 s, 1.2 s), so a player who improves meets a tighter test that is still passable | testers in bands 4–5 fail chains without being able to say why (the warning cue, not their skill, may be the problem; see `feedback-and-readability`) |
| Room route (a minute) | autonomy | only if rooms offer more than one route; the `design-deepening` review found rooms with a single valid option and proposed two-route rooms | testers describe every room as "the one way through" |
| Slower-wilt assist (offered after five failures in a chain room) | autonomy and competence together | the player chooses to take it; nothing changes without their choice | players feel pushed when it appears, or take it and then feel the room no longer counts; [difficulty-matrix/adaptation.md](../difficulty-matrix/adaptation.md) compares offered and hidden help |
| Social | out of scope | single-player; no shared state | — |

**Finding (rule trace).** The competence claim has rules behind it. The autonomy claim for rooms does not yet: with one valid route, the only choices left are when to throw and whether to take the assist. Either add the two-route rooms or drop autonomy from the room loop's hypothesis; do not keep the label without a rule that supports it.

## Sources (paraphrased, not quoted)

- Richard M. Ryan, C. Scott Rigby & Andrew Przybylski, "The Motivational Pull of Video Games: A Self-Determination Theory Approach", *Motivation and Emotion* 30, 347–363, 2006 ([doi](https://doi.org/10.1007/s11031-006-9051-8)). Author copy reviewed: the four studies' samples, measures and results; the proposed features for competence, autonomy and relatedness; the stated limits.
- Richard Bartle, "Hearts, Clubs, Diamonds, Spades: Players Who Suit MUDs", 1996 ([web](https://mud.co.uk/richard/hcds.htm)). Reviewed: how the types were derived, the two axes, the author's caveats. The page names no journal or conference; its note says it extends Bartle's 1990 article "Who Plays MUAs".
- Nick Yee, "Motivations for Play in Online Games", *CyberPsychology & Behavior* 9(6), 772–775, 2006. Full text reviewed (DOI not checked, so none is given): method, components, correlations between components, demographic and problematic-use findings. The paper has no limitations section; the limits listed above are my reading of its method.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
