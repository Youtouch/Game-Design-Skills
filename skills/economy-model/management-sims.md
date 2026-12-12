# Management and tycoon sims

How to check a game where the player builds and runs a business for simulated customers (hospitals, theme parks, zoos, museums): what customers come for, what they need and how much of it the player sees, where realism stays and where it is simplified, how failure works, and how systems are introduced. Flows of money and goods are in the [economy model](SKILL.md); simulated workers and hauling are in [colony builders](colony-builders.md); needs meters are in [survival needs](survival-needs.md). This file adds what management-sim developers reported about customers and running the business.

## What the sources support

Developer interviews and reports of developer diaries. None reports measured outcomes for a design change.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Dealessandri 2019 (MCV; read) | an interview with Mark Webley, Gary Carr and Ben Hymers, co-founders of Two Point Studios, on *Two Point Hospital* | the aim was accessible but deep; an interface that looks easy and lets players dig deeper as they wish; personality traits make characters react differently to each other so sessions differ; the team underestimated how much work the interface would be | data on players |
| Taylor-Kent 2025 (GamesRadar+; read) | an interview with Luke Finlay-Maxwell and Ben Huskins on *Two Point Museum* | in the earlier games visitors arrived with a problem to solve; in *Museum* the player has more say in shaping the visit, and guests look at what the player has made; the team wanted the game less linear, with random finds so players have different experiences | how goals are scored |
| Hafer 2025 (Epic Games Store news; read) | an interview with Finlay-Maxwell, Huskins and Jo Koehler | outside players are brought in early and the design changes with feedback; the expedition system was cut back so it supports the museum rather than leading; staff on expeditions go missing rather than die, because deaths felt too harsh; systems are introduced gradually, with ticket prices and zoning within the first few hours | how many testers |
| Harris 2020 (Game Developer; read) | an interview with four Frontier developers on *Planet Zoo* | each species' needs start from real animal care manuals, with rough edges kept for players to manage; each species has a stance toward guest crowds, and players can hide animals from view with plants; disease was changed from underwhelming and very punishing to a penalty for letting cleanliness fall below a threshold; harder species have more challenges rather than being better versions of others; behind-the-scenes feeding, cleaning and transport were simplified because the clock keeps running; a bug flooded the player market with cheap animals until it was fixed | figures for the market |
| Hanson 2021 (TechRadar; read) | an interview with Steve Wilkins, *Planet Zoo* game director, plus the author's own description of *Theme Park* | Wilkins: balance real expectations against fun; litter sizes are smaller than real ones so players are not overwhelmed; the author describes *Theme Park* (1994) letting players salt fries so drinks sold better at a stall nearby | that the *Theme Park* example came from a developer |
| Donnelly 2016 (PC Gamer; read) | a report of a Frontier developer diary on *Planet Coaster* guests | guests know their surroundings and choose, for example, whether to take park transport or walk; families are less likely to ride high-speed rides; tiredness, hunger and toilet needs shape behaviour; *Theme Park* reported guest feedback in single words | what players see of guests' thinking |
| Atari 2024 (Atari Club on Medium; no author on the page; read) | an interview with Chris Sawyer on *RollerCoaster Tycoon* | success rests on understanding guests' needs; Sawyer wanted the game easy to succeed at and about building fun parks rather than business strategy, and calls its financial balancing crude; each coaster type has its own strengths and weaknesses; train speed is shown faster than the physics because the real speed did not look right | scenario tuning methods |

## Procedure

1. **Say what customers come for.** A problem the player must solve (patients, students) or the player's creation to enjoy (a park, a museum). Fixed problems suit fixed goals; enjoying a creation suits goals that reward what the player chose to build (Taylor-Kent).
2. **List customer needs and preferences by group.** Basic needs (food, rest, toilets), what each group prefers (families and thrill rides), and how each changes behaviour. Decide what the player sees: a single word per customer, thoughts, or totals.
3. **Trace each need to money.** For every service: capacity per hour, demand per day, price, and what one service does to demand for another. Find the bottleneck that turns customers away (economy-model steps 2 to 4).
4. **Decide realism system by system.** Keep real what makes the stars of the game (animal behaviour, ride physics as a model), and simplify chores that the running clock would make tedious (feeding, cleaning, litter sizes). Where the real thing looks wrong on screen, show what looks right (Sawyer's coaster speed).
5. **Tie failure to something the player controls.** A random disaster that cannot be prevented reads as punishment; a threshold on a stat the player manages (cleanliness) gives a warning and a fix. Match the harshness to the tone (deaths versus missing staff).
6. **Give options their own strengths.** Each ride, species or room should have pros and cons, with harder ones adding challenges rather than simply being better.
7. **Introduce systems in order.** List each system and when the player meets it. Prices and zoning can come within the first hours; keep the interface looking simple while the depth waits behind it (`mechanic-introduction-plan`).
8. **Test with outsiders early, and watch the whole simulation.** A bug in one system (a market seed) can distort prices everywhere. Log prices and demand over time (`telemetry-plan`).

## Worked example: *Saltmarsh Spa*

Synthetic. A spa management game. 300 guests a day, open 10 hours. A massage takes 30 minutes; there are 2 therapists, each paid 150 coins a day; a massage costs 40 coins. 25% of guests want one. A random outbreak closes the pools for 2 days, about once a month. Testers spend most of their time decorating.

**Finding 1 (calculation).** Two therapists give 2 × 10 × 2 = 40 massages a day; demand is 0.25 × 300 = 75, so 35 guests leave without one. Two more therapists (80 a day) serve everyone: 35 × 40 = 1,400 coins more a day for 300 more in wages.

**Finding 2 (calculation).** Free salted crackers (0.5 coins each, 300 a day, 150 coins) raise juice sales from 20% to 35% of guests at 4 coins: 45 more juices, 180 coins. The trick nets 30 coins a day, too little to be worth teaching.

**Finding 3 (judgement).** The random outbreak cannot be prevented. Change it to a threshold on pool cleanliness, with a warning, as *Planet Zoo* did with disease.

**Finding 4 (judgement).** Guests come to treat aches, but testers enjoy decorating. Add a goal that rewards how guests rate the spa's rooms, not only treatments given.

## Sources (paraphrased, not quoted)

- Marie Dealessandri, "When We Made… Two Point Hospital", MCV/Develop, March 28, 2019 ([article](https://mcvuk.com/development-news/when-we-made-two-point-hospital/)). Read.
- Oscar Taylor-Kent, "'Player expression' has been vital for Two Point Museum, whether you're displaying captured ghosts or frozen cavemen in your dream exhibit", GamesRadar+, January 26, 2025 ([article](https://gamesradar.com/games/simulation/theres-a-much-bigger-focus-on-what-you-think-is-important-as-the-player-how-two-point-museum-evolves-on-its-quirky-management-predecessors)). Read.
- Len Hafer, "Inside the design of Two Point Museum: iterating on success and imagining the future", Epic Games Store news, June 25, 2025 ([article](https://store.epicgames.com/news/inside-the-design-of-two-point-museum-iterating-on-success-and-imagining-the-future)). Read.
- John Harris, "Designing the simulation of the wild and wonderful Planet Zoo", Game Developer, January 29, 2020 ([article](https://www.gamedeveloper.com/game-platforms/designing-the-simulation-of-the-wild-and-wonderful-i-planet-zoo-i-)). Read.
- Matt Hanson, "Playing god: how Frontier aimed to build the perfect management sim with Planet Zoo", TechRadar, September 1, 2021 ([article](https://www.techradar.com/news/playing-god-how-frontier-aimed-to-build-the-perfect-management-sim-with-planet-zoo)). Read.
- Joe Donnelly, "Planet Coaster will rely on sophisticated 'Guest Brains' to determine attendee behaviour", PC Gamer, October 28, 2016 ([article](https://pcgamer.com/planet-coaster-will-rely-on-sophisticated-guest-brains-to-determine-attendee-behaviour)). Read.
- "Interview with RollerCoaster Tycoon's Creator, Chris Sawyer", Atari Club on Medium, March 27, 2024 ([article](https://medium.com/atari-club/interview-with-rollercoaster-tycoons-creator-chris-sawyer-684a0efb0f13)). No author on the page. Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
