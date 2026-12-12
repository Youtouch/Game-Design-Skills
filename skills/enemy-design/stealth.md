# Stealth: detection, alerts and what the player is told

For enemies the player is meant to avoid or outwit unseen. It adds to steps 2–3 of the [enemy-design procedure](SKILL.md) (senses and states). The sources are practitioners' accounts and one designer's comparison of shipped games; treat each point as an option with a cost, not a rule.

## Procedure

1. **Choose how graded detection is.** Binary detection (seen or not, lit or dark) is quick to learn and makes cause and effect clear; graded detection (meters that fill with distance, light and time) allows richer states but is harder to read, especially for values people judge poorly, such as how far a sound carried (Wagar's comparison of *Mark of the Ninja*, *Metal Gear Solid*, *Dishonored* and *Thief*). Pick per sense, and match the audience and pillars.
2. **Specify each sense.**
   - *Sight:* zones rather than one cone (near and far, lit and dark), and whether detection builds over time inside a zone or is instant. *Splinter Cell: Blacklist* used several zones with different rates, a far zone with weak edges, and required a minimum number of the player's body points to be visible, so crouching behind cover is slower to detect than standing in the open (Thompson's account of Walsh).
   - *Hearing:* each sound with a range and a priority; whether range is measured through doorways and corridors or in a straight line (Blacklist measured through the level).
   - *Changes to the world:* doors, lights and missing colleagues that guards can notice, and for how long a change counts as recent (Blacklist kept a short history of object states).
3. **Write the alert ladder.** For each state (for example unaware, suspicious, investigating, alerted, searching, back to routine), give the trigger, the visible and audible signal, the timer, and where the enemy goes. Decide whether alerts leave a lasting change: *Dishonored* guards stayed slightly alert afterwards; Blacklist guards stayed alert while a threat was unresolved; *Thief* 1 and 2 differed on whether guards calmed down fully (Wagar; Thompson).
4. **Tell the player what the enemy knows.** Show whether the player is lit or hidden, show sounds the player makes, and show each enemy's awareness before it changes behaviour; *Mark of the Ninja* treated complete, readable information as the basis of planned play (Anderson). Have enemies say what they noticed ("the light's out"), which Blacklist used to explain its reactions. Specify these with `feedback-and-readability`.
5. **Set grace windows.** Time between first sight and full alert; whether a partial sighting sends the enemy to look at a last known position; whether a player close enough can act before an alarm. State each as a value.
6. **Keep the cost of being seen small enough to experiment.** Anderson placed a checkpoint between every meaningful encounter so players would try new approaches rather than repeat one safe method for fear of losing progress. Give every detection a way back: hide, flee, fight, or restart nearby.
7. **Limit motor demands where the design is about planning.** Anderson kept execution simple so failure came from the plan, not the hands.
8. **Choose difficulty levers.** Zone size and shape, build-up rate, hearing range (Blacklist scaled these by difficulty; see also step 8 of enemy-design).
9. **Test.** For each detection, record what caused it and ask whether the player could tell why. Note approaches players repeat because they are safe, and crossings where only one approach works.

## Worked example: *Lantern Row* courtyard

Synthetic. A third-person stealth game; pillar: *slow and careful*. The player crouch-walks at 2 m/s and sprints at 5 m/s; a sprint makes noise heard within 8 m. A guard stands 10 m from a 6 m wide lit courtyard the player must cross. Inside the guard's far sight zone the awareness meter fills in 2.5 s in light and 6 s in shadow, and drains at half that rate out of sight. The meter appears above the guard once it passes 50%.

| Crossing | Time in sight | Meter at the far side | Result |
|---|---|---|---|
| crouch, lit | 6 / 2 = 3.0 s | full at 2.5 s | seen every time |
| sprint, lit | 6 / 5 = 1.2 s | 1.2 / 2.5 = 48% | unseen; noise range 8 m does not reach the guard at 10 m |

**Finding 1 (calculation).** The only way across is to sprint, against *slow and careful*, and the courtyard is a single valid option. Levers: shadow over half the crossing (crouching 3 m lit fills 1.5 / 2.5 = 60%, then 3 m in shadow adds 1.5 / 6 = 25%, so 85%, unseen), a slower build-up in light, or a patrol that turns away on a readable rhythm.

**Finding 2 (rule trace).** A successful sprint leaves the meter at 48%, just under the point where it becomes visible, so the player never learns how close they came. Show the meter from the first moment it fills, so near misses teach (step 4).

**Finding 3 (calculation).** After a sprint, the meter needs 0.48 / 0.2 = 2.4 s out of sight to drain fully. A player who turns back within that time starts the next crossing partly seen. Decide whether that carry-over is intended; if so, it needs its own signal.

## Sources (paraphrased, not quoted)

- Tyler Wilde, report on Nels Anderson's stealth design rules for *Mark of the Ninja*, *PC Gamer*, December 3, 2012 ([article](https://pcgamer.com/stealth-game-design-mark-of-the-ninja)). Read: transparent logic, limited motor demands, limited cost of failure, and the observation that players repeat one safe method when failure is expensive. A report of a designer's account.
- Tommy Thompson, "Bringing balance to stealth AI in *Splinter Cell: Blacklist*", *Game Developer*, June 3, 2020 ([article](https://gamedeveloper.com/design/bringing-balance-to-stealth-ai-in-splinter-cell-blacklist)). Read: an account of Martin Walsh's GDC 2014 talk and a Game AI Pro 2 chapter; detection that builds over time, multiple sight zones, body-point visibility, sound priorities and level distance, object state history, barks, difficulty scaling.
- Celia Wagar, "Stealth Game Spotting Deconstruction", CritPoints, March 30, 2015, modified August 14, 2017 ([post](https://critpoints.net/2015/03/30/stealth-game-spotting-deconstruction/)). Read: a comparison of detection in four games, binary against graded detection, grace periods, alert persistence. A practitioner's blog; by its own account the *Thief* analysis is incomplete.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
