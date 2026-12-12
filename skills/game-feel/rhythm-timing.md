# Rhythm and timing windows

How to decide what an on-beat input is worth, how wide the window should be, and how to handle latency and drift. Applies to rhythm games, rhythm-action hybrids, and any game that judges inputs against music or a fixed pulse. Frame-based attack timing is in [combat-timing.md](combat-timing.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Clark on *Crypt of the NecroDancer* (Game Developer, 2014) | the designer's account of iteration and the designer's own input logs | a window of about 20% of the beat on each side (100 ms at 120 BPM) prompted Clark to widen it, and it felt best at 100%; players drifted off the beat when stressed and back after; a slow-moving correction ("autocalibration") shifted each player's beat toward their own timing, capped at half a beat; Clark concluded the challenge belonged in tactics, not timing | window sizes for games where timing is the challenge |
| DDRKirby on *Rhythm Quest* (devlog, 2021) | a developer's design notes on calibration | audio, visual and input latency are separate; a tap test measures input latency plus one of the others, never one alone; audio can be scheduled early to hide its latency, visuals that react to a press cannot; the author argues a short calibration with few taps is enough when bad taps are visible; *Rhythm Doctor* aligns audio and video first, then measures input | measured latency on any device |
| Johanas and Yamada on *Hi-Fi Rush* (CEDEC 2023, Game*Spark report in Japanese, two pages) | a director and lead designer's talk, through a press summary | off-beat presses are not rejected: the animation speeds or slows so the hit lands on the beat; grades appear only on combo finishers; misses get little or no feedback; the beat is shown through background, UI, a companion, sound and vibration; crowded fights were made mostly free of rhythm because many enemies blurred the beat; attacks on the beat still felt wrong until they followed the song's phrasing | window sizes (none were given); the effect on players beyond the team's playtests |
| Repp & Su 2013 (*Psychonomic Bulletin & Review*; first 100,000 of about 120,000 characters read) | review of laboratory tapping studies | people tapping to a beat tend to tap early, by about 20 ms for drummers and about 50 ms for other musicians and non-musicians in one study at 800 ms between beats; timing spread is lower with training; spread is larger with a visual pulse than an audio one | game inputs on controllers; any specific window size |
| Dvorak 2019 (PlayStation Blog; read) | Josh Joynes, level creator at Beat Games, interviewed by Beat Games' own marketing lead, on *Beat Saber* | maps placed by hand, starting from days of listening to the song; patterns follow instruments (bass low, vocals high, piano flowing, drums up and down) and lyrics; musical layers kept at every difficulty, with the top difficulty given its own intense lighting; each difficulty played repeatedly at different speeds, the easiest played as a child would, and every section of the hardest checked to be clearable in practice; one song's hardest map has 951 blocks | how patterns map to difficulty in numbers |
| Arguello 2019 (TechRadar; read) | short interviews with several music-game developers | *Soundfall*'s team first made on-beat play required, found it too punishing, and made it optional with a bonus; *Just Shapes & Beats* avoids pressing on the beat so players without rhythm can play | measured effects |

None of these sources gives a recommended window in milliseconds for a rhythm game. Treat any window as a value to test.

## Procedure

1. **Say what timing is for.** If precise timing is the challenge (a rhythm game), windows and grades are the difficulty curve. If the music sets the pace but the challenge is elsewhere (*NecroDancer*'s tactics, *Hi-Fi Rush*'s combat), lean toward forgiveness. Record this in `accessibility-review` as intended or incidental challenge.
2. **Choose what happens off the beat**: rejected (a miss), accepted with a grade, or accepted and moved onto the beat (*Hi-Fi Rush*). Decide where grades show, and whether a miss costs anything beyond the grade. Where the beat is not the main challenge, on-beat play can be optional with a bonus, as *Soundfall*'s team chose after a required version proved too punishing.
3. **Size windows as a share of the beat**, then convert: window in ms = share × 60,000 / BPM. The same 100 ms is 20% of a beat at 120 BPM and 33% at 200 BPM. Compare the window with the spread of real players' offsets (step 7): a window narrower than that spread turns ordinary variation into misses.
4. **Handle latency.** Schedule sounds ahead of time where the game can; calibrate audio against video, then input; keep calibration short and let players adjust the offset by hand.
5. **Expect drift under pressure.** Options: correct slowly toward each player's offset with a cap (*NecroDancer*), widen windows in demanding sections, or move the challenge out of timing. A correction can hide real skill differences, so say whether it is on in ranked or scored play.
6. **Show the beat on more than one channel** (sound, motion, a character, UI, vibration), because in tapping studies a visual pulse alone gives more timing spread than sound, and players who cannot hear need another channel (`accessibility-review`). Where a scene buries the beat, ease the timing demand there.
7. **Follow the music's phrasing.** Put signature actions on strong beats and routine actions on others; a hit on the beat can still feel wrong against the phrase (*Hi-Fi Rush* playtests). When notes are charted by hand for several difficulties, start from the music's parts (*Beat Saber* places bass low, vocals high, and gives piano and drums their own motions), keep some of the music in every difficulty rather than only thinning notes, and play each difficulty repeatedly: the easiest as its least practised players would, the hardest section by section to check it can actually be cleared.
8. **Log every judged input's offset** (signed, in ms) with section, player and device, and set windows from those distributions (`telemetry-plan`, `playtest-plan-and-report`).

## Worked example: *Lanternbeat* windows

Synthetic. *Lanternbeat* is a rhythm roguelike at 120 BPM (500 ms per beat). Moves are judged against the beat; a miss loses the move.

Playtest logs (synthetic, 12 players): in normal rooms, offsets average −35 ms with a spread (standard deviation) of 45 ms; in boss rooms, −70 ms with a spread of 60 ms. Treating offsets as normally distributed (an assumption to check against the histogram), the share of moves that count:

| Window, each side | Correction | Normal rooms | Boss rooms | Boss misses per 16-beat phrase |
|---|---|---|---|---|
| ±60 ms (12% of beat) | none | 69% | 42% | 9.3 |
| ±60 ms | calibrated once, at −35 ms | 82% | 61% | 6.3 |
| ±60 ms | follows each player's drift | 82% | 68% | 5.1 |
| ±100 ms (20%) | calibrated once | 97% | 85% | 2.4 |

**Finding 1 (calculation).** At ±60 ms with no correction, almost a third of normal-room moves miss before any pressure. In boss rooms, a calibrated ±100 ms window cuts misses from 58% to 15%, so about three quarters of those misses come from where the window sits and how wide it is.

**Finding 2 (calculation).** Calibration fixes the average offset but not the drift. Following drift adds 7 points in boss rooms; widening to 20% of a beat adds 24.

**Finding 3 (judgement, to test).** If timing is not the intended challenge (step 1), the ±100 ms calibrated row is the starting point, with a drift correction as an option. If it is the challenge, keep the narrow window for the grade but make only a wide one cost the move.

## Sources (paraphrased, not quoted)

- Ryan Clark, "Game Design Deep Dive: Finding the beat in *Crypt of the NecroDancer*", Game Developer (then Gamasutra), September 17, 2014 ([article](https://gamedeveloper.com/audio/game-design-deep-dive-finding-the-beat-in-i-crypt-of-the-necrodancer-i-)). Read.
- DDRKirby(ISQ), "Rhythm Quest Devlog 10: Latency Calibration", August 6, 2021 ([devlog](https://rhythmquestgame.com/devlog/10.html)). Read.
- John Johanas and Masaaki Yamada, CEDEC 2023 talk on *Hi-Fi Rush*, reported by Game*Spark, August 30, 2023 ([part 1](https://www.gamespark.jp/article/2023/08/30/133508.html), [part 2](https://www.gamespark.jp/article/2023/08/30/133508_2.html)). Read through a translated summary, not the original Japanese.
- Bruno H. Repp & Yi-Huang Su, "Sensorimotor synchronization: A review of recent research (2006–2012)", *Psychonomic Bulletin & Review* 20(3), 403–452, 2013 ([article](https://link.springer.com/article/10.3758/s13423-012-0371-2)). Read in part.
- Michaela Dvorak, "How the Beat Saber Devs Make Their Game Feel so Fun", PlayStation Blog, June 27, 2019 ([post](https://blog.playstation.com/?p=212986)). Read; an interview by Beat Games' own product marketing lead with its level creator Josh Joynes.
- Diego Arguello, "Slave to the rhythm: the developers banging a drum for music gaming", TechRadar, January 26, 2019 ([article](https://techradar.com/news/slave-to-the-rhythm-the-developers-banging-a-drum-for-music-gaming)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
