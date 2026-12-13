# Escape rooms

Reference for escape rooms and games built like them: a team in a physical or virtual room solves a set of puzzles against a time limit, with hints from a game master or the room. It covers how the puzzles are arranged (in sequence, open or in paths), giving every player in the team work, the kinds of puzzle, searching and what players may touch, hints, a time limit that suits the team, testing and resetting. It extends steps 7 and 8 of [puzzle-design](SKILL.md). Puzzles that split information between players are in [co-op puzzles](coop.md); escape rooms used for teaching are in `educational-game-design`.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Low and Elumir 2017, *2017 Escape Room Enthusiast Survey* | Online survey of 250 respondents recruited through enthusiast groups in June 2017; two-thirds enthusiasts, the rest owners, designers or consultants; the authors say it is not representative of players | An ideal team of about 4.3 (almost half chose 4); 71% preferring 60-minute rooms and 27% longer ones; in-room video and audio as the favoured hint methods and a game master entering the room as the least liked; two-thirds wanting to ask for hints, 15% wanting them unprompted; dislike of hint penalties; searching, blacklight and riddles as the most accepted tropes and outside knowledge or trivia as the least; experienced players disliking searching, red herrings and trial and error more strongly; puzzle design as the most common reason for both best experiences (logical flow, clever "aha" moments) and worst ones (too much searching, red herrings, leaps of logic, poor clues) | Typical players' views; success rates |
| Veldkamp 2022, PhD dissertation, Utrecht University | Studies of escape rooms in secondary science classes, including a review of 39 studies; cites Nicholson's 2015 survey of 175 rooms | Puzzle arrangements described as open, sequential, path-based or hybrid (after Nicholson); rooms usually built for one team of about 3 to 7; a loop of challenge, solution and reward, where the reward is a code or what the next puzzle needs; locks giving immediate feedback on an answer; players preferring puzzles that need each other, discovery and different kinds of thinking; time pressure energising teams but cutting reflection | Recreational rooms' success rates; Nicholson's own figures beyond those cited |
| Clare 2016, *Reality is a Game* | Blog summary of a framework from a 2015 book chapter by Markus Wiemker, Errol Elumir and Adam Clare | Mental puzzles (deduce, correlate, decipher) and physical ones (mazes, laser grids) that pace the room or suit players who prefer not to think hard; combined puzzles; a meta puzzle at the end built from the answers to earlier ones | Evidence for the framework |
| Spira 2016, *Room Escape Artist* | A reviewer's essay on hints | Hints as a response to a stalled team; hints that are quick, clear, actionable and not another puzzle; problems from garbled delivery, hints far from the puzzle, hints that ignore where the team is, bad timing and condescension; delivery fitted to the fiction when it does not cost clarity | Which method players prefer |
| Melendez 2015, *Fast Company* | Interviews with three escape room company founders (Derek Anderson, Victor Blake, Chris Ricard) | Rooms built as separate sub-games joined into a larger puzzle; every object as part of the interface, with hardware chosen so players can only work what is meant to be worked (such as unusual screw heads); sensors that track progress and adjust hints; theme and story first; testing each sub-game alone for clarity, enjoyment and durability | Measured outcomes |
| Wilkinson and Little 2021, *Journal of Science Communication* | Commentary with interviews of creators at five institutions | Telling players plainly which objects they may and may not handle, after a stray scrap of paper was treated as a clue; puzzles the creators thought easy proving hard for others | Recreational rooms in general |

Only the survey and the dissertation's studies collect data, and the survey reflects enthusiasts. The rest are a framework summary, an essay, a news feature and a commentary.

## Procedure

1. **Choose the arrangement.** Sequential, open, in paths or a hybrid (Nicholson, in Veldkamp). Draw it as a puzzle dependency chart (`puzzle-design` step 7) and count how many puzzles are open at each moment.
2. **Give every player work.** Compare the open puzzles with the team sizes the room sells to; enthusiasts' ideal is about four (Low and Elumir), and rooms are often built for three to seven (Veldkamp). A single chain leaves most of a large team waiting. Prefer puzzles that need several people and different kinds of thinking (Veldkamp).
3. **Mix the kinds of puzzle and end on a meta puzzle.** Balance mental and physical puzzles, and consider a final puzzle built from the earlier answers (Clare). Avoid outside knowledge and trivia, the least accepted trope (Low and Elumir).
4. **Make every step give feedback.** Each solution should open something or hand over what the next puzzle needs (Veldkamp), so the team knows at once that it was right.
5. **Limit searching and mark what is not part of the game.** Count the hidden items a team must find; heavy searching and red herrings are the most common complaints (Low and Elumir). Tell players what they may not handle (Wilkinson and Little), and use hardware that only lets them work what is meant to be worked (Melendez).
6. **Design the hints.** Let teams ask, since most enthusiasts prefer that (Low and Elumir); give hints that are clear, actionable and near the puzzle, timed to the team's progress (Spira), and track progress, with sensors if the room has them (Melendez). Prefer a screen, audio or an in-character device to a game master walking in (Low and Elumir; Spira), and think twice about penalties for hints (Low and Elumir). Write the hint ladder as in `puzzle-design` step 8.
7. **Fit the time limit to the team.** Sixty minutes is the common preference (Low and Elumir). Estimate the finishing time for the smallest and largest team the room sells to, and plan hints to close the gap. Expect time pressure to cut reflection where reflection matters (Veldkamp).
8. **Test each sub-game, then the room, then the reset.** Test sub-games alone for clarity, enjoyment and durability (Melendez), then whole runs with outside testers, since designers misjudge difficulty (Wilkinson and Little). Time the reset between sessions. Log where teams stall and which hints they take.

## Worked example: *Mossreach Observatory*

Synthetic. A 60-minute room for 2 to 6 players. Nine puzzles form a single chain, each taking about 6 minutes once a team reaches it, followed by a 6-minute meta puzzle. Fourteen hidden items must be found. The game master enters the room to give hints.

**Finding 1 (calculation, then judgement).** The chain needs 9 × 6 + 6 = 60 minutes with one puzzle open at a time, whatever the team size; a team of six has five people waiting most of the hour, and no team has slack. Regroup the nine puzzles into three paths of three feeding the meta puzzle (step 1).

**Finding 2 (calculation, then judgement).** With three paths, a team of three or more can work all paths at once and reach the meta puzzle after about 3 × 6 = 18 minutes; a team of two works two paths and then the third, about 36 minutes. Total about 24 and 42 minutes. Add puzzles or depth to fill the hour for large teams, and plan earlier hints for pairs (steps 2 and 7).

**Finding 3 (calculation, then judgement).** If a team finds each hidden item with a 95% chance, it finds all fourteen with 0.95¹⁴ ≈ 49%. About half the teams will need a hint for searching alone. Cut the hidden items, mark searchable areas and say what is off limits (step 5).

**Finding 4 (judgement).** A game master entering the room is the hint method enthusiasts like least (Low and Elumir). Move hints to a screen or an in-character device in the observatory's fiction, and let teams ask (step 6).

## Sources (paraphrased, not quoted)

- Lee-Fay Low and Errol Elumir, *2017 Escape Room Enthusiast Survey*, version 1.1, August 2017 ([pdf](https://thecodex.ca/wp-content/uploads/2017/09/2017EscapeRoomEnthusiastSurveyV1.1.pdf)).
- Alice Veldkamp, *No Escape! The rise of escape rooms in secondary science education*, PhD dissertation, Utrecht University, 2022 ([pdf](https://www.fisme.science.uu.nl/publicaties/literatuur/2022_thesis_veldkamp.pdf)). First 100,000 characters read; Nicholson's 2015 survey is cited from here, not read.
- Adam Clare, "A Framework For Understanding Escape Room Games", *Reality is a Game*, May 16, 2016 ([post](https://www.realityisagame.com/archives/3464/framework-understanding-escape-room-games/)), summarising Markus Wiemker, Errol Elumir and Adam Clare, "Escape Room Games", in *Game Based Learning*, 2015. The chapter itself was not read.
- Lisa Spira, "Hints and Hinting Systems [Room Design]", *Room Escape Artist*, October 2, 2016 ([article](https://roomescapeartist.com/2016/10/02/hints-and-hinting-systems-room-design)).
- Steven Melendez, "How To Design An Escape Room", *Fast Company*, November 25, 2015 ([article](https://www.fastcompany.com/3053917/how-to-design-an-escape-room)).
- Clare Wilkinson and Hannah Little, "'We had to be very clear that they weren't going to try to break into any of the cases': what potential do 'escape rooms' offer as a science communication technique?", *Journal of Science Communication* 20(1), C07, 2021 ([article](https://jcom.sissa.it/article/pubid/JCOM_2001_2021_C07/)).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
