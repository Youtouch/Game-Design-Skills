# Worked example: telemetry for *Bramblewick* band 4 rooms

Synthetic. The sprout seed chain ([atomizer](../mechanic-atomizer/example.md), [difficulty matrix](../difficulty-matrix/example.md)). Instrumented build: closed test. All numbers below are invented to show the arithmetic; none is data.

## 1. Questions

| Question | Decision it informs | Kind | Metric | Denominator | Result that would change the decision | How we learn why |
|---|---|---|---|---|---|---|
| In band 4 rooms, do players fail because the leaf wilts or because they misjudge the jump? | retune leaf lifetime (difficulty) or jump forgiveness (feel) | hypothesis: mostly wilt | share of failed attempts by cause | failed attempts in the room | wilt under half of failures: look at the jump, not the lifetime | 6 playtest sessions on the same rooms, think-aloud |
| Where do players stop playing? | where to add a checkpoint or move a room | exploratory | quits per room | players who reached the room | any room losing over 15% of those who reached it | short question on next launch: "why did you stop?" |
| Is the slower-wilt offer taken, and does it help? | keep, reword or drop the offer | exploratory | acceptance; completion after acceptance | players shown the offer | acceptance under 10%: test the wording | playtest: ask what they thought the offer did |

## 2. Events

| Event | Fires when | Fields | Serves | Logged or sampled |
|---|---|---|---|---|
| room_enter | player enters a room | room, build, session id, attempt number | quits, attempts | logged |
| seed_throw | seed leaves the hand | room, attempt, position, target surface | wilt vs jump | logged |
| leaf_jump | player jumps from a leaf | room, attempt, leaf lifetime left (s) | wilt vs jump | logged |
| fall | player falls into a pit | room, attempt, cause: leaf wilted under the player / jump short / other | wilt vs jump | logged, cause decided by the game at the moment of falling |
| room_complete | room exit reached | room, attempt | all | logged |
| assist_offer | slower-wilt offer shown | room, attempt, accepted (yes/no) | assist | logged |
| session_end | game closed or returns to menu | last room, time in session | quits | logged |

No position sampling: none of the questions needs paths, so none is collected. The session id is random per install and not linked to an account. Retention 90 days after the closed test (team decision, illustrative).

## 3. Reading one room (invented numbers)

Room 4-2: 300 players reached it; 240 completed it; 60 quit there. Completers made 960 attempts (4.0 each); quitters made 240 (4.0 each).

- **Attempts per completer:** 960 / 240 = 4.0. This is the number a dashboard of finishers shows.
- **Attempts per completion, counting everyone:** 1,200 / 240 = 5.0.
- **Quit rate among those who reached it:** 60 / 300 = 20%, over the 15% line in the question table. This is the finding the finishers' average hides.
- **Failures by cause:** 1,200 attempts − 240 completions = 960 failed attempts; suppose 610 wilt, 350 jump short. Wilt = 610 / 960 ≈ 64%, so the hypothesis holds for this room, and the lifetime (difficulty-matrix) is the lever to test first. The jump-short share (36%) is still large enough to watch in the playtest.

Before acting, check the logging: in one scripted run, fall into a pit both ways and confirm the cause field.

## 4. Verification plan

Tester plays rooms 4-1 to 4-3 from a script (three wilt falls, two short jumps, one quit) with a screen recording; the log must match event for event.
