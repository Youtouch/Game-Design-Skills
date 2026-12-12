# Touch controls

How to design and check controls for a touchscreen, for a new game or a port: how many actions the player must perform at once, where direct touch can replace an on-screen control, how to keep one control from doing two jobs, how to cut actions rather than add buttons, how forgiving input and failure should be, what replaces the missing feel of a button, how far players can rearrange the layout, and what to test. Menu navigation and touch target sizes are in `ui-and-hud` step 5; a second, simpler scheme alongside the standard one is in [simplified control schemes](control-schemes.md); motor access options are in `accessibility-review`.

## What the sources support

Developer accounts, one publisher's guide and developers' blogs. None reports a measured comparison between control schemes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Alexander 2013 (Game Developer; read) | interviews with Anna Marsh (Lady Shotgun Games), Mark Hamilton (Fireproof Studios, *The Room*) and Simon Flesser (Simogo) | an on-screen control that stops players touching the object they want is the common mistake; if an object looks touchable, touching it should do something; familiar gestures (swipe, pinch) needed fewer tutorials, and abstract ones need teaching; a camera/interaction toggle confused players until the game told the touch types apart itself; layered feedback (animation, effects, sound) in place of a button's feel; holding a finger down tires the hand, so test at 15, 30 and 60 minutes; watch what players try to touch | measured effects |
| de Jong 2021 (Game Developer blog; read) | Peter de Jong of Codeglue on porting *Human: Fall Flat* to mobile | a split arm button failed because players had to remember which half was on; aiming arms with the camera forced too much camera movement, so the two were separated; an arm stick whose position locks after being held 0.5 seconds; direct touch on the arms added late and well received; the port departs from other platforms to be playable | test data |
| Fernandes 2022 (Game Developer; read) | Jay Fernandes, director at Plastic Fern Studios, on porting *Descenders* | one button per trick (8 from one modifier) would clutter the screen; a four-slice layout was too complex; a tilt-to-accelerate stick broke advanced moves; final scheme of two sticks plus acceleration and braking zones, with tricks as flicks; layouts that felt unlike the original were dropped; choosing among working layouts was the hardest part; playtests with veteran players | how new players fared |
| Mattone 2019 (Activision blog; read) | Activision's guide to the *Call of Duty: Mobile* controls | a simple fire mode with automatic firing beside an advanced mode with a fire button; a custom layout with each control moved and resized; fixed or floating stick and fire button; sensitivity presets plus sliders; optional gyroscope aiming | which mode players use |
| Kang 2013 (Game Developer blog; read) | a developer's case study of *Mikey Shorts* | dropping the vertical axis so movement is left or right only; enemies slow the player rather than kill; a fall returns the player to just before the pit; precision kept for optional star ratings; favour fluid movement over precision on touch | measured effects |
| Gazarov 2010 (Game Developer blog; read) | the developer of *Chopper Defense HD* | dual virtual sticks make players convert a target's position into a direction, with no touch feel to show where the thumb is; a stick that centres on the first touch helps; firing that continues about 200 ms through a weapon switch so a thumb can leave the stick | data |
| Tandon 2016 (Game Developer blog; read) | a UX designer's analysis of mobile shooters | aim assist and automatic firing remove work from the thumbs; the *Modern Combat 5* layout editor with three schemes and 13 adjustable settings; a finger covering the target | its own test data |

## Procedure

1. **Count what the thumbs must do at once.** List every action, then the moments in play where several must happen together. A player holding a phone has two thumbs; any moment that needs three continuous inputs, or a press while both thumbs are on sticks, is a conflict to design out, not a layout problem.
2. **Use direct touch where you can.** Let players touch, drag or swipe the thing itself (*The Room*'s grabbing, *Human: Fall Flat*'s arms) and use gestures players already know. Every abstract gesture needs teaching (Flesser).
3. **Give each control one job.** Where one stick or gesture does two jobs (camera and arms in *Human: Fall Flat*), separate them. Prefer telling touch types apart automatically over a mode toggle players must remember (*The Room*; the split arm button).
4. **Cut actions before adding buttons.** Automatic firing or aim assist (*Call of Duty: Mobile*'s simple mode), fewer axes (*Mikey Shorts*), flicks instead of a button per move (*Descenders*), zones instead of buttons. Record what each cut changes about skill, and offer the full control where skilled players need it (step 7).
5. **Make input and failure forgiving.** Touch is less precise and has no edge to feel. Centre sticks on the first touch where it helps (Gazarov), keep actions going through brief lifts, and check what a missed input costs: *Mikey Shorts* slows rather than kills and returns a falling player to the ledge. Keep precision demands optional where possible. Recompute forgiveness windows with game-feel step 4.
6. **Replace the button's feel.** Layer feedback on each touch: animation, effects, sound and a change on screen (Marsh). Make hidden zones visible as an option (*Descenders*' coloured zones). Check that no control covers what the player must see.
7. **Pick one default, then let players rearrange.** Moving and resizing controls, fixed or floating sticks, left-handed layouts, sensitivity presets and gyroscope (*Call of Duty: Mobile*, *Modern Combat 5*). Choose the default for a new player; choosing among working layouts was the hardest part of the *Descenders* port. Keep controller support where the original had it.
8. **Test on devices, over time** (`playtest-plan-and-report`). New players and veterans, small and large phones, sessions at 15, 30 and 60 minutes for fatigue (Hamilton). Watch what players try to touch (Marsh) and log where inputs miss.

## Worked example: *Kitefall*

Synthetic. A mobile port of a 2D action platformer. The original uses a controller: stick to move, and jump, dash, attack and aim. The first touch build puts a stick on the left and four buttons on the right. No numbers here were measured.

**Finding 1 (calculation, then judgement).** Moments that need inputs at once: running jump (move + jump), dash attack (move + dash + attack), aimed shot while moving (move + aim + attack), and wall-run (move + jump held). Two of the four (dash attack and aimed shot) need the right thumb for two inputs at once, three inputs in total. Options: make attack automatic when aiming, and turn dash into a swipe on the jump button, then recount.

**Finding 2 (calculation).** In the touch build players hold the run stick for about 85% of level time, about 17 minutes of a 20-minute session. Test hand fatigue at 15 and 30 minutes before deciding, and consider auto-run with tap to stop for the long corridor levels.

**Finding 3 (calculation, then judgement).** Testers on touch fell into pits about 12 times a level. Checkpoints are 90 seconds apart, so a fall costs about 45 seconds on average: 12 × 45 = 540 seconds, 9 minutes a level lost to falls. Returning players to the ledge at about 3 seconds a fall makes it 36 seconds. Keep checkpoint distance for the controller version only if fall rates match.

**Finding 4 (judgement).** The dash button sits where the thumb covers the lower right of the screen, where enemies enter. Move the button or the entry point, and recheck with the layout editor's other positions.

**Finding 5 (judgement).** Veteran testers want the old four buttons back. Keep them as a layout option and make the reduced scheme the default for new players.

## Sources (paraphrased, not quoted)

- Leigh Alexander, "Designing better controls for the touchscreen experience", Game Developer, November 21, 2013 ([article](https://www.gamedeveloper.com/mobile/designing-better-controls-for-the-touchscreen-experience)). Read.
- Peter de Jong, "Designing touch controls for Human: Fall Flat", Game Developer blog, February 16, 2021 ([post](https://gamedeveloper.com/design/designing-touch-controls-for-human-fall-flat)). Read.
- Jay Fernandes, "Deep Dive: Creating the touch controls for Descenders on mobile", Game Developer, August 17, 2022 ([article](https://www.gamedeveloper.com/game-platforms/deep-dive-creating-the-touch-controls-for-descenders-on-mobile)). Read.
- James Mattone, "Getting a Grip on the Call of Duty: Mobile Controls", Activision blog, October 9, 2019 ([post](https://blog.activision.com/call-of-duty/2019-10/Getting-a-Grip-on-the-Call-of-Duty-Mobile-Controls)). Read.
- Yuzun Kang, "Mikey Shorts: A Case Study of Optimizing Controls for Mobile Platformers", Game Developer blog, November 18, 2013 ([post](https://gamedeveloper.com/design/mikey-shorts-a-case-study-of-optimizing-controls-for-mobile-platformers)). Read.
- Nikita Gazarov, "Virtual Dual Stick Controls Usability", Game Developer blog, December 16, 2010 ([post](https://gamedeveloper.com/design/virtual-dual-stick-controls-usability)). Read.
- Om Tandon, "UX Deep Dive: Painful reality of building FPS experiences on mobile? - Part 1", Game Developer blog, June 13, 2016 ([post](https://www.gamedeveloper.com/game-platforms/ux-deep-dive-painful-reality-of-building-fps-experiences-on-mobile-part-1)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
