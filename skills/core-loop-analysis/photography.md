# Photography games and photo modes

Reference for games where taking pictures is the main action, as in *Pokémon Snap*, *TOEM*, *Alekon* and *Beasts of Maravilla Island*, and for photo modes added to other games: what the camera is for, how photos are judged, making the judge see what the player aimed at, what a score rewards, subjects worth watching, how the player moves, and tools for expression. It extends steps 2, 6 and 7 of [core-loop-analysis](SKILL.md). A photo game as one side activity in a larger game is in [minigames](minigames.md); a camera the player steers in 3D in `game-feel` ([camera-3d](../game-feel/camera-3d.md)); collection goals in `progression-curve` ([collectibles](../progression-curve/collectibles.md)).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Olson 2024 (*Game Developer* blog; read) | a member of the *Beasts of Maravilla Island* team comparing it with *Pokémon Snap* and *Breath of the Wild* | a graded score (centred, close, facing the camera) can rank a photo the player liked below a plainer one and make one composition worth more than any other, which feels like work for a client rather than expression; required scores force players to discard photos they prefer; *Beasts* has no grades, keeps 10 to 20 extra slots per subject and lets players pick a favourite; requirements that are met or not (an angle, a body part, a behaviour) act like puzzles without judging beauty; score only for a clear purpose | how players responded to either approach |
| Gray 2021 (Nintendo Life; read) | a Nintendo of America post relayed by the site | *New Pokémon Snap* scores photos on the subject's pose, how large it appears, how directly it faces the camera and where it sits in the frame, much as the original did | the weights or thresholds |
| Kerr 2021 (*Game Developer*; read) | Lucas Gullbo of Something We Made on *TOEM* | photos are tagged with the objects in view and characters react to the tags; playtests showed photos often tagged with the wrong object, so checks were added for what was actually in focus; the player stands still while the camera is open, so the game can be played with a mouse alone; some things are visible only through the camera; each level has at least one important thing to see; a selfie mode gave a reason to dress up | how often tags were wrong before or after |
| Couture 2024 (*Game Developer*; read) | the *Alekon* team | scoring criteria meant to be easy to understand and objective, neither trivial nor so specific that they limit creativity, with tuning taking most of the effort (Max Shawabkeh); creatures pose because of what they want, such as one that poses when lanterns draw bugs; on-rails courses alone fell short in playtests, so free roam was added at the cost of more level geometry and separate rules; editing tools given as rewards | measured results |
| Sheridan 2021 (GamesRadar+; read) | Haruki Suzaki, director of *New Pokémon Snap* | the aim of making the creatures move naturally, so watching and photographing them is enjoyable in itself | how behaviours were chosen |
| Wojciechowski and Shelton 2022 (*Acta Ludologica*; read) | an exploratory review of photo modes, with quotes from players and industry | photo modes borrow camera controls (focal length, aperture, exposure, colour grading); player photography forms communities and is used by studios for promotion such as contests and themed challenges | anything general; the authors call it exploratory and give no method for choosing examples |

All are developer accounts, a relayed publisher post and one exploratory review; none measures how a way of scoring changes play.

## Procedure

1. **Decide what the camera is for.** A task set by someone in the game, a collection, a puzzle, or the player's own expression. Name the motivation hypothesis (skill step 6), because a score suits a task and can work against expression (Olson).
2. **Choose how photos are judged.** A graded score on named criteria such as size, facing, position and pose (Gray); requirements that are met or not (Olson); tags that characters react to (Kerr); or no judgement at all (Olson). Make criteria easy to understand, neither trivial nor so narrow they dictate the shot (Couture).
3. **Make the judge see what the player aimed at.** Decide how the game picks the subject (focus point, centre, size) and test it against what testers meant to photograph; *TOEM* added focus checks after wrong tags (Kerr).
4. **Check what the score rewards against what players like.** List the highest-scoring shot of each subject. If one pose beats every other composition, the score has replaced the player's eye (Olson). Keep extra slots and a chosen favourite so liked photos survive (Olson).
5. **Give subjects behaviour worth watching.** Make creatures and characters move and react for reasons of their own, and let the player provoke reactions with items (Sheridan; Couture). Each provoked reaction is a photo goal the player discovers.
6. **Decide how the player moves while shooting.** On rails fixes timing and angles; free roam costs level geometry and separate rules (Couture). Standing still while the camera is open cuts the controls (Kerr). Write the cycle for each mode (skill step 2).
7. **Place things to find through the lens.** At least one important thing per area, and some things visible only through the camera, such as far away or round a corner (Kerr).
8. **Add expression tools and test the tuning.** Offer camera controls, editing tools as rewards and a way to share (Wojciechowski and Shelton; Couture). Expect tuning the score to take most of the effort, and test it with players' own favourite shots (Couture).

## Worked example: *Kettlewood*

Synthetic. An on-rails creature photography game. A photo scores up to 40 for size, 30 for facing the camera and 30 for being centred, plus 500 for a sleeping pose. Each of 12 creatures needs a photo of 200 or more to open the next course. The album keeps one photo per creature. Testers take about 480 photos per course. In a playtest, 34 of 200 photos aimed at a creature were tagged as something else. All figures are assumptions.

**Finding 1 (calculation, then judgement).** The base criteria give at most 100, so any sleeping photo (500 or more) beats every awake photo, however well framed. One composition decides each creature. Cut the pose bonus to the scale of the other criteria, or move poses into separate goals that are met or not.

**Finding 2 (calculation, then judgement).** Keeping one photo per creature keeps 12 of about 480, 2.5%, and the game chooses which. Keep 10 extra slots per creature and let the player pick the favourite shown in the album.

**Finding 3 (calculation, then judgement).** 34 of 200 is 17% mistagged. A player needing 12 correctly tagged photos gets all 12 right with probability 0.83¹² ≈ 11%. Pick the subject from the focus point rather than the largest object, and retest.

**Finding 4 (judgement).** Testers asked to stop and wait for creatures to act. Add a short free-roam area to test the idea, and budget the extra geometry and rules it needs before extending it.

## Sources (paraphrased, not quoted)

- Michelle Olson, "The eye of the beholder: Measuring player success in photography games", *Game Developer* blog, September 16, 2024 ([post](https://gamedeveloper.com/design/the-eye-of-the-beholder-measuring-player-success-in-photography-games)).
- Kate Gray, "Nintendo Explains How Photo Evaluation Works In New Pokémon Snap", Nintendo Life, January 22, 2021 ([article](https://www.nintendolife.com/news/2021/01/nintendo_explains_how_photo_evaluation_works_in_new_pokemon_snap)).
- Chris Kerr, "Q&A: Designing the photogenic vignettes and camera play in snap-happy adventure *TOEM*", *Game Developer*, June 9, 2021 ([article](https://gamedeveloper.com/design/q-a-designing-the-photogenic-vignettes-and-camera-play-in-snap-happy-adventure-i-toem-i-)).
- Joel Couture, "*Alekon* lets players make the picture perfect photo album", *Game Developer*, September 16, 2024 ([article](https://gamedeveloper.com/design/alekon-lets-players-make-the-picture-perfect-photo-album)).
- Connor Sheridan, "New Pokemon Snap director explains how Pokken opened the way for more Poke-photography", GamesRadar+, April 19, 2021 ([article](https://www.gamesradar.com/new-pokemon-snap-director-explains-how-pokken-opened-the-way-for-more-poke-photography)).
- Łukasz P. Wojciechowski and Amiee J. Shelton, "The Creative Remediation and Promotional Use of Photographic Modes in Digital Games", *Acta Ludologica* 5(2), 2022 ([PDF](https://actaludologica.com/wp-content/uploads/2022/12/AL_2022-5-2_Study-2_Wojciechowski-Shelton.pdf)).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
