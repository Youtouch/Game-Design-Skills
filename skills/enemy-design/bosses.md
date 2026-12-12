# Bosses

A boss is an enemy the fight is built around: it tests what the player has learned, carries a story beat, and often marks the end of a section. This reference adds what a single enemy sheet in `enemy-design` does not cover: structure over time, phase changes, staging, and the cost of retrying. Specify each attack with the timeline in [enemy-design step 4](SKILL.md) and frame arithmetic in [combat-timing](../game-feel/combat-timing.md).

## What the sources support

All three are practitioner accounts. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Stout 2010 (Game Developer; read) | a designer's method, with two case studies (*Ocarina of Time*'s Ganon, *Portal*'s GLaDOS) | before structuring, list the skills to test, write an attack per skill, then theme the attacks, and give the boss defences so it cannot be kept stunned; a fight as eight beats: build-up before the fight, reveal, a baseline that teaches safely, escalation, a midpoint turn (false defeat, transformation), the full attack set, the defeat, and the reward | that every boss needs all eight beats |
| Birkhead 2011 (Game Developer; read) | a combat designer's tips from action games Birkhead worked on | attacks need reads that do not overlap: two wind-ups that look and sound alike blur in peripheral vision; wind-ups help up to about 2 s, with 1 to 1.5 s as Birkhead's preferred range, beyond which players count instead of reacting; openings should outlast a full player combo plus the time to reach the boss; objects the player can use should look usable only when they work (a playtest where players kept trying a wheel that did nothing yet); weak points should not look dangerous | those timings outside Birkhead's games; any measured effect |
| Rubber Duck Games 2023 (Unity blog; read) | a small team's account of one boss in *Evil Wizard* | phases driven by health thresholds (the first above 75%); a phase change that is itself an attack; an arena feature that counters an attack (cover from a wind push); one cap on summoned minions shared across the fight; tuning the boss in a separate test scene first | numbers beyond the threshold; playtest results |

## Procedure

1. **List the skills the boss tests** and where each was taught (`mechanic-introduction-plan`). Write one attack per skill before theming. A skill nobody taught is a new lesson; teach it in the baseline beat, safely.
2. **Lay out the beats.** For a boss fought by an organised group, also run the group checks in [raids](../encounter-design/raids.md). Use Stout's sequence as a checklist, not a template: what happens before the fight, the reveal, a baseline, escalation, a turn, the full set, the defeat, the reward. Write what changes at each phase change and what triggers it (health, time, a player action), and whether the change itself can hurt the player.
3. **Write each attack as a timeline** (`enemy-design` step 4), then **compare the reads pairwise**: silhouette, motion, sound. Two attacks with different answers must not share a wind-up.
4. **Check tell lengths** against the reaction each attack asks for. Treat Birkhead's 1 to 1.5 s as one designer's range for those games, not a rule; long tells on frequent attacks slow the fight.
5. **Size the openings**: each must outlast the player's damage sequence plus the time to reach the boss from where the attack leaves them. Then give the boss its defences so the player cannot stun it forever.
6. **Stage the arena**: what can be used in each phase and how that shows; where the cover, hazards and weak points are; minion caps.
7. **Set the retry cost**: time from respawn back to the fight, whether cleared phases are kept, and whether the intro replays ([failure cost](../difficulty-matrix/failure-cost.md)).
8. **Test** (`playtest-plan-and-report`): for each hit taken, was a distinct read visible beforehand? Log attempts, the phase reached and the cause of each defeat.

## Worked example: the *Cinderfall* Warden

Synthetic. *Cinderfall* is a third-person action game. The Warden has 1,200 health and two phases (the second below 50%). The player's 3-hit combo takes 1.4 s and deals 90; the player dodges 4 m and runs at 6 m/s.

| Attack | Wind-up | Answer | Opening after | Read |
|---|---|---|---|---|
| Slam | 1.2 s, arm raised, low growl | dodge sideways | 1.6 s | arm raised |
| Sweep | 1.1 s, arm raised, low growl | jump | 1.0 s | arm raised |
| Chain pull (phase 2) | 0.8 s, chain glows | dodge back | 2.5 s | glow |

**Finding 1 (calculation).** After a dodge, the player needs 4 / 6 ≈ 0.67 s to get back, plus 1.4 s for the combo: 2.07 s. After the sweep's jump the player is still in reach but needs 1.4 s against a 1.0 s opening. So no phase-1 opening fits a full combo, and the first 600 health comes only from partial combos; in phase 2, at 90 per chain pull, the rest takes 7 pulls. **Levers:** lengthen the slam's opening to about 2.1 s, or have the slam leave the player within reach instead of 4 m away.

**Finding 2 (comparison).** Slam and sweep share a pose and sound but need different answers, so a player who reads one as the other is hit on a correct-looking reaction. Give the sweep its own pose and sound before changing its timing.

**Finding 3 (judgement, to test).** The chain pull's 0.8 s wind-up is the shortest and arrives with the phase change. Teach it in the phase transition with a slower first use, as Stout's baseline beat does for new attacks, then check in playtests whether phase-2 defeats cluster on its first use.

## Sources (paraphrased, not quoted)

- Mike Stout, "Boss Battle Design and Structure", Game Developer (then Gamasutra), September 15, 2010 ([article](https://www.gamedeveloper.com/design/boss-battle-design-and-structure)). Read.
- Mike Birkhead, "Opinion: Boss Design - Tips from a Combat Designer", Game Developer (then Gamasutra), October 20, 2011, first posted on #AltDevBlogADay ([article](https://gamedeveloper.com/design/opinion-boss-design---tips-from-a-combat-designer)). Read.
- Rubber Duck Games (Banki and Sergio Wajswol), "How Rubber Duck Games developed a boss fight in *Evil Wizard*", Unity blog, August 17, 2023 ([post](https://unity.com/blog/games/how-rubber-duck-games-developed-evil-wizard-boss-fight)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
