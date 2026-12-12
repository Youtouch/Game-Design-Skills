# Survival needs

How to check hunger, thirst and similar needs: meters that drain over time and that the player refills. Each need is a stock in the [economy model](SKILL.md) with a steady sink (the drain) and sources the player has to reach (food, water, rest). This file adds the time budget a need sets for each trip, how needs feed into each other, and the design questions the arithmetic does not answer.

## What the sources support

Two are critics' pieces built on the author's own play; two quote developers. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Livingston 2018 (PC Gamer; read) | a critic's argument from the author's own play of several survival games; no developer quoted | needs that drain fast early can drive new players away (Livingston's examples: starving in *TUG*, dying of thirst within seconds in *Unveil*), so start lenient and tighten later; a meter that starts dropping right after eating (*ARK*) makes players feel they must always refill it; thirst should be more pressing than hunger (in *Better Late Than DEAD* both drained at the same rate); tying needs to an accelerated day cycle forces frequent meals and tying them to real time makes eating too rare, so aim between; needs are more interesting when linked to other systems (*DayZ* links food and water to health and gives foods different effects); adjustable rates in single-player (*ARK* sliders) | any rate or number; that Livingston's preferences hold for other players |
| Couture 2018 (Game Developer; read) | an interview with Michal Stawicki (lead game designer) and Krzysztof Kwiatek (art director) on *Green Hell* | food split into carbs, proteins and fats, each with at least four sources, which with water set maximum health; five ways to get water, some better than others, without the game saying which; sanity depends on self-care (rest, fire, eating well), and eating only worms keeps you alive but hurts sanity; trade-offs such as time by the fire against time elsewhere; beginners looked for medicinal plants only after an injury, often too late, while veterans gathered ahead, and beginners complained there were too few; almost no conventional UI, with wounds shown on the character | measured results of these choices |
| Kelly 2016 (PC Gamer; page 2 read) | an article on *The Long Dark* quoting its developers; page 1 not read and roles not given on page 2 | van Lierop: real starvation takes weeks, but the game makes it dangerous within a few days, which van Lierop argues makes a better problem to solve; the interface shows meters for hunger, tiredness, cold and thirst, and the character voices these needs | rates, or changes made in testing (none given) |
| Strom 2018 (PC Gamer; read) | a critic's essay on the author's own trip in *Subnautica*; no developer quoted | one shortfall can set off others on a long trip (Strom left without spare food and water, and the submarine ran low on power); a routine in the early hours makes the later disruption feel dramatic | that cascades are good for every game or player |

## Procedure

1. **List each need as a stock**: maximum, drain per second of play (by activity if it varies, such as sprinting), what refills it and by how much, what happens at thresholds and at zero, and which other systems it touches.
2. **Write the time budget.** Full to empty is `maximum / drain`. Add carried supplies (a canteen, rations) to get the longest stretch a player can go between refills. Compare it with the trips the core loop asks for, there and back, including the work at the far end. A trip longer than the budget means the player must carry more, find a source on the way, or take damage.
3. **Check the first minutes**: the meter at spawn, the drain, and the time to the nearest source for a player who does not yet know where it is. Livingston argues that harsh early drain drives new players away; decide how lenient the start is on purpose.
4. **Decide what a full meter does**: whether it holds for a while after a refill or starts draining at once, and what that tells the player about how often they must refill.
5. **Count refills per hour**: `3600 / (refill amount / drain)` for each need. Compare with the day cycle and with what the player should spend their time on. Compression is a choice (the *Long Dark* developer's starvation example); write the intended pace and check the numbers give it.
6. **Compare needs with their sources.** For each pair of needs, compare drain rates with how easy each source is to find and carry. Write which need should press hardest and check the rates agree.
7. **Trace the cascade**: what each low or empty need does to the others and to health, speed or stamina. Run one trip where something goes wrong (a fight, a detour, a lost tool) and work out how much worse the outcome gets per extra minute. A small slip that turns into death with little warning is a cliff; decide whether that is the game you want. Map the links with `systems-interaction-map`.
8. **Count choices**: for split needs (nutrients, warmth, sleep), how many sources each has, and what each source costs besides time (a sanity hit, risk, inventory space). If no source costs anything besides time, the only choice is which one is nearest.
9. **Show the state** (`feedback-and-readability`): meters, character voice, visible effects on the body. Check the player sees a need coming before the cascade starts.
10. **Offer settings and measure in play**: adjustable rates where the mode allows (`difficulty-matrix`), and log deaths by cause, time spent at zero for each need, refills per trip, and how far players go from sources (`telemetry-plan`).

## Worked example: *Mirefall*

Synthetic. *Mirefall* is a single-player survival game set in a marsh. Thirst has a maximum of 100 and drains 0.5 a second when walking; hunger has a maximum of 100 and drains 0.2 a second. A canteen holds two drinks of 40 thirst each. At zero thirst, health (maximum 100) drops 1 a second. A new player spawns with thirst at 40; the nearest clean water is 90 seconds' walk away. The copper ridge, where every early tool upgrade needs copper, is 160 seconds' walk from the well at the base, and mining a load takes 60 seconds.

**Finding 1 (calculation).** Thirst at spawn lasts 40 / 0.5 = 80 seconds, and the nearest water is 90 seconds away. A new player who walks straight to it reaches zero thirst 10 seconds early and loses 10 health; one who does not know where it is loses more. If the start is meant to be lenient, spawning at full thirst gives 200 seconds, more than twice the walk.

**Finding 2 (calculation).** Leaving the base with full meters, the copper trip takes 160 + 60 + 160 = 380 seconds and uses 380 × 0.5 = 190 thirst. A full meter plus a full canteen gives 100 + 80 = 180. The trip runs out 10 thirst short: 20 seconds at zero on the way home, 20 health. Hunger uses 380 × 0.2 = 76 of 100, so thirst is the need that sets the trip.

**Finding 3 (calculation).** A 60-second fight on the ridge adds 30 thirst, so the shortfall becomes 40: 80 seconds at zero and 80 health. One extra minute turns a 20-health cost into an 80-health one, and a player who also took 20 or more damage in the fight reaches zero health on the walk home. That is a cliff. Options: a water source on the ridge path, a third canteen drink, or a warning threshold well before zero.

**Finding 4 (calculation, then judgement).** A drink restores 40 thirst, which lasts 80 seconds of constant walking: 45 drinks an hour. A full meal of 100 hunger lasts 500 seconds: about 7 meals an hour. Whether 45 drinks an hour is the activity *Mirefall* wants is a judgement; the numbers say the player drinks about every 80 seconds, about six times as often as they eat.

**Finding 5 (judgement).** The meter starts draining the moment it is full. Livingston argues that this makes players feel they must always refill, and with Finding 4 the risk is high here; a short hold after a full refill is one lever to test.

## Sources (paraphrased, not quoted)

- Christopher Livingston, "How survival games get hunger and thirst wrong, and how to fix it", PC Gamer, September 6, 2018 ([article](https://pcgamer.com/how-survival-games-get-hunger-and-thirst-wrong-and-how-to-fix-it)). Read.
- Joel Couture, "Designing for survival in Steam Early Access hit *Green Hell*", Game Developer, November 13, 2018 ([article](https://gamedeveloper.com/design/designing-for-survival-in-steam-early-access-hit-i-green-hell-i-)). Read.
- Andy Kelly, "Creating a killer wilderness in The Long Dark", PC Gamer, February 19, 2016 ([page 2](https://www.pcgamer.com/creating-a-killer-wilderness-in-the-long-dark/2)). Page 2 read; page 1 not read.
- Steven Strom, "The significance of Subnautica's cascading failures", PC Gamer, February 19, 2018 ([article](https://pcgamer.com/the-significance-of-subnauticas-cascading-failures)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
