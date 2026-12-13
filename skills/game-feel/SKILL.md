---
name: game-feel
description: Specify and review how controlling a character or object feels moment to moment - input, response, movement arcs, forgiveness windows, camera behaviour and polish - as tunable parameters tied to the level metrics they change. Use when a character "feels floaty", "stiff" or "unfair", when speccing movement, jumping or a camera, when tuning controls, or when a feel change might break level layouts.
---

# Game Feel

Game feel is how controlling something in the game feels from moment to moment. Steve Swink breaks it into input, response, context, polish, metaphor and rules. This skill turns a feel target into parameters a team can tune, and checks what each parameter changes elsewhere, above all the level metrics. Design only: describe behaviour and numbers, not code.

## Inputs

- The feel target in words (a metaphor: a heavy knight, a skittering mouse) and the verbs involved.
- Current parameters, if any: speeds, acceleration, jump height and distance, timing windows, camera settings.
- Level metrics that depend on movement (`level-metrics-sheet`).
- Platform, input device, and target frame rate.

## Procedure

1. **Name the metaphor and the verbs.** The thing being controlled sets expectations about weight and speed (Swink's metaphor component). Write two or three adjectives a tester could check ("quick to turn, slow to stop"). For a real sport, which players already know: [sports.md](sports.md).
2. **Specify each action as input → response → feedback**, with parameters and units: time to top speed, top speed, time to stop, turn behaviour, and when the action can be cancelled. For attacks (frames, advantage, combos, cancels, buffers, hitstop), see [combat-timing.md](combat-timing.md); for dodges, blocks and parries, see [dodge-block-parry.md](dodge-block-parry.md); for aiming with sticks and aim assistance, see [aiming.md](aiming.md); for actions against other players online, see [online-latency.md](online-latency.md). For cars and other steered vehicles, see [vehicles.md](vehicles.md); for planes, starfighters and spaceships, see [flight.md](flight.md). For swinging, grappling, wall-running, climbing and gliding, see [traversal.md](traversal.md). When the game offers a second, simpler scheme for the same actions, see [simplified control schemes](control-schemes.md); for touchscreens, see [touch controls](touch-controls.md). When the whole body is the controller, as in motion, dance and fitness games, the movement's effort and fatigue are part of the design: [movement and fitness games](exertion.md). Specify jumps by what the designer cares about, height and distance or time to apex, and derive the rest:
   - with time to apex *t* and height *h*: launch speed = 2h / t, gravity = 2h / t²;
   - with horizontal speed *v*, time to apex = distance to apex / v.
   This is standard projectile kinematics; recompute it rather than trusting a tuning file. Variable jump height (cutting the jump on release) and a stronger fall gravity change the arc shape; recheck distance after either. Shipped jumps are often not one parabola: Kelly-Sneed describes *Psychonauts 2*'s jump as four separately tuned phases (a fast launch under strong gravity, two low-gravity floats for steering, then a brief strong-gravity drop), with releasing the button ending the launch and first float early after a minimum time; *Action Henk* applies half the jump force at once and half over 0.2 s, so holding gives a higher jump. Treat each phase as one more parameter that moves reach.
3. **Tie parameters to metrics.** Every movement parameter changes what the levels can ask for. Record the reach it implies (`level-metrics-sheet`), and keep two numbers per metric: what the player must be able to reach comfortably, and the furthest reach any trick allows (for "must not reach" checks).
4. **Decide forgiveness explicitly.** Small windows widened in the player's favour make strict games feel fair. Maddy Thorson's account of *Celeste* lists examples: jumping for a short time after leaving a ledge, buffering a jump pressed just before landing, reduced gravity at the apex, nudging around corners, and wider wall-jump distance. *Psychonauts 2* shipped 0.2 s of coyote time, with each movement mode deciding what a late jump does and gravity briefly lowered so a late jump starts near normal height, and set a standing jump's horizontal speed to about 80% of running speed when the stick is fully pushed, so creeping to a ledge still clears gaps (Kelly-Sneed). Treat each as a tunable window with a value, state what it adds to reach (step 3), and decide where forgiveness must not apply because the precision is the challenge (`accessibility-review` separates the two). For inputs judged against music or a fixed pulse: [rhythm-timing.md](rhythm-timing.md).
5. **Specify the camera** against three goals from Itay Keren's side-scroller camera survey: keep attention on what matters, reflect the player's control, and keep motion comfortable. Choose behaviours per situation (follow window, snapping to platforms on landing, forward focus in the direction of travel, focus pulled by cues, region anchors) and state what the camera must always show: for example, everything the player needs to plan the next action. Make shake and strong motion optional (`accessibility-review`). For a camera that follows a character in 3D: [camera-3d.md](camera-3d.md). For VR, where the camera is the player's head (locomotion, turning, comfort): [vr-comfort.md](vr-comfort.md).
6. **Add polish last, and do not let it hide a response problem.** Particles, shake, squash and stretch, and sound sell weight and impact. In Hicks's studies, visual embellishment raised perceived visual appeal and players' sense of how well they did, without changing actual performance, and showed no effect on return visits in a deployment. Polish can make a bad response feel better than it is to the team too, so judge response in a plain build first.
7. **Plan tuning by hand.** Feel cannot be settled on paper (evaluation case R5). Build a toy with the parameters exposed, compare a few values side by side, and watch players against the adjectives from step 1 (`prototype-plan`, `playtest-plan-and-report`).

## Output

1. Feel target: metaphor and checkable adjectives.
2. Parameter table: `action | parameter | value | unit | derived from | metric it changes | owner`.
3. Forgiveness table: `window | value | what it forgives | reach added | where it is off`.
4. Camera spec: behaviour per situation, what must stay visible, comfort options.
5. Tuning plan: toy, variants, adjectives to check, rival explanations.

Worked example: [example.md](example.md).

## Pitfalls

- Tuning feel and levels separately. A "snappier" fall that shortens the jump silently breaks every gap built for the old one.
- Forgiveness that the level team does not know about. Ledge grace extends reach; unintended skips follow.
- Using polish to fix a slow or unclear response.
- Describing feel only with adjectives nobody can test, or only with numbers nobody has felt.
- A camera that moves on every jump, or hides the place the player must plan for.

## Sources (paraphrased, not quoted)

- Steve Swink, "Game Feel: The Secret Ingredient", *Game Developer* (then Gamasutra), November 23, 2007 ([article](https://www.gamedeveloper.com/design/game-feel-the-secret-ingredient)): game feel as the sensation of controlling a digital agent; input, response, context, polish, metaphor and rules. Swink's book *Game Feel* (2008) expands this; the book was not reviewed here.
- Itay Keren, "Scroll Back: The Theory and Practice of Cameras in Side-Scrollers", *Game Developer*, May 11, 2015, adapted from Keren's GDC 2015 talk ([article](https://www.gamedeveloper.com/design/scroll-back-the-theory-and-practice-of-cameras-in-side-scrollers)): attention, interaction and comfort; a catalogue of camera behaviours.
- Maddy Thorson, "Celeste & Forgiveness", Maddy Makes Games (undated) ([article](https://maddymakesgames.com/articles/celeste_and_forgiveness/)): one developer's list of forgiveness techniques in one game; it gives few exact values.
- Devin Kelly-Sneed, "Behind the Code: Designing Raz's Jump", Double Fine, April 23, 2024 ([article](https://www.doublefine.com/news/devin-article-raz-jump)): the feature lead's account of the *Psychonauts 2* jump, with shipped values; one game.
- Game Developer staff, "Game Design Deep Dive: Action Henk's jump physics", Game Developer, June 19, 2015 ([article](https://gamedeveloper.com/design/game-design-deep-dive-i-action-henk-s-i-jump-physics)), written from the view of Roel Ezendam of RageSquid: a physics-based jump with force applied over time; one game.
- Kieran Hicks, *Juicy Game Design: Exploring the Impact of Juiciness on the Player Experience*, PhD thesis, University of Lincoln, 2020 ([pdf](https://core.ac.uk/download/492524999.pdf)): lab studies (40, 32 and 36 participants) and one deployment; effects depended on implementation and genre. Most of the thesis was reviewed, not all of it.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
