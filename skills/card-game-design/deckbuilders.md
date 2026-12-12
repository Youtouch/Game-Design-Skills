# Deckbuilders in a run

Reference for games where the deck is built during play, one offer at a time (roguelike deckbuilders, card-based adventures): how the deck changes as cards are added or removed, what the offers ask of the player, how big a deck the design wants, and how to use pick and win data. Draw probabilities and resource curves are in [card-game-design](SKILL.md) steps 2 and 3; what carries over between runs is in [run-based progression](../progression-curve/run-based.md).

## What the sources support

Developer interviews. Mega Crit reports collecting data on every decision but not the figures behind its changes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Game Developer staff 2018 (read) | an interview with Anthony Giovannetti and Casey Yano of Mega Crit Games on *Slay the Spire* in early access | a metrics server recording every decision, built during prototyping, grown from three graphs to at least 90; data on how often a card is picked when offered and what it was chosen over, how often it appears in winning decks, and damage taken from an enemy by players using it; a card picked rarely was changed to be more flexible, then found too strong from win data and narrowed; a boss that beat players with many Power cards was weakened against them; changing one card affects its whole archetype; data does not show how things feel; anecdotal reports can reflect a player's style rather than the game's balance | the rates themselves |
| Argüello 2019 (Game Developer; read) | interviews with developers of *Slay the Spire*, *SteamWorld Quest*, *Book of Demons*, *Hand of Fate* and *Cultist Simulator* | Giovannetti cites draft formats such as *Hearthstone*'s Arena as an inspiration for picking cards, and says players are better at telling a team when a card is unsatisfying than whether it is actually good; Lee May (*Hand of Fate*) says choosing five cards makes for more interesting decisions than a larger selection; Alexis Kennedy notes that players react strongly when cards they consider permanent are destroyed | card removal or deck thinning (not covered) |
| Harris 2022 (Game Developer; read) | an interview with Jean-Michel Vilain, creative director at Abrakam, on *Roguebook* | a run starts with 10 cards and the deck grows quickly; the game deliberately pushes players toward large decks, the opposite of trimming to a small strong deck, so that they rarely see the same hand twice and must improvise | measured results |
| Wilde 2026 (PC Gamer; read) | Anthony Giovannetti on *Slay the Spire 2*, from an interview published the year before | 100 to 200 cards considered for each character, cut to around 60; most ideas are cut and very few survive from start to finish | criteria for cutting |

## Procedure

1. **Decide the deck the design wants**: small and refined, where removal is a main choice, or large and varied, where improvising is the point. Write it down; it sets how offers, removal and card power work.
2. **Track deck size through a run**: starting cards, cards offered per fight, how often players take one, removals, and transformations. Compute the size at each act or stage.
3. **Compute what the player can count on at each size** (`card-game-design` step 2): the chance of a key card in the opening hand or by a given turn, at the start, middle and end of a run.
4. **Design the offers**: how many cards per offer, whether skipping is allowed, how rarity and archetype are weighted, and what the player is choosing between. A choice where one card is always right is not a choice.
5. **Check starting cards.** Weak starting cards are what removal and upgrades act on; decide whether removing them is a main path or a side option.
6. **Check archetypes as a whole** (`systems-interaction-map`): each needs enough cards offered early enough to be reachable, and a change to one card moves the whole archetype.
7. **Record decisions from the start**: each offer, what was picked, what was passed over, the deck at each fight, and the result. Pick rate alone mixes up a card's strength with what it was offered against.
8. **Read data together with play** (`playtest-plan-and-report`): use win and pick data to find outliers, and ask testers how cards feel; players are better at naming unsatisfying cards than at judging strength.

## Worked example: *Emberdeep*

Synthetic. A run starts with 10 cards: 5 attacks, 4 blocks and one signature card. The player draws 5 each turn. After each of 15 fights, 3 cards are offered and the player may take one or skip. A shop removes one card for gold, about three times a run. Data from 2,000 runs: the signature card is the reason players give for liking the character, but they say they rarely see it late in a run. *Shieldwall* is picked 9% of the time when offered; decks containing it win 61% of runs against 48% overall.

**Finding 1 (calculation).** The chance of the signature card in the opening hand is 5 ÷ deck size: 50% at 10 cards, 20% at 25 (every offer taken), and 23% at 22 (three removals). Three removals barely help once the deck has grown, so the complaint comes from taking cards, not from too few removals.

**Finding 2 (judgement).** Decide what the character is meant to feel like. If the signature card should be seen often, make skipping an offer attractive (gold, or an upgrade instead of a card), or let the card return to hand; if a large varied deck is the point, as in *Roguebook*, move the character's identity onto something that does not depend on drawing one card.

**Finding 3 (judgement).** *Shieldwall*'s 61% does not show it is too strong. A card picked 9% of the time may be taken mostly by experienced players, or late in runs that are already going well. Compare win rates for runs that were offered it and took it against runs offered it at the same point that passed, split by player experience, before changing it.

**Finding 4 (judgement).** Players' praise of the signature card tells the team it is satisfying, not that it is balanced. Check its win and pick data separately.

## Sources (paraphrased, not quoted)

- Game Developer staff, "How *Slay the Spire*'s devs use data to balance their roguelike deck-builder", Game Developer, February 27, 2018 ([article](https://gamedeveloper.com/design/how-i-slay-the-spire-i-s-devs-use-data-to-balance-their-roguelike-deck-builder)). Read.
- Diego Argüello, "Designing for deck-building in video games", Game Developer, March 29, 2019 ([article](https://www.gamedeveloper.com/design/designing-for-deck-building-in-video-games)). Read.
- John Harris, "Tackling deckbuilding and roguelite design in Abrakam's *Roguebook*", Game Developer, March 4, 2022 ([article](https://www.gamedeveloper.com/design/tackling-deckbuilding-design-in-abrakam-s-roguebook)). Read.
- Tyler Wilde, "'It's kind of like you're a butcher': Hundreds of *Slay the Spire 2* card ideas were cut during development in an 'incredibly destructive process'", PC Gamer, March 6, 2026 ([article](https://www.pcgamer.com/games/card-games/its-kind-of-like-youre-a-butcher-hundreds-of-slay-the-spire-2-card-ideas-were-cut-during-development-in-an-incredibly-destructive-process)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
