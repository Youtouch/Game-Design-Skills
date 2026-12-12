# VR locomotion and comfort

How to check movement in a VR game: which ways of moving to offer, how fast and how smoothly the view moves, how turning works, and what the frame rate and the player's real body allow. In VR the camera is the player's head, so step 5 of [game-feel](SKILL.md) changes: the game moves the view only when it must. Comfort settings are also an accessibility question (`accessibility-review`); 3D cameras on a flat screen are in [camera-3d](camera-3d.md).

## What the sources support

A platform holder's guidelines and developer accounts. None reports measured rates of discomfort; the guidelines do not cite studies.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Meta 2025 (Meta Horizon OS developer guidelines; read) | the platform holder's design advice, updated December 17, 2025 | discomfort comes from seeing motion the inner ear doesn't feel; the inner ear senses changes in motion, not steady speed, so steady movement is often comfortable and acceleration should be brief and rare; teleports and snap turns avoid continuous motion but can disorient, which sound, blinks or short warps reduce; suggested speeds about 1.4 m/s walking and 2.8 m/s running; gentler smooth movement through instant switches between a few speeds, a series of small teleports, or movement limited to set directions; darkening or covering the edges of view during movement; keep camera height steady over rough ground; slow the camera before collisions rather than stopping it dead; default seated height to the player's reported height; a consistent frame rate is crucial | specific vignette strengths or snap angles; measured effects |
| White and Stevens 2018 (Game Developer, from Road to VR; read) | Paul White and Antony Stevens of Cloudhead Games on five years of locomotion work for *The Gallery* | moving the view with the stick while the body stayed still caused nausea; instant snap turns became a lasting comfort standard; body- and arm-steered movement made testers feel they were falling; teleporting with a chosen facing kept players safe and their cables untangled; the fade-to-black blink scaled its length with distance and used footstep sounds to keep a slow pace; a small team fully supported one method, then added free movement in a later episode because players asked for it; tailor locomotion to the game rather than offer many unrelated options | metrics (the team had none for fatigue or mental load) |
| Brown 2020 (PC Gamer; read) | Valve's video on *Half-Life: Alyx* movement, quoting Greg Coomer | three options: walking, blink teleport and shift teleport; the game reflects each player's real height, and hard-to-reproduce head bumps on low pipes turned out to come mostly from tall staff; making players duck before teleporting under an obstacle failed because they watched their destination, so teleport uses one standard body size; every teleport endpoint must be a valid place with a clear path, allowing squeezes a person could plausibly make | the heights or sizes used |
| Wawro 2015 (Game Developer; read) | interviews with E McNeill (*Darknet*), Chris Pruett (Robot Invader, *Dead Secret*) and Dan Hurd (Playful, *Lucky's Tale*) | for McNeill, smooth slowly accelerating rotation was worst and even quick stepped turns caused sickness, while fading out during rotation did not; Pruett's team removed all acceleration, found eased movement uncomfortable and constant speed better than expected, and saw testers uncomfortable almost at once when frame rate dropped below 60 for more than a moment; Hurd advised mostly 45° turns in level paths and 90° sparingly; some players felt ill focusing on objects very close to the face; all three said this was trial and error that could be wrong | anything on current headsets (the article dates from 2015) |

## Procedure

1. **List the ways of moving**: walking in the play space, teleport (blink, shift or other), smooth movement, vehicles, climbing, and scripted moves. For each, write what controls it, how fast it goes and how it starts and stops.
2. **Pick defaults and options** for the audience, and decide which the game fully supports and tests. Several methods cost testing time; Cloudhead supported one and added another later.
3. **Remove avoidable acceleration**: instant switches between a few speeds, no eased starts and stops, no camera shake or bob, no moving the view without the player's input.
4. **Set turning**: physical turning, snap turns (angle), smooth turning (speed) and seated play. Shape level paths so most turns are gentle.
5. **Size spaces for real bodies**: player heights, crouching, reach, and the play area. Decide whether teleport uses a standard body, and check clearances for the tallest and shortest players.
6. **Budget the frame**: the headset's refresh rate sets the time per frame (11.1 ms at 90 Hz, 13.9 ms at 72 Hz). Plan what happens when a frame is missed.
7. **Check close views**: walls, doors and objects the player can bring right up to their face.
8. **Test with people new to VR** (`playtest-plan-and-report`): sessions long enough for discomfort to show, a way to stop at once, and a record of which method and settings each tester used.

## Worked example: *Driftwood Lab*

Synthetic. *Driftwood Lab* is a VR exploration game with smooth movement by default. The main corridor is 120 m. Movement eases from standstill to a 5 m/s sprint over 0.5 s. Level paths turn 90° about six times a minute. A low pipe crosses the corridor at 1.7 m. The headset runs at 90 Hz.

**Finding 1 (calculation, then judgement).** The 5 m/s sprint is about 1.8 times the 2.8 m/s running speed Meta suggests. At 2.8 m/s the corridor takes about 43 s; at walking speed, 86 s. If that is too slow, shorten the corridor or add a teleport rather than speeding up smooth movement.

**Finding 2 (judgement).** Every start and stop eases over 0.5 s, which is acceleration on each move, the thing the guidelines and Pruett's testing point away from. Switch instantly between stopped, walking and running.

**Finding 3 (calculation).** Six 90° turns a minute, taken with 45° snap turns, means about 12 snap turns a minute for a seated player. Hurd's advice points to mostly 45° bends in the path. Reshaping the corridor into 45° bends, with the same number of bends, halves the snaps to 6 a minute.

**Finding 4 (judgement).** A 1.7 m pipe will hit the heads of tall players when the game uses their real height, the problem Valve's tall testers found. Raise it, or give teleport a standard body size as Valve did and check smooth movement separately.

**Finding 5 (calculation).** Each frame must finish in 11.1 ms. Name the scenes most likely to miss that and test them first.

## Sources (paraphrased, not quoted)

- Meta, "Locomotion comfort and usability", Meta Horizon OS Developers, updated December 17, 2025 ([page](https://developers.meta.com/horizon/design/locomotion-comfort-usability/)). Read.
- Paul White with Antony Stevens, "Lessons Learned From Five Years of VR Locomotion Experiments", Game Developer, April 20, 2018, first published on Road to VR ([article](https://gamedeveloper.com/design/lessons-learned-from-five-years-of-vr-locomotion-experiments)). Read.
- Fraser Brown, "Half-Life: Alyx's movement system was changed because tall testers kept getting stuck", PC Gamer, April 7, 2020 ([article](https://pcgamer.com/half-life-alyxs-movement-system-was-changed-because-tall-testers-kept-getting-stuck)). Read; Valve's video not watched.
- Alex Wawro, "Smooth moves: Designing VR games that won't make players sick", Game Developer, May 27, 2015 ([article](https://gamedeveloper.com/design/smooth-moves-designing-vr-games-that-won-t-make-players-sick)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
