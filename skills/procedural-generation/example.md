# Worked example: *Bramblewick* bonus gardens

Synthetic. The sprout seed ([atomizer](../mechanic-atomizer/example.md)), with the [difficulty matrix](../difficulty-matrix/example.md) margins: a running jump reaches 4.5 m, one leaf spans at most 9.0 m, two leaves at most 13.5 m (zero margin). Probabilities below are computed exactly from the stated rules; no generator was run.

## 1. Spec

- **What:** optional bonus gardens, each a row of 6 gaps separated by ground (seeds refill on ground).
- **Necessary or optional:** optional, so a weak garden can be thrown away; generated during play, one per day.
- **Designer's intent:** "mostly one-leaf gaps, one two-leaf gap as a finale, opening with an easy jump."

## 2. Guarantees

| Guarantee | How enforced | Test |
|---|---|---|
| Every gap crossable with at least 1.0 m of margin | by construction: widths drawn only from allowed ranges (jump ≤ 4.0 m; one leaf 4.0–8.0 m; two leaves 8.0–12.5 m) | width check on every generated garden |
| Never more than 2 seeds needed between ground | by construction: no gap needs more than two leaves | same |
| Moss reachable within 6 m throw range | checked after generation; discard and regenerate on failure | count discards per 1,000 gardens |

## 3. First generator: uniform widths

Each gap width is drawn uniformly from 2.0–12.5 m. Then each gap is a jump with probability 2.0/10.5 ≈ 0.19, one leaf 4.0/10.5 ≈ 0.38, two leaves 4.5/10.5 ≈ 0.43.

| Metric | Result | Against intent |
|---|---|---|
| Two-leaf gaps per garden | 3 or more in about 51% of gardens; none in about 3.5% | intent is exactly one |
| Intended shape (only the last gap is two-leaf) | (1 − 0.43)⁵ × 0.43 ≈ 2.6% of gardens | the intended shape is rare |
| Seeds used per garden (mean) | 6 × (0.38 × 1 + 0.43 × 2) ≈ 7.4 | intent is 6 (an opening jump, four one-leaf gaps and a two-leaf finale) |

**Finding:** uniform widths bias toward hard gardens and almost never produce the intended pacing shape. This is a bias in the generator, not in any single garden.

## 4. Second generator: a pattern, then widths

Structure first: jump → one leaf × 4 → two leaves. Widths are then drawn uniformly within each type's range.

- Every garden now has the intended shape and uses 6 seeds (4 + 2).
- **New risk:** every garden has the same structure; variety is now only in widths. Width differences of half a metre may not be visible to players.
- **Change:** add a second pattern used in one garden in four, for example jump → one leaf → two leaves → one leaf × 3, a mid-garden peak. Plot the expressive range again on two metrics that are not inputs: position of the hardest gap, and the smallest margin in the garden.

## 5. Seeds and evaluation

- Seed = date plus generator version; shown on the garden's sign so players can report a broken one.
- Player test: show pairs of gardens from the same day's settings and ask which felt more different from yesterday's and which was harder. If players cannot tell gardens apart, more width variety will not help; more patterns or new authored pieces will.
