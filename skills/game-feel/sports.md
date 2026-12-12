# Adapting a real sport

How to check a game built on a real sport: which rules and timings to keep, which to change for play on a controller, what the player controls and what AI teammates do, and how fast the ball should be for the size of the field. The sport is the strongest metaphor a game can have (step 1 of [game-feel](SKILL.md)): players arrive knowing it. Team relationships and roles belong to `social-play-design`; written rules to [rules writing](../game-design-doc/rules-writing.md).

## What the sources support

Developer accounts, a designer's column and a publisher's own feature notes. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Adams 1999 (Game Developer; read) | Ernest Adams's design column | sports games are held to unusual accuracy because fans know the sport and watch it on television; the sport's design can't be changed to hide weak interface or AI; every rule must be right, down to small ones; realistic penalty frequency adds authenticity but frustrates players who didn't cause the foul, and *Madden* let players set referee strictness; some real timing is changed for play, such as slowing a pitch and widening the zone where it can be hit; cameras must suit where the action is (near the ball in hockey or basketball, spread out in baseball) and be fair to both players in local play; choose which roles to offer (player, coach, manager) and which seasonal events to include | arcade design; AI teammates; anything after 1999 |
| Alexander 2010 (Game Developer; read) | an interview with Mark Turmell (*NBA Jam*, *NFL Blitz*), then chief creative officer at EA Tiburon | spectacular moments mattered more to *NBA Jam* than realism, with dunks made higher and faster from playtest reactions; new players should get a great moment right away; some players are put off by the depth of simulation games and by realism when they don't know the sport; long animations that hold back control make games feel unresponsive; on-screen pause messages told players which character they controlled | measured effects |
| Randall 2025 (PC Gamer; read) | an interview with Dylan Allen, lead game designer, and Pierre Tarno, co-founder, at Sloclap, on *Rematch* | the ball must feel good to kick and also suit defenders, goalkeepers and midfield; a ball that travels too fast or far lets teams skip the midfield; a goalkeeper's long kick stops short of the far goal and usually gives the ball away unless a teammate is placed for it; duels are meant to feel like a fighting game; changing the ball's bounce or curve would make players relearn distances and timing | the values used |
| Caleffi 2024 (EA, official feature notes; read) | Thomas Caleffi, producer, with Keegan Sabatino and Brae Thompson, on *EA Sports FC 25* | AI teammates' runs and marking follow a role chosen by the player (31 roles at launch) and a familiarity level per player, which counts for roughly 10% to 40% of positioning depending on context; the formation sets defending without the ball and roles set movement with it; the player chooses tactics and changes them during a match; the AI handles movement on the pitch | how familiarity values were derived; whether players notice the change (it is the publisher's own description) |

## Procedure

1. **List the real rules and timings** and mark each: kept as is, changed for play, removed, or left as an option (like *Madden*'s referee strictness). Say who each change is for: fans who know the sport, or players who don't.
2. **Decide what the player controls**: one athlete for the whole match, the athlete nearest the ball with switching, or the team as coach or manager. Write what AI teammates do in each case and what the player can tell them.
3. **Size the field against ball and runner speed**: how long the longest pass or kick takes against how long a defender takes to recover. If the ball always beats recovery, play skips the middle of the field.
4. **Time each read-and-react moment** (shots, pitches, tackles): the ball's flight time against the animation the defender needs. Where the remaining time to decide is near zero, the defender is guessing; slow the ball, shorten the animation, or accept guessing on purpose.
5. **Check control during animations**: how long each animation holds control, and whether players can tell which athlete they control.
6. **Choose the spectacle**: which moments are exaggerated beyond the real sport, and what the first match shows a new player.
7. **Pick the camera per sport**: what must always be in view, and fairness when two players share a screen.
8. **Test with both audiences** (`playtest-plan-and-report`): fans who will check the rules and newcomers who don't know them.

## Worked example: *Kickline*

Synthetic. *Kickline* is 5-a-side online football, one athlete per player, on a 50 m pitch. Players run 7 m/s. A full-power kick leaves at 30 m/s; for this rough check the ball keeps that speed in the air. The goalkeeper's dive takes 0.3 s before it can stop a shot.

**Finding 1 (calculation).** A long kick from one penalty area to the other covers about 40 m in 40 / 30 ≈ 1.3 s. A defender caught 20 m upfield needs 20 / 7 ≈ 2.9 s to get back. Long balls will beat the defence and teams will skip the midfield, the risk Sloclap describes. Capping kick speed at 20 m/s makes the same ball take 2.0 s, still short of recovery; a shorter range for full-power kicks, as *Rematch* does for its goalkeeper, changes it more.

**Finding 2 (calculation).** A full-power shot from 12 m reaches goal in 12 / 30 = 0.4 s. With a 0.3 s dive, the goalkeeper has about 0.1 s to choose a side, so saves at that range are mostly guesses. Shot speed, dive time, or both need to change if saves should come from reading the shooter.

**Finding 3 (judgement).** Dropping offside would make the long balls in Finding 1 stronger still, so decide it together with kick range. For fouls, Adams notes that realistic penalty frequency frustrates players who didn't cause the foul; a strictness setting is one answer for private matches, but ranked online play needs one value. Test both choices with players who know football and players who don't.

## Sources (paraphrased, not quoted)

- Ernest Adams, "The Designer's Notebook: Designing and Developing Sports Games", Game Developer (then Gamasutra), September 24, 1999 ([article](https://gamedeveloper.com/design/the-designer-s-notebook-designing-and-developing-sports-games)). Read.
- Leigh Alexander, "Interview: EA's Turmell On *NBA Jam* Rebirth, Sports Game Accessibility", Game Developer, January 21, 2010 ([article](https://gamedeveloper.com/game-platforms/interview-ea-s-turmell-on-i-nba-jam-i-rebirth-sports-game-accessibility)). Read.
- Harvey Randall, "Rematch devs talk balls—specifically, how to balance the ball's feel with function" (headline continues with a quote), PC Gamer, June 30, 2025 ([article](https://www.pcgamer.com/games/sports/rematch-devs-talk-balls-specifically-how-to-balance-the-balls-feel-with-function-its-the-basic-brick-of-the-game-its-like-an-atomic-component)). Read.
- Thomas Caleffi, with Keegan Sabatino and Brae Thompson, "EA SPORTS FC 25 | FC IQ Deep Dive", Electronic Arts, August 21, 2024 ([post](https://www.ea.com/en/games/ea-sports-fc/fc-25/news/pitch-notes-fc-25-fc-iq-deep-dive)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
