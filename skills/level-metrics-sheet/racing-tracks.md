# Racing tracks

How to check a racing track's layout: road width, corners against the speeds players arrive at, whether a corner can be seen in time to brake for it, where passing happens, and how hard and easy stretches alternate. Handling itself (grip, steering, drift) belongs in [game-feel's vehicle reference](../game-feel/vehicles.md); this file takes the handling numbers as given and checks the track against them.

## What the sources support

Three are developer accounts and one is a lecturer's analysis. None reports measured player outcomes beyond the single playtest figure noted.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| McMillan 2011 (Game Developer blog; read) | an analysis by a games design lecturer of *Initial D Arcade Stage 4*, *Maximum Tune 3* and *Gran Turismo 5*, with the author's own speed samples (sample size, cars and laps not reported) | describing a track by its racing line, clipping points (apexes), width, camber and height change; a corner is harder when the angle through its entry, clipping and exit points is sharper or those points are closer together; a rule of thumb of lanes about 1.6 car widths, so three cars fit across two lanes, with shoulders 50–75% of a car width; exits wider than entries; easier corners before tight ones; straights that do not carry the car past the speed the next corner allows; passing that comes from punishing a missed line, from width, traffic and alternate routes (*Maximum Tune* built for four players) | McMillan's width and speed-variation figures as established standards; anything about player experience |
| Gomes 2017 (Game Developer blog; read) | a level designer's account of the *WRC* games (WRC5 to WRC7) at Kylotonn | a corner's difficulty comes from the situation (speed, road width, grip, whether the danger is visible) more than its angle, so a light turn can be as dangerous as a hairpin; hidden curves stop players choosing a line, while clear views let them place their wheels; straights can be dangerous too; stages built as landmarks joined by roads, without repeating one pattern for miles; short linking sections of about 2 seconds, or at least a minute when they are the challenge; track length set by play time; spline points about every 10 m in detail work; playtests showed player inputs more than doubled from WRC6 to WRC7 | player satisfaction with the change |
| 34BigThings 2016 (developer blog; read) | the *Redout* team's own post | tension blocks of hard, acrobatic sections followed by recovery sections (long wide-radius or heavily banked turns); a mix of thrill sections and sections where the driver controls speed and line; a process: sketch the feelings on paper, lay out the track, build in engine, test-drive, add landmarks, revise | numbers (none given) |
| Burnout 3 deconstructed (PlayStation Blog, 2017; read) | Chris Walley (artist who built the track) and Alex Ward (director of design at Criterion at the time) on *Burnout 3: Takedown*'s Alpine track | roads about twice realistic width, because play was built around sliding, weaving through traffic and chaining boosts; wider roads reduce the sense of speed, so cars were made about twice as fast; dense roadside objects and a wide camera add to the sense of speed; Walley says boost adds about 10% speed but feels like about 50% | widths or speeds in metres; the post's author or exact date (neither on the page read) |

## Procedure

1. **Write the handling numbers the track depends on**: car width, top speed, acceleration, braking deceleration, and the sideways grip limit (from `game-feel` vehicles). State which simplifications the calculation uses (constant acceleration, flat road).
2. **Check widths**: the road against how many cars should fit side by side where, shoulders and run-off, and where the road narrows. Width changes difficulty and the sense of speed together (the *Burnout* account); decide both.
3. **List corners with their limits.** For each corner, the fastest speed through it is about `√(grip × radius)`, with grip as the sideways limit in m/s². Compute the speed a car arrives at from the previous exit and the straight's length, and the braking distance `(arrival² − corner speed²) / (2 × braking)`.
4. **Check sight lines** (step 4 of the [skill](SKILL.md)): from where can the driver first see each corner, or a marker for it? Compare with the braking distance plus a reaction allowance. A corner seen after the latest braking point can only be learned by missing it the first time, unless another cue warns of it; decide whether that is intended.
5. **Mark passing places**: where lines diverge, where braking zones are long, where the road is wide enough for two, alternate routes, traffic. Count them per lap for the number of racers the mode has.
6. **Chart the rhythm**: hard and easy stretches in order, with seconds for each. Check that hard blocks have recovery after them and that no one pattern repeats for too long. `level-beat-chart` can hold the chart.
7. **Place landmarks** so each section can be named and remembered, and check they do not block the sight lines from step 4.
8. **Test-drive and measure** (`playtest-plan-and-report`, `telemetry-plan`): lap and sector times by skill, where crashes and wall contacts cluster, where passes happen, and inputs per minute where the track is meant to be busy or calm.

## Worked example: *Harbor Loop*

Synthetic. *Harbor Loop* is a four-player arcade circuit racer. Cars are 2 m wide, reach 60 m/s, accelerate at about 6 m/s² (taken as constant), brake at 15 m/s², and hold up to 12 m/s² sideways. A 400 m straight runs from a sweeper exited at 30 m/s to a hairpin of radius 20 m. A crest hides the hairpin until the driver is 80 m from it. The road is 6 m wide. After the hairpin come two more hairpins within 8 seconds, then the start line.

**Finding 1 (calculation).** The hairpin allows about √(12 × 20) = 15.5 m/s. Accelerating from 30 m/s over 400 m would reach about 75 m/s, so the car arrives at its 60 m/s top speed. Braking from 60 to 15.5 m/s takes (3600 − 240) / 30 = 112 m and about 3 seconds.

**Finding 2 (calculation).** The hairpin shows up at 80 m, 32 m after the latest braking point. A driver who brakes the instant they see it still arrives at about √(3600 − 2 × 15 × 80) = 35 m/s, more than twice the corner's limit, before any reaction time. With no other cue, a first-time driver misses it. Options: move the crest, put a marker visible from 150 m or more, or tighten the sweeper so cars arrive slower.

**Finding 3 (calculation, then judgement).** Three cars side by side need 6 m with no gap; the road is 6 m. McMillan's lane rule of thumb would give about 6.4 m plus shoulders, but that is a rule of thumb, not a measured standard. Whether three-wide racing is wanted here is a design choice; at 6 m it is a squeeze.

**Finding 4 (judgement).** Three hairpins in 8 seconds before the start line, with no recovery stretch, make the lap end on its hardest block. That may be the climax you want; if so, check in testing where crashes and passes cluster there.

## Sources (paraphrased, not quoted)

- Luke McMillan, "A Rational Approach To Racing Game Track Design", Game Developer blog, September 6, 2011 ([post](https://gamedeveloper.com/design/a-rational-approach-to-racing-game-track-design)). Read.
- Benoit Gomes, "Racing Level design : The rally case", Game Developer blog, November 28, 2017 ([post](https://gamedeveloper.com/design/racing-level-design-the-rally-case)). Read.
- 34BigThings, "A word on racetrack design", studio blog, August 22, 2016 ([post](https://34bigthings.com/a-word-on-racetrack-design/)). Read.
- "Classic Levels Deconstructed: Burnout 3: Takedown's blistering Alpine track", PlayStation Blog, 2017 by the post's address ([post](https://blog.eu.playstation.com/2017/08/31/classic-levels-deconstructed-burnout-3-takedowns-blistering-alpine-track)). Read; author and exact date not shown on the page read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
