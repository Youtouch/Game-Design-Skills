# Worked example: a proposed *Bramblewick* shop

Synthetic. A hypothetical free-to-start version of *Bramblewick* (pillars: Plan, then move; Growth is temporary; Kind failure). Prices and currency are invented for the review.

**Proposal:** a premium currency, dewdrops, sold in packs of 120 for $1.99 and 500 for $6.99. Offers: seed skins at 150 dewdrops; a "revive bloom" for 50 dewdrops that lets the player skip a chain room after failing it; a mystery seed pouch for 100 dewdrops that gives one of 8 skins at random, with equal odds and duplicates possible; a daily dew harvest that grants free dewdrops but wilts if not collected within 24 hours.

## 1. Real cost

- Per dewdrop: $1.99 / 120 ≈ $0.0166 (small pack); $6.99 / 500 ≈ $0.0140 (large pack).
- **Seed skin (150):** worth $2.10–$2.49 at pack rates, but no pack holds 150. Minimum outlay is two small packs, $3.98, leaving 90 dewdrops, or one large pack, $6.99. The listed price hides the real outlay.
- **Mystery pouch:** one specific skin takes 8 pouches on average (1 in 8 each time) = 800 dewdrops ≈ $11.18 at the best rate, against 150 dewdrops for the same skin sold directly. The full set of 8 takes 8 × (1 + 1/2 + … + 1/8) ≈ 21.7 pouches on average ≈ 2,174 dewdrops ≈ $30.40 (`loot-table-design` covers the waiting-time maths).

## 2. Offer table

| Offer | Random? | Progress or competition? | Pattern questions | Pillar conflict | Change |
|---|---|---|---|---|---|
| Seed skins | no | no | none | none | price skins to match a pack, or sell a 150-dewdrop pack; show the real-money price beside dewdrops |
| Revive bloom (skip a failed room) | no | progress | pay to skip; the prompt appears right after a failure | **Kind failure**: the free slower-wilt assist already exists. Selling a skip at the moment of failure competes with it | drop it, or make skipping a free assist; never place a purchase prompt on the failure screen |
| Mystery seed pouch | yes | no | paid random item; cost to a specific skin about 5 times the direct price | none directly | prefer direct sale. If kept: odds before purchase, a duplicate-protection rule, the required labels, and legal review per market (see [references](references.md)) |
| Daily dew harvest, wilts after 24 h | no | indirectly (free currency) | playing by appointment: missing a day loses it | **Growth is temporary** fits the theme, but here the loss lands on the player's time, not on play | let up to 3 days of harvest accumulate |

## 3. Children and spending

Rated for a broad age range, so: purchases need parental consent on child accounts, a spending limit the player can set, and a refund route shown in the shop.

## 4. What to watch

Share of purchases made within 10 seconds of a failure screen (should be zero once the revive prompt is removed); refund requests by offer; complaints that mention the pouch.
