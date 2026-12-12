# Time of day and weather

For day-night cycles, weather, storms and seasons that change how the game plays, not only how it looks. Each time of day or weather state is a cause in the interaction matrix ([systems-interaction-map](SKILL.md) step 2), so the matrix, chains and limiters still apply. Seasons in a daily-life game are in the [daily-life sims reference](../core-loop-analysis/daily-life-sims.md); a world that resets on a fixed clock is in the [time loops reference](../puzzle-design/time-loops.md); real-world timers and sessions are in the [sessions and timers reference](../core-loop-analysis/sessions-and-timers.md); and a frightening night as part of a pacing curve is in the [tension and horror reference](../level-beat-chart/tension-and-horror.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Strzyzewski 2022 on *Dying Light 2* (Gamepressure; read) | interview with lead designer Tymon Smektala | data from the first *Dying Light* suggested that most players missed its nights, which looked great in trailers; the team saw two problems, nights too frightening and too little reason to go out; in the sequel the best loot is easier to reach at night, and taller buildings give more ways to escape night chases | values, or whether the changes worked |
| Kelly 2021 on *Dying Light 2* (PC Gamer; read) | interview with Techland creative director Adrian Ciszewski | humans hold the streets by day and the infected by night, so the ground becomes dangerous and rooftops the safe route; infected that sleep indoors by day leave interiors open to explore at night; night enemies alert others; time in darkness fills an infection meter that items can slow | cycle length or safe zones |
| Lloyd 2018 on *Breath of the Wild* (Zelda Dungeon, from Game Informer; read) | remarks by director Hidemaro Fujibayashi | the team considered letting players control the weather and decided that not controlling it was more fun, since control did not fit the game and added variables, and Link against nature was more interesting; the article's author reports players finding sudden rain irritating because it makes climbing hard | Fujibayashi's view on the rain complaint |
| Jones 2025 on *The Blood of Dawnwalker* (PC Gamer; read) | interview with Rebel Wolves' design director Daniel Sadowski and game director Konrad Tomaszkiewicz | time advances only when the player completes content, not while exploring, so that time is part of the story rather than pressure; players choose what to do and skip under a limited number of days and nights | how it played |
| Donnelly 2017 on *Sea of Thieves* (PC Gamer; read) | Rare dev diary with Valentine Kozin and Shelly Preston | storms are meant to make players feel exposed to the elements, beyond looks; wind turns the rain; heavy rain leaves flooding that lasts after it stops; tall, unruly waves make navigation harder | effects on ship handling |

## Procedure

1. **Write each state as a row of changes**: what day, night, rain, fog or storm does to enemies, visibility, movement, routes, loot and abilities. A state that changes only lighting is decoration; say so. In *Dying Light 2* night swaps who holds the streets and which interiors are open (Kelly).
2. **Give a reason to play the hard state.** Tie something players want to the harder state, such as better loot or places only open then, and compare its expected value with waiting it out (Smektala: too little reason to go out was one of two problems).
3. **Give a way out.** Write escape routes, safe places and ways to wait, and how the danger builds (a meter, a timer, rising pursuit). The sequel's taller buildings were added to give more escapes from night chases (Smektala).
4. **Decide what moves time**: real time, actions, or completed content. Write the cycle length and the share of each state, and work out what a typical session sees. Moving time only with completed content takes away time pressure while exploring (*Blood of Dawnwalker*).
5. **Decide who controls weather and what players can do about it**: wait, shelter, gear, a slower version of the action rather than none. Keeping weather out of the player's hands can be the point (*Breath of the Wild*), but count what it costs when it blocks a core verb, such as rain on climbing.
6. **Warn before a state arrives**, by sky, sound or a forecast, so a change is something to plan for. Sudden rain is a common complaint (Lloyd's report). Keep cues consistent (`feedback-and-readability`).
7. **Leave traces that last**, such as flooding after rain (*Sea of Thieves*), and check them in the matrix: a lasting trace is a new state with its own chains.
8. **Measure what players do in each state**: the share of play time in each, how often they skip or wait out the hard state, deaths and loot per state. *Dying Light*'s team learned from data that most players missed the nights.

## Worked example: *Lowbridge*

Synthetic. *Lowbridge* is an open-world scavenging game. A day lasts 30 real minutes and a night 10. By day a player finds about one supply crate every 5 minutes. At night crates come twice as fast, but a player dies on about 30% of nights, losing everything carried. Players can sleep through the night instantly at any safe house, which also stores crates. Storms cover 15% of the time, each lasts 8 minutes, and make climbing impossible.

**Finding 1 (calculation).** Sleeping turns the 10 night minutes into 10 day minutes, worth about 2 crates. Going out yields 4 crates with 70% survival, so 0.7 × 4 = 2.8 if the player stored the day's crates first. A player still carrying 6 day crates expects 2.8 − 0.3 × 6 = 1.0, less than sleeping. Going out pays only after storing, so say so in play: put a safe house where the night routes start (step 2).

**Finding 2 (calculation).** If storms start independently of the player, a climb reached at a random time falls in a storm 15% of the time, with on average half the storm, 4 minutes, left, so each climb costs an expected 0.15 × 4 = 0.6 minutes of waiting. A session with 20 climbs loses about 12 minutes. Either allow slow, risky climbing in storms or give a counter (step 5), and warn players before storms start (step 6).

**Finding 3 (judgement).** Night changes only crate rate and danger. Opening places only reachable at night, as *Dying Light 2* does with empty interiors, would give night its own reasons to go out beyond rate.

**Finding 4 (judgement, to test).** Log the share of nights slept through, deaths per night, and crates per minute by state; ask testers whether storm starts felt fair. If most testers sleep through every night, the night content is being missed, as it was in the first *Dying Light*.

## Sources (paraphrased, not quoted)

- Martin Strzyzewski, "We've Taken Nights a Bit Too Far - Interview With Dying Light 2's Dev", Gamepressure, February 2, 2022 ([article](https://www.gamepressure.com/editorials/weve-taken-nights-a-bit-too-far-interview-with-dying-light-2s-dev/z7511)). Read.
- Andy Kelly, "How Dying Light 2's day/night system completely transforms the city", PC Gamer, June 13, 2021 ([article](https://www.pcgamer.com/how-dying-light-2s-daynight-system-completely-transforms-the-city/)). Read.
- Rod Lloyd, "Breath of the Wild's Developers Considered Letting Players Control the Weather", Zelda Dungeon, February 17, 2018 ([article](https://www.zeldadungeon.net/?p=128905)). Read.
- Robert Jones, "The Blood of Dawnwalker's design director explains the ARPG's time-as-resource mechanic", PC Gamer, January 16, 2025 ([article](https://www.pcgamer.com/games/rpg/the-blood-of-dawnwakers-design-director-explains-the-arpgs-time-as-resource-mechanic-and-how-both-action-and-inaction-have-consequences)). Read; headline shortened here.
- Joe Donnelly, "Sea of Thieves teases its terrifying and mesmerizing storm system", PC Gamer, July 7, 2017 ([article](https://pcgamer.com/sea-of-thieves-teases-its-terrifying-and-mesmerizing-storm-system)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
