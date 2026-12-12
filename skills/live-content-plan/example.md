# Worked example: *Bramblewick* garden festivals

Synthetic numbers. *Bramblewick* is live. Pillars: Plan, then move; Growth is temporary; Kind failure. Bonus gardens come from the pattern-first generator in [procedural-generation](../procedural-generation/example.md); skins are cosmetic.

**Proposal.** A garden festival every 4 weeks: a new handcrafted world of 12 rooms, plus a 10-tier reward track of festival seed skins. Bonus gardens earn 10 petals each and take about 4 minutes; each tier costs 100 petals. Festival skins are gone when the festival ends.

## 1. Purpose and limits

- **Purpose:** give current players a reason to return each month; give lapsed players a clear moment to come back.
- **Limit:** the game must not become a daily obligation. The team already let the daily dew harvest accumulate for 3 days for this reason ([monetization-review example](../monetization-review/example.md)).

## 2–3. Consumption against production

Production history, in person-weeks (one person for one week); team of 6, so 24 person-weeks per 4 weeks. Bug fixing and support are not counted here, which makes every figure below optimistic.

| Item | Built in | Player hours (typical) | Loop or arc |
|---|---|---|---|
| World 3 (12 rooms) | 40 person-weeks (4 people, 10 weeks, finished 2 weeks late) | about 1 h (12 rooms × 5 min median) | arc |
| Bonus-garden pattern set | 3 person-weeks | repeats; no fixed end | loop |
| Skin set (4 skins) | 2 person-weeks | — | reward |

**Finding 1 (calculation).** The proposal needs a 40 person-week world every 4 weeks against 24 person-weeks available: 1.7 times the team, before skins. One hour of arc content costs ten weeks of four people. The calendar cannot hold.

**Alternative.** A festival every 4 weeks built from loop content: a new pattern set (3), a skin set (2) and one handcrafted festival room (about 40 / 12 ≈ 3.3), so about 8.3 person-weeks. A new world every 16 weeks.

| Calendar | Needed per period | Available | Slack |
|---|---|---|---|
| World every 12 weeks + 3 festivals | 40 + 3 × 8.3 = 65 | 72 | 7 (about 10%), less than World 3's overrun of 8 |
| World every 16 weeks + 4 festivals | 40 + 4 × 8.3 = 73.3 | 96 | 22.7 (about 24%) |

Take the 16-week calendar; its slack covers an overrun the size of World 3's.

## 4. The reward track against play patterns

The full track is 1,000 petals: 100 bonus gardens, about 400 minutes. The window is 28 days. Play patterns are from last month's telemetry (synthetic here):

| Group | Play per week | In 28 days | Full track if every minute goes to bonus gardens | If half goes to gardens and half to the new room and old worlds |
|---|---|---|---|---|
| Light | 3 × 20 min = 60 min | 240 min | 600 petals, tier 6: cannot finish | 300 petals, tier 3 |
| Typical | 5 × 25 min = 125 min | 500 min | finishes on day 22.4, 5.6 days to spare | 625 petals, tier 6: cannot finish |
| Heavy | 7 × 45 min = 315 min | 1,260 min | finishes on day 8.9 | finishes on day 17.8 |

**Finding 2 (calculation).** Only heavy players finish while still playing anything else. A typical player finishes only by spending all their time in bonus gardens, which pulls play away from the new content and toward the daily obligation the limits rule out.

**Lever.** Put the last skin at 500 petals (5 tiers, about 200 minutes). Light players spending all their time in gardens finish on day 23.3 (4.7 days to spare); typical players spending half finish on day 22.4. Light players who split their time still cannot finish; say so in the plan rather than hide it.

## 5. If missed

As proposed, festival skins are gone for good. That makes the window a reason to play on the game's schedule. **Change:** each skin returns in a festival shop a year later, priced in petals so it is earned, not bought.

## 6. Late and returning player

A player who returns after missing three festivals finds bonus gardens they can play at once (no new rules), the current world, and three skin sets they cannot get until the shop rotation. Festivals add no rules (see 7), so the gardens need nothing new; if a world arrived while they were away, its one new rule is taught inside that world.

## 7. Creep over a year

- **Power:** none; skins are cosmetic and seeds do not get stronger.
- **Rules:** a new seed type per festival would add 13 rules a year for a new player to learn. New rules come only with worlds, about 3 a year, each taught by its world (`mechanic-introduction-plan`).
- **Size:** pattern sets accumulate. Each new set goes through the generator checks again, because a set can reintroduce the rare-shape problem the pattern-first generator fixed.

## 8. When a festival runs late

Cut the handcrafted festival room first, then one skin. The date holds; the scope moves.

## 9. What to watch

Petals by player group; how many stop within one tier of a skin; time split between gardens and the world during festivals; returns in festival weeks against the weeks before, read as a hint, not proof, since festivals also coincide with announcements.
