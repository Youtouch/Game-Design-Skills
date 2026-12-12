# Vehicle handling

For cars, karts, boats, hovercraft and other steered vehicles: choosing a handling model, writing it as parameters, and checking it against the track. The feel targets, forgiveness and tuning plan in [game-feel](SKILL.md) still apply; corner and road sizes belong in `level-metrics-sheet`.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| De La Cruz 2016 (Game Developer, from the author's blog; read) | a Unity developer's comparison of approaches, with commercial examples | physics models (per-wheel friction and suspension) give depth but have many interacting values, tip over easily and can feel buggy, so studios simplify with assists or added forces; arcade models start from nothing and add only the mechanics the game needs (no tire slip in *Mario Kart*, no drift in *Rocket League*); steering limits that shrink with speed (the article's example: about 10° slow, 2° fast); turning along a circle whose radius grows with speed, with a slide when the needed acceleration passes a limit; one simple collision shape is more predictable | which approach players prefer |
| Ghost Games on *Need for Speed Heat* handling (EA news post, undated; read) | the developer's description | big drifts had become the fastest way through corners, which the team saw as unrealistic; tuning now pushes each car toward grip ("race") or drift; drift can start from a throttle stab, brake bias, handbrake, or steering alone on extreme drift tuning, and the throttle now sets drift angle, with full throttle spinning the car | player results |
| Greenawalt on *Forza Motorsport* (PC Gamer, 2019; read) | interview with the series' creative director | testers tapped the stick against a turn to correct and spun, so a buffer sits between stick and physics, tuned separately for returning to centre and for moving away; rotation is clamped and scaled rather than raising inertia, which made cars understeer and drifts hard to recover; simulation steering removes both, and Greenawalt finds it hard on a gamepad | the buffer's values |

## Procedure

1. **Choose the model from the game's needs**: physics, arcade, or a hybrid. List the mechanics the game needs (drift, boost, jumps, collisions as play) and leave out the rest (*Mario Kart*, *Rocket League*).
2. **Write handling as parameters with units**: top speed, acceleration, braking, maximum steering angle by speed, lateral grip limit, and what happens past it (slide, spin, nothing).
3. **Derive turning from speed.** At speed v with lateral grip a, the tightest turn is r = v² / a. With a steering limit δ and wheelbase L, the steered radius is about L / tan δ. The smaller of the two limits the corner; where steering limits first, the car pushes wide however much grip it has.
4. **Filter the input.** Decide how stick movement reaches the wheels, including separate rates toward and away from centre (*Forza*). Correct unwanted rotation directly rather than by making the car heavier.
5. **Decide what drift is for** and whether it should be the fastest way through a corner. Choose how it starts and how the player holds its angle (*Need for Speed Heat*).
6. **Plan assists by input device**: what a gamepad player gets by default, what a wheel player can switch off, and what an assist does with the player's intent (`accessibility-review`).
7. **Keep collisions predictable**: a simple shape, and a correction that keeps the vehicle upright on bumps if tipping is not part of play.
8. **Check against the track** (`level-metrics-sheet`): each corner's radius against the speed a player arrives at and the radii from step 3.
9. **Tune on a test track** with variants side by side (game-feel step 7).

## Worked example: *Gullrun* hairpin

Synthetic. *Gullrun* is an arcade racer. Its car has a 2.5 m wheelbase, a top speed of 30 m/s, and a lateral grip limit of 1.2 g (about 11.8 m/s²). Maximum steering falls linearly from 10° at rest to 2° at top speed. The harbour hairpin has a 25 m radius.

| Limit | Fastest speed through the hairpin |
|---|---|
| Grip: √(25 × 11.8) | 17.2 m/s |
| Steering: the hairpin needs 5.7° (atan(2.5 / 25)), which the curve allows only up to | 16.1 m/s |
| Steering curve ending at 3° instead of 2° | 18.4 m/s, so grip limits instead |

**Finding 1 (calculation).** With the 2° curve, the steering limit, not grip, decides the hairpin: between 16.1 and 17.2 m/s the car has grip to spare but cannot turn tightly enough, which players may describe as understeer.

**Finding 2 (calculation).** Ending the curve at 3° lets grip decide the hairpin, but at top speed full lock now asks for a 48 m turn while grip allows no tighter than about 76 m, so the car slides at full lock near top speed. Decide whether that slide is a drift the game wants or a spin to filter out (step 4).

**Finding 3 (judgement, to test).** Either curve is defensible; which feels better is a test-track question, with the hairpin and a fast sweeper side by side.

## Sources (paraphrased, not quoted)

- Livio De La Cruz, "Implementing racing games: an intro to different approaches and their game design trade-offs", Game Developer, August 12, 2016, first posted on the author's blog ([article](https://gamedeveloper.com/design/implementing-racing-games-an-intro-to-different-approaches-and-their-game-design-trade-offs)). Read.
- Ghost Games, "Under the Hood: The Handling Model", *Need for Speed Heat* news, EA, undated ([post](https://ea.com/games/need-for-speed/need-for-speed-heat/news/under-the-hood-the-handling-model)). Read.
- Andy Kelly, "The secrets behind the exquisite handling of *Forza Motorsport*", PC Gamer, May 6, 2019 ([article](https://pcgamer.com/the-secrets-behind-the-exquisite-handling-of-forza-motorsport)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
