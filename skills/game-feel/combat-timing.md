# Attack timing, cancels and buffers

Reference for player attacks in action and fighting games: how to write an attack down as frames, read advantage and safety from those numbers, and decide cancels, buffers and hitstop on purpose. It extends step 2 of [game-feel](SKILL.md) for attacks. Enemy attacks use the same phases from the defender's side: see the attack timeline in [enemy-design](../enemy-design/SKILL.md). A whole character's set of attacks is [ability-kit-design](../ability-kit-design/SKILL.md).

## Vocabulary

Counts are in frames at a stated frame rate; at 60 frames per second one frame is about 16.7 ms. Teams count frames differently, so write the convention down. Here, **startup** is the frames from starting an attack to the first frame its hitbox can hit; **active** is the frames it can hit; **recovery** is the frames after that before the attacker can act again.

| Term | Meaning |
|---|---|
| Hitstun, blockstun | frames the defender cannot act after being hit or blocking; hitstun is usually longer |
| Advantage on hit / on block | defender's stun minus the frames until the attacker can act again, counted from the hit. Positive: the attacker acts first |
| Unsafe | the attacker's disadvantage is larger than the defender's fastest punish startup, so a punish is guaranteed |
| Link | a follow-up that lands before the defender's stun ends, without a cancel |
| Frame trap | a gap in a sequence that is small enough to catch a defender who tries to act |
| Pushback | distance the defender is pushed; it can move a follow-up or a punish out of range |
| Cancel | ending one attack early by starting another. **Partial:** only in set windows, before the hit (pre-hit) or after it (post-hit). **Complete:** at any point |
| Buffered input | stored and carried out when a window opens. **Instant:** carried out only if pressed while the window is open |
| Hitstop | a short freeze of the characters on a hit |

## What the choices do (practitioner accounts)

- **Pre-hit cancels** make an attack easy to abandon: more forgiving play, and feints. **Post-hit-only cancels** commit the player until the hit lands. Williams describes *God of War* allowing many pre-hit cancels for accessibility, while its special moves cancel only after a hit, which Williams says limits lockdown loops and teaches risk against reward.
- **Unsafe on block** is a common deliberate cost for large or combo-starting attacks (Wagar). A move that is unsafe even on hit usually needs another property, such as a knockdown, or it has no reason to be used.
- **Infinite loops** appear when late parts of a combo can lead back to early parts. Wagar lists the usual levers: more recovery, less hitstun, more pushback.
- **Hitstop** may matter a great deal to how a hit feels: Lin and colleagues ranked action games by an analysis of Steam player comments, compared the 8 highest and 8 lowest, and named hitstop, sound coherence and camera control as the most influential impact features (preprint, correlational). Hitstop also changes timing, so decide whether it pauses stun counters, cancel windows and buffers.

## Procedure

1. **Write each attack as a row:** startup, active, recovery, hitstun, blockstun, pushback, hitstop, and its cancel windows (which actions, pre-hit or post-hit). Convert key counts to seconds at the target frame rate.
2. **Compute advantage on hit and on block** from the first active frame (and from the last, if active frames are long; the advantage changes with when the hit lands).
3. **Check safety** against the defender's fastest option within range. Decide for each unsafe attack whether that is the intended cost.
4. **Check every intended combo** frame by frame: does the follow-up land before stun ends? Then search for unintended ones, including loops.
5. **Decide buffer rules:** how long an input is held, whether it is dropped when its window never opens, and whether hitstop pauses the buffer.
6. **Remember the format.** In team games the punish may come from the defender's teammate, or the attacker's teammate may cover a gap. One-on-one frame math is the floor, not the whole answer.
7. **Tune by hand** with the numbers exposed (`game-feel` step 7), and watch whether players use each attack for the reason it exists.

## Worked application (synthetic)

*Kilnyard* (from the [ability-kit-design example](../ability-kit-design/example.md)) at 60 frames per second. Bulwark's melee string, counted from the frame the hit lands:

| Attack | Startup | Active | Recovery | Hitstun | Blockstun | Attacker free after hit | On hit | On block |
|---|---|---|---|---|---|---|---|---|
| Jab | 6 (0.1 s) | 3 | 12 | 16 | 12 | 2 + 12 = 14 | +2 | −2 |
| Hammer | 18 (0.3 s) | 4 | 30 | 24 | 18 | 3 + 30 = 33 | −9 | −15 |

Intended string: jab, then hammer by a post-hit cancel. The fastest punish is a jab, which lands 6 frames after it starts.

1. **The intended combo does not combo (calculation).** Cancelled at the hit, the hammer lands 18 frames later; the defender is free after 16. A 2-frame gap lets the defender act. Fix: jab hitstun of at least 19, or hammer startup of at most 15.
2. **Jab into jab is not a link (calculation).** The second jab lands 14 + 6 = 20 frames after the first hit, 4 frames after the defender is free. That is fine if jabs are meant as pressure, not a combo; say so.
3. **The hammer is unsafe even on hit (calculation).** At −9 on hit, a 6-frame jab punishes it every time. Either give the hammer a knockdown on hit, or cut recovery. At −15 on block it stays punishable, which suits a big attack, unless pushback moves the attacker out of jab range; check range with the pushback value.
4. **A buffered hammer after a missed jab (rule trace).** The hammer can be buffered during the jab's startup, but the cancel window only opens on a hit. If the jab misses and the buffer is kept, the hammer comes out after recovery, a commitment the player did not choose. Rule: drop a buffered cancel if its window never opens.
5. **Hitstop.** Six frames on a jab hit, freezing both characters' counters, so the advantages above hold; the buffer timer must pause too, or inputs pressed just before the freeze expire.

## Sources (paraphrased, not quoted)

- Eric Williams, "Combat Canceled: *God of War* & Action Game Design", *Game Developer* (then Gamasutra), February 15, 2008 ([article](https://www.gamedeveloper.com/game-platforms/combat-canceled-i-god-of-war-i-action-game-design)). Read: partial and complete cancels, pre-hit and post-hit windows, buffered and instant inputs, and the author's account of *God of War*'s choices. A former designer's view.
- Celia Wagar, "Frame Data Patterns that ALL Game Designers Should Know", CritPoints, February 20, 2023, updated December 4, 2024 ([post](https://critpoints.net/2023/02/20/frame-data-patterns-that-game-designers-should-know)). Read: phases, stun, advantage, safety, links and frame traps, pushback, infinite loops and the levers against them. A practitioner's blog.
- Z. Lin, H. Duan, Z. A. Wen & W. Cai, "What Features Influence Impact Feel? A Study of Impact Feedback in Action Games", arXiv preprint 2208.06155, 2022 ([record](https://arxiv.org/abs/2208.06155)). Abstract and record read, not the full paper: a comment-based ranking with 16 games compared; correlational, and a preprint.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
