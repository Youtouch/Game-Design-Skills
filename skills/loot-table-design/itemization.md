# Itemization

How to plan and check what the items in a loot game are: what each item can carry (base stats, affixes, special powers), how rarity and item power scale, how much of a drop is useful to the player who finds it, how quickly a player can tell an upgrade, where complexity lives (on drops or in crafting), and whether the best items come from the play the game wants. Drop rates, waits and pity are in [SKILL.md](SKILL.md); crafting chains are in `economy-model` (crafting reference); carrying limits are in `economy-model` (inventory reference).

## What the sources support

Two developer posts from the *Diablo IV* team, one interview from the *Diablo III* team, and one studio head's account of *Baldur's Gate 3*. None reports measured player behaviour after a change.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Kim (Blizzard news; read; date not shown on the page) | David Kim, lead systems designer, on *Diablo IV*'s early itemization plans, shared for feedback and stated as not final | affixes should change a character's power meaningfully and create interesting choices about what to equip; when affixes are tied to specific builds, the best item changes with the build, and chasing one best item can feel limiting; a headline number per item type (attack on weapons, defence on armour) gives a quick sense of an upgrade, while experienced players weigh affixes, which can matter more; "easy to learn, difficult to master" | the plans as shipped: the post says they may change |
| Blizzard 2024 (Blizzard news, *Diablo IV* Season 4 "Loot Reborn"; read; dated by its May 14 season start and a 2025 GamesRadar report of the update) | the developer's account of an itemization overhaul | fewer affixes per item (three on legendary, two on rare), flat bonuses in place of conditional ones, higher affix values, fewer drops with more of them worth keeping; aims stated: easier to tell which items are upgrades when they drop, and less time sorting; complexity and customisation moved from drops into crafting systems (adding affixes, upgrading them); rare stronger affixes marked by their own sound and icon | whether the aims were met |
| Savage 2013 (PC Gamer; read) | Kevin Martens, lead content designer, and Brian Kindregan, lead writer, on *Diablo III*'s loot changes | drops tuned to the player's character; more legendary items whose effects change how a player fights; the best gear should come from the play the designers want players to enjoy, not from trading; a heavy auction-house user might get about 80% of gear from trading, which the team wanted to reverse | the effect of the changes |
| Francis 2024 (Game Developer; read) | David Walgrave, head of production at Larian, on *Baldur's Gate 3* | Larian avoids small stat bonuses on items and gives large effects instead (boosts of 50 or 100%); strong items stay useful across the game and combine with abilities found later; items that grant spells or abilities force a choice against a current build's bonus; handcrafting items costs far more work than random generation; when every item is exciting, later items are hard to make better without devaluing earlier ones | how balance was checked: the article gives no method |

## Procedure

1. **Say what items are for in this game**: the main route to more power, a way to change how a character plays, a reward for exploring, or something to trade. Write how items sit beside other sources of power (levels, skills, endgame systems).
2. **Write the item grammar.** Base types and their headline numbers, the affix pool, how many affixes each rarity carries, value ranges, special powers, and which affixes are conditional ("while below half life"). Count affixes in the pool and how many matter to each class or build.
3. **Compute how much of a drop is useful.** For a random item with k affixes from a pool of n, of which u suit the player's build, the chance that at least j are useful follows the hypergeometric distribution. Multiply by drops per hour to get useful items per hour. If useful items are rare, shrink the pool, give fewer and stronger affixes, or weight drops towards the player's class (*Diablo III*).
4. **Check how fast a player can tell an upgrade.** A headline number per item type for a quick answer, affixes for the deeper one. Replace conditional affixes that cannot be judged at a glance with flat ones, or show their value. Estimate the time spent reading and comparing per hour of play; *Diablo IV* reduced drops and affixes to cut sorting.
5. **Decide where complexity lives.** On drops (many random affixes), or in systems players control (crafting, upgrading, transferring powers). Moving it into crafting makes drops quick to judge and gives players a plan; check the crafting costs in `economy-model`.
6. **Give special items effects, not small increments.** Powers that change how a character fights (*Diablo III*'s legendaries) or grant abilities (*Baldur's Gate 3*) are noticed and create choices; a few percent of extra damage is easily missed. Plan for escalation: write how later special items will be better without making earlier ones worthless, or accept that many are sideways choices.
7. **Make the wanted play the best source.** Trace where players will get their best items: the activities you want, trading, or farming one spot. If trading or a farming loop beats the activities you designed, change drops or trading (`economy-model`, player trading reference).
8. **Measure.** Items picked up, equipped and salvaged per hour; time spent in inventory screens; how many players use each affix and special item; where equipped items came from. Compare with the useful-item estimate from step 3.

## Worked example: *Rookstone Crypts*

Synthetic. An action role-playing game. Rare items carry 6 affixes drawn from a pool of 40; a typical build uses 10 of them. 12 of the 40 are conditional, such as "+15% damage to burning enemies while below half life". A player sees about 300 rares an hour and picks up about 8% of them. Legendary items add one power, mostly "+3 to 5% damage with one skill".

**Finding 1 (calculation).** With 6 affixes from 40 and 10 useful, the chance a rare has at least 4 useful affixes is about 2.6%, and at least 3 about 15%. Of 300 rares an hour, about 8 have 4 or more useful affixes, hidden among the rest. With 3 affixes from a pool of 20 that still contains the build's 10, the chance of at least 2 useful is 50%.

**Finding 2 (calculation, then judgement).** Picking up 24 rares an hour and spending about 10 seconds comparing each is 4 minutes of every hour in the inventory screen, before salvaging. Fewer, simpler drops cut that time; test the actual time with logs.

**Finding 3 (judgement).** Twelve conditional affixes cannot be judged on the ground. Make them flat bonuses, or show the expected value for the current build on the tooltip.

**Finding 4 (judgement).** Legendary powers of 3 to 5% extra damage will rarely be noticed. Give legendaries effects that change how a skill works, few enough to design by hand, and write how later ones relate to earlier ones.

## Sources (paraphrased, not quoted)

- David Kim, "System Design in Diablo IV (Part II)", Blizzard news ([post](https://news.blizzard.com/en-us/article/23230076/system-design-in-diablo-iv-part-ii)); date not shown on the page read. Read.
- Blizzard Entertainment, "Galvanize your Legend in Season 4: Loot Reborn", Blizzard news, 2024 ([post](https://news.blizzard.com/en-us/article/24077223)); year from the season's May 14 start and Jordan Gerblick's GamesRadar report of March 20, 2025 ([article](https://www.gamesradar.com/games/diablo/blizzard-came-up-with-diablo-4s-most-powerful-item-modifiers-at-the-last-minute-literally-we-had-2-weeks-left-in-the-development-schedule)). Both read.
- Phil Savage, "Diablo 3: Reaper of Souls loot system designed to 'cut the legs out from the auction house'", PC Gamer, August 29, 2013 ([article](https://www.pcgamer.com/diablo-3-reaper-of-souls-loot-system-designed-to-cut-the-legs-out-from-the-auction-house)). Read.
- Bryant Francis, "Baldur's Gate 3's item balancing went big because small stat changes are 'not cool'", Game Developer, February 26, 2024 ([article](https://gamedeveloper.com/design/baldur-s-gate-3-s-item-balancing-went-big-because-small-stat-changes-are-not-cool-)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
