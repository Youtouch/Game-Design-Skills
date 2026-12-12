---
name: live-content-plan
description: Plan or review a game's content after launch - updates, seasons and limited-time events - against how fast players use content up and how fast the team can make it, how much play a time-limited reward demands compared with how much different players actually play, what happens to players who miss an event, join late or return after a break, and how power, rules and size build up over many updates. Use when setting an update or season calendar, designing an event or reward track, when players call events a chore, or when the team cannot keep up with its own schedule. Prices and offers are monetization-review; currency flows are economy-model.
---

# Live Content Plan

A game that keeps receiving content makes promises over time: how often something new arrives, what can be missed, and what a returning player will find. This skill checks a content calendar against two rates, how fast players finish content and how fast the team makes it, and checks each time-limited item against how much the players it is meant for actually play. It does not set prices or revenue goals. Design only.

## Inputs

- What updates are for: keeping current players, bringing back lapsed ones, reaching new ones. The pillars, and anything the game should not become (for example a daily obligation).
- The proposed calendar: update types, intervals, events and their windows, reward tracks.
- Production history: how long past updates of each type took, with the team size.
- Play patterns: sessions per week and session length, for light, typical and heavy players. Real data if the game is live (`telemetry-plan`), otherwise stated assumptions.

## Procedure

1. **State the purpose and the limits.** One line for what each kind of update is meant to do, and one for what the game must not turn into. Every later check refers back to these.
2. **Sort content into loops and arcs.** Arc content (a story chapter, a handcrafted level set) is used up once; loop content (a mode, a rule, a generator) changes what players repeat (`core-loop-analysis`). For each update, estimate hours of arc content for a typical player and what it adds to the loops.
3. **Compare consumption with production.** Hours of arc content a typical player gets from one update, against weeks to build it. If the calendar asks for arcs faster than the team's history shows it can make them, either lengthen the interval, cut the scope of each update, or shift the plan toward loop content. A fixed date with a fixed scope and no slack forces overtime or a late, rough update. When players make and share levels, plan that supply too: see [player-made levels and sharing](player-made-content.md).
4. **Check each time-limited item against play patterns.** Compute play time needed to earn it (`economy-model`), and compare with the time each player group will actually spend inside the window. Name which groups can finish, with how many days to spare, and which cannot. An item only heavy players can finish is a decision about who the event is for; write it down. For a paid battle pass, see [battle passes](../monetization-review/battle-passes.md).
5. **Decide what missing it means.** For each time-limited item: will it return (a rerun, a later shop with earned currency), stay obtainable some other way, or be gone for good? A permanent loss turns the window into pressure to play on the game's schedule; see playing by appointment in [monetization-review](../monetization-review/SKILL.md). Choose it on purpose, not by default.
6. **Walk the late and returning player.** Someone who starts at update 6, or returns after missing three: what can they still reach, what is gone, what do they need to relearn, and how long until they can play with current players? Content removed to manage size or upkeep is an option with a cost to these players; state the cost.
7. **Check creep across a year of updates.** Power: if each update's rewards are stronger, old content becomes trivial and the gap for new players grows (`progression-curve`). Rules: each new mechanic adds to what a new player must learn (`mechanic-introduction-plan`). Size: content, install size and testing load grow with every update.
8. **Check the team's pace.** Plan slack for overruns based on how late past updates were. Decide in advance what gets cut when an update runs late, so the date or the scope moves by choice, not by overtime.
9. **Plan what to watch** (`telemetry-plan`): progress through each event by player group, how many players stop just short of a reward, returns after updates. Do not claim an update raised retention without a comparison that could show it.

## Output

1. Purpose and limits.
2. Calendar table: `update | interval | arc hours | loop change | build weeks (from history) | slack`.
3. Time-limited items: `item | play time needed | window | can finish (by group, days to spare) | if missed`.
4. Late and returning player walk-through.
5. Creep notes for power, rules and size; what gets cut first when late; what to watch.

Worked example: [example.md](example.md).

## Pitfalls

- Planning the calendar from what players would like to receive rather than from what the team has shown it can build.
- Sizing a reward track for the median player and finding out later that half the players cannot finish.
- Treating every event reward as gone forever without deciding that.
- Adding a new rule in every update and never counting the total a new player faces.
- Reading higher activity during an event as proof the event worked, with no comparison.

## Sources (paraphrased, not quoted)

These are practitioner accounts and a design essay, not studies.

- Daniel Cook, "Loops and Arcs", Lostgarden, April 2012 ([post](https://lostgarden.com/2012/04/30/loops-and-arcs)): arcs are consumed and need a content budget; loops are repeated.
- Chris Wilson, "How we're developing our next expansion differently", Path of Exile forum post, about October 2020 ([mirror read](https://devtrackers.gg/pathofexile/p/a89add79-how-we-re-developing-our-next-expansion-differently)): to keep a 13-week expansion cadence after a late, very large update, the studio planned a tightly limited scope, settled features during planning rather than late, and aimed to turn overtime into testing time. Read via a third-party mirror of the post.
- Fraser Brown, "Path of Exile boss on crunch: 'I will not run this company that way'", *PC Gamer*, May 2, 2019 ([article](https://pcgamer.com/path-of-exile-boss-on-crunch-i-will-not-run-this-company-that-way)): the studio head accepts slower improvements to avoid long hours, and chose not to add an event mechanic that fell short of the studio's standard to the permanent game. Interview report.
- Andy Chalk, "Bungie will no longer sunset whole expansions from Destiny 2", *PC Gamer*, August 23, 2022 ([article](https://pcgamer.com/bungie-will-no-longer-sunset-whole-expansions-from-destiny-2)): Bungie had removed older content from 2020 to keep the growing game manageable, then said it would stop removing expansions, while seasonal content would still be removed. News report of the studio's statement.
- Playing by appointment as a dark pattern: Zagal, Björk & Lewis (2013), summarised in [monetization-review](../monetization-review/SKILL.md).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
