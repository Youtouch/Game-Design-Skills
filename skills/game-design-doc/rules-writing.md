# Writing player-facing rules

How to write and test the rules players read: a board or card game rulebook, a quick-start sheet, a player aid, or the rules page of a digital game. A design doc is written for the team; a rulebook is written for someone who has never seen the game and has nobody to ask. Complexity on the cards themselves is covered by `card-game-design`; teaching through play, by `mechanic-introduction-plan`.

## What the sources support

All are practitioner guidance or accounts. None reports a measured comparison of rulebooks.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| MIT CMS.608 rules style guide (2014; read) | a course's style guide for student game projects | an introduction with the setting and an overview of play; an exhaustive component list; rules in the order events happen in play; how the first player is chosen; a tie-breaker; one sample turn step by step with pictures; pictures of setup; exceptions called out; real supply limits told apart from ones players can work around; one term for each thing, matching the labels on components; player aids that hold nothing the rules don't; short imperative sentences; numbered lists only where order matters; testers who read the rules and try to play without help | anything beyond student projects; measured effects |
| Ernest 2021 ("Writing Effective Rules"; read) | a designer's book excerpt, first written in 2013 for a DigiPen class | write for a newcomer who knows games but not this one; a ten-part order (preamble, summary, components, setup, sequence of play, end of game, clarifications, examples, strategy, variants), most parts optional; many readers skip the preamble and sidebars, so no rule may live only there; keep rules, hints and story apart; define terms before use and never use one word for two things; test wording by misreading it on purpose; cover normal cases clearly and leave exotic ones, since extra detail raises new questions; readers look things up out of order, so arrange for both learning and lookup | evidence beyond the author's experience and cited cases |
| Cephalofair 2015 (blog; read) | the designer of *Forge War* and *Gloomhaven* on writing the *Gloomhaven* rulebook | simpler core rules can still need a hard rulebook when open options create exceptions; blind testers, with no designer present, surface what a live explanation hides; the designer cannot see their own blind spots; the first draft drew many questions and led to 25 major changes; aim for a small core set of rules that covers every situation | how the 25 changes were counted or tested |
| Stegmaier 2023 (Stonemaier Games blog; read) | a publisher-designer's playtesting process | any rules question a blind tester asks is feedback on the rulebook, even when the answer is printed, since it shows the text could be clearer or easier to find; at least three waves of blind playtesting | rulebook structure (barely covered) |
| Wray 2018 (The Opinionated Gamers; read) | a reviewer, an attorney by profession, reading rules threads on BoardGameGeek | many rules questions come from not finding a rule, not from its absence; illustrated examples; watch groups read the rules and ask what they think a rule means; translation loses meaning; reminders on components and player aids; a "most overlooked rules" list; find sentences that read two ways; an editor reads as a newcomer would | counts: Wray's reading of threads is informal |

## Procedure

1. **Name the reader and the use**: a newcomer learning alone, a teacher explaining to a table, or a player looking something up mid-game. Most rulebooks serve all three; decide which section serves which.
2. **Order the book like play**: what the game is and how to win, components, setup, a turn, the end of the game; then clarifications, examples, strategy and variants, kept apart. Put the first player, the tie-breaker and supply limits where a reader will look for them.
3. **Fix the vocabulary.** List every game term with one meaning each, check that component labels and icons use the same words, and define each term before its first use.
4. **Keep rules out of the places readers skip**: story text, sidebars, captions, strategy tips. A rule may be repeated there, never live only there.
5. **Show, then state**: one complete sample turn, pictures of setup, and an illustrated example for each rule that testers misread.
6. **Hunt ambiguity**: misread each rule on purpose; look for sentences with two readings, actions whose order is unclear, and words used for two things. Call out exceptions. Cover normal cases fully before rare ones.
7. **Build the lookup layer**: headings a reader can scan, a player aid that matches the rules exactly, reminders on components, and a list of the rules most often missed.
8. **Blind test** (`playtest-plan-and-report`): give groups the rules and components without the designer, record every question with the section it concerns and whether the answer is already in the text, and ask afterwards what they think key rules mean. Repeat in waves. Sort the results: missing rule, rule present but not found, rule found but read two ways.

## Worked example: the *Hedgerow* rulebook

Synthetic. *Hedgerow* is the two-player family card game from the [card-game-design example](../card-game-design/example.md). Its 12-page rulebook went to three families who played without the designer. Nine questions were logged, four of them distinct.

| Question | Groups asking | Answer in the text? | Where |
|---|---|---|---|
| Who goes first? | 3 | no | — |
| Does a creature "discarded" by an effect go to the same pile as discarded cards? | 3 | no: "discard" names both the pile and a creature leaving play | p. 6, p. 9 |
| Can seeds carry over to the next turn? | 2 | yes | sidebar, p. 5 |
| What does "Glow" do? | 1 | yes | glossary, p. 12 |

**Finding 1 (count).** Three groups out of three hit two gaps: the first player, and "discard" used for two things. These are rules to add or terms to split ("discard pile" and "remove from play"), not rewording.

**Finding 2 (count).** Two of the four distinct questions have answers in the text, but one sits only in a sidebar, which readers skip, and one only in a glossary at the back. Move the seed rule into the turn sequence on p. 5; define Glow on the card or at first use.

**Finding 3 (judgement, to test).** Three families is a small sample, and families who never asked may have played a rule wrongly without noticing. In the next wave, ask each group after play what they did with leftover seeds and with discarded creatures, and compare with the rules.

## Sources (paraphrased, not quoted)

- MIT OpenCourseWare, CMS.608 / CMS.864 Game Design, Spring 2014, written rules style guide, version 1.0 ([PDF](https://ocw.mit.edu/courses/cms-608-game-design-spring-2014/c2ac8e16ad060f36e9755db63310853b_MITCMS_608S14_WrittenGuide.pdf)). Read.
- James Ernest, "Writing Effective Rules", excerpt from *Games on Paper*, last updated April 9, 2021 ([PDF](https://crabfragmentlabs.com/s/Writing-Effective-Rules.pdf)). Read.
- "Writing rule books is hard", Cephalofair Games blog, March 16, 2015 ([post](https://cephalofair.com/blogs/chronicle/writing-rule-books-hard)). Read; the page read shows no byline.
- Jamey Stegmaier, "Tabletop Game Prototyping, Playtesting, and Development", Stonemaier Games blog, August 7, 2023 ([post](https://stonemaiergames.com/?p=25290)). Read.
- Chris Wray, "Ten Tips for Increasing Rules Clarity", The Opinionated Gamers, September 18, 2018 ([article](https://opinionatedgamers.com/2018/09/18/ten-tips-for-increasing-rules-clarity-article-by-chris-wray/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
