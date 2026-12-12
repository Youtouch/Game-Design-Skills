# Worked example: the *Bramblewick* hero's jump and camera

Synthetic. Uses the movement metrics from the [atomizer example](../mechanic-atomizer/example.md) (run 6 m/s, jump 2.0 m high, running jump 4.5 m) and the seed chain from the [difficulty matrix](../difficulty-matrix/example.md). No values were felt by anyone; all are starting points for a toy.

## 1. Feel target

Metaphor: a small gardener, light but careful. Adjectives to check: *quick to start, quick to stop, floats a little at the top, lands where I aimed*. "Plan, then move" means the jump must be predictable more than it must be fast.

## 2. Deriving the jump

Symmetric arc, landing at take-off height, at full run speed.

- Time to apex: half of 4.5 m at 6 m/s = 2.25 / 6 = **0.375 s**.
- Launch speed: 2 × 2.0 / 0.375 ≈ **10.67 m/s**.
- Gravity: 2 × 2.0 / 0.375² ≈ **28.4 m/s²**, about 2.9 times Earth gravity (normal for platformers, which rarely use real gravity).
- Airtime: 0.75 s. From a leaf's short run-up, a 3.0 m jump at full height implies 3.0 / 0.75 = 4 m/s horizontal speed.

**Finding.** The difficulty matrix's chain-slack formula assumes 0.6 s of transfer airtime. A full-height jump takes 0.75 s. Either transfers are shorter hops (variable jump height), or the matrix underestimates slack by 0.15 s (band 4: S = 2.0 + 0.75 − 1.4 = 1.35 s, not 1.2 s). Settle which jump players use for transfers in the toy, then update the matrix.

## 3. A "snappier" fall without breaking the levels

The team wants a faster fall (fall gravity 1.5 times rise gravity).

- **Naive change** (keep launch speed and rise gravity): fall time = 0.375 / √1.5 ≈ 0.306 s, airtime ≈ 0.681 s, running jump ≈ 6 × 0.681 ≈ **4.09 m**. Every 4.5 m gap built so far becomes impossible.
- **Hold the metrics, change the shape:** keep 0.75 s airtime and 2.0 m height. Time to apex = 0.75 / (1 + 1/√1.5) ≈ 0.413 s; rise gravity ≈ 23.5 m/s²; launch speed ≈ 9.69 m/s; fall gravity ≈ 35.2 m/s². The apex moves forward to about 2.48 m from take-off, so the arc is lopsided; check ceilings and overhangs that assumed a peak at 2.25 m.

## 4. Forgiveness

| Window | Value (start) | What it forgives | Reach added | Where it is off |
|---|---|---|---|---|
| Ledge grace (jump shortly after leaving ground) | 0.10 s | late jumps at gap edges | up to 6 × 0.10 = **0.6 m**: a full jump can reach 5.1 m from the edge | — |
| Jump buffer (press before landing) | 0.10 s | early presses when landing on a leaf | none | — |
| Leaf edge grace (land on a leaf up to a little past its end) | 0.15 m | near-miss landings | 0.15 m | band 5 rooms, where precision is the challenge |
| Throw buffer | none | — | — | aim is a planned act; no buffer |

Level metrics then carry two values: **4.5 m** comfortable reach for gaps the player must cross, and **5.1 m** (plus leaf edge grace where on) for gaps the player must *not* cross. Values are starting points; the account these techniques come from gives no numbers.

## 5. Camera

- **Must show:** everything needed to plan the next action. A one-leaf crossing spans up to 9.0 m (difficulty matrix), so at least 9 m ahead of the hero in the direction of travel.
- **Horizontal:** forward focus that shifts when the hero turns, eased, not instant.
- **Vertical:** move only when the hero lands on a surface, so jumps and leaf hops do not bob the view.
- **Cues:** moss within throw range pulls the framing slightly toward it, so planning targets stay on screen.
- **Comfort:** no shake on landing by default; an option to turn off all shake.

## 6. Tuning plan

Toy with one gap room and one two-leaf chain, parameters on sliders. Compare the naive and metric-preserving fall (section 3) side by side, in random order. Watch where players take off and land relative to the edge, and ask which version "lands where I aimed". Rival explanation: preference for the version seen second. Do this in a build without particles or sound first, then add polish and check that nothing about the response changed.
