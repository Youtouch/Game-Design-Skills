# Romance and relationships

How to plan and check romance and friendship with characters in a game: whether relationships fit, who the characters are apart from the player, how progress is tracked, how players start, read and leave a relationship, what happens on failure, what the content costs, and whether romance has become a prize. Choice structures and their content cost in general are in [structures](structures.md); a companion's job in play is in `companion-design`; character creation and pronouns are in [character creators](character-creators.md).

## What the sources support

Developer interviews, writers' blogs and news reports of interviews. None reports a measured effect of a relationship design on players.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Wolens 2026a (PC Gamer; read) | reports Kevin VanOrd, a *Baldur's Gate 3* writer at Larian, from an Edge interview | approval pop-ups show how companions feel without new dialogue for every situation, which the team could not otherwise have written; the system limits what players can do with companions; at key moments trust lets a companion go along with the player, and otherwise a dice roll decides, easier with higher approval | measured effects; the reporter's own view on meters |
| Wolens 2026b (PC Gamer; read) | the same interview | a friendship counterpart to romance, with its own events, and romances between companions were cut for time | how much they would have cost |
| Serin 2025 (GamesRadar+; read) | an interview with David Gaider, former narrative lead on *Dragon Age* | characters open to any player character ("player-sexual") against fixed orientations: players split between wanting to romance anyone and wanting realistic rejection; Gaider dropped the approach after *Dragon Age 2* because it took agency from characters and limits the stories each can have; characters with their own goals who may distrust or reject the player | which approach players prefer overall |
| Natividad 2025 (The Nerd Stash; read) | an interview with Kathryn Kingsley, who led the *Warframe* relationship system at Digital Extremes | failure must be possible but must never lock a player out for good, handled by tying a reset to the game's monthly loop; about 35 conversations per character, of which 13 to 18 are seen in one run, drawn at random per rank (2 of 4 at one rank); a later mode plays all conversations at a rank because players wanted to see everything; dating several characters at once multiplies the states every other character must check | player data |
| Palumbo 2024 (Wccftech; read) | reports Rebecca Ford, creative director of *Warframe*, on a developer stream | relationships learned by asking characters questions; optional for players who did not come for romance; slow rewards rather than instant ones; about two novels of text | outcomes |
| Freed 2016 (Game Developer blog; read) | a game writer's post on branching romance | romance should fit the game's themes; signpost branches so friendly talk does not start a romance by accident, and keep the status clear; several entry and exit points; meters invite optimising toward a "win"; budget words per character (20,000 against 2,000 as an example of the choice); non-romance paths need equal care; romance as a reward makes other paths feel lesser; let players dislike a partner | data |
| Buchanan 2018 (Game Developer blog; read) | interviews with writers Samantha Wallschlaeger, Ben Gelinas, Ed Sibley and Jared Rosen | a character written to never fully fall for the player (*Mass Effect: Andromeda*); setting and character first, romance last, and never asking why players would want a character, which turns them into a prize; romance as two people choosing, with uncertainty and the threat of rejection | data |
| Murthy 2018 (Game Developer blog; read) | a designer's essay | gift meters that unlock marriage treat affection as bought; obvious "right line" choices make a partner feel guaranteed; hidden information as one alternative | evidence for the alternative |
| Van Allen 2023 (Destructoid; read) | interviews with Amanda Gardner (*Romancelvania*), Dani LaLonders (*ValiDate*) and Teddy Dief (*Pop. Love. Panic!*) | start from what a character wants beyond romance; romance that cannot be "won", without points or prizes; rejection and bad endings; changing routes on feedback, with care not to pull the story off course | data |

## Procedure

1. **Decide what relationships are for.** Romance, friendship, rivalry, or none, and whether they fit the game's themes (Freed). Make relationships optional where players come for something else (*Warframe*). If romance is offered, plan friendship and non-romance paths with equal care; *Baldur's Gate 3*'s friendship system was cut for time, so budget it early.
2. **Write each character before the romance.** What each wants apart from the player (Gardner, Gelinas, Gaider). Decide who can be romanced and on what terms: open to any player character, or with fixed orientations and the possibility of rejection. State the trade-off: availability for every player against each character's own story (Gaider).
3. **Choose how progress is tracked and shown.** A visible meter or approval, hidden values, or choices in scenes with no numbers. Approval shows feelings without writing new lines for every event (VanOrd), but a visible meter invites optimising and buying affection with gifts (Freed, Murthy). If a value gates scenes, check what the fastest path to it skips.
4. **Signpost entry, status and exit.** Make it clear when a choice starts romance rather than friendship, show where the relationship stands, and give several ways in and out, including turning a partner down and disliking one (Freed).
5. **Allow failure without locking players out.** A character may reject, disappoint or decline (Wallschlaeger, Sibley), but plan a way back: a later entry point or a reset (*Warframe*'s monthly loop). List every permanent lockout and the hours of play it can cost.
6. **Count the content.** Words or scenes per character per path, conversations seen in one run against those written (*Warframe*: 13 to 18 of 35), and the states other characters must react to. Exclusive dating needs a reaction to each partner; dating several at once multiplies the states (Kingsley). Count before promising more partners or more freedom.
7. **Check that romance is not the prize.** If an ending, reward or best outcome requires a romance, non-romance players are told their path is lesser (Freed, Gelinas). Romance that cannot be won avoids this (Dief).
8. **Test** (`playtest-plan-and-report`). Ask players where each relationship stands and why, compared with the intended state; include players who skip romance and players who pursue a character the team did not expect. Weigh feedback against the story's direction (LaLonders).

## Worked example: *Hartwell*

Synthetic. A farming life sim with 8 romanceable villagers. Each has a 0 to 100 affection meter raised by gifts; at 100 a marriage scene unlocks. Each villager has 12 romance scenes. No numbers here were measured.

**Finding 1 (calculation, then judgement).** A favourite gift gives +8, one gift a day. 100 / 8 = 12.5, so 13 days to marriage with no conversation, once players share gift lists. Affection is bought (step 3). Tie scenes to choices in conversation, cap what gifts alone can reach, and let some scenes need the player to have learned something about the villager.

**Finding 2 (calculation).** 8 villagers × 12 romance scenes × 1,500 words = 144,000 words. A friendship path of 8 scenes each, at the same length, adds 8 × 8 × 1,500 = 96,000, for 240,000 in all. Step 1 asks for that second path; decide whether to cut villagers or scenes rather than drop friendship.

**Finding 3 (calculation, then judgement).** Married villagers are mentioned by the other 7 in festival scenes. Exclusive marriage needs 8 versions of each such line set, plus one for an unmarried player; allowing any combination of partners would mean 2⁸ = 256 states. Keep marriage exclusive unless the reaction count is budgeted.

**Finding 4 (judgement).** Giving a disliked gift three times sets a permanent "estranged" flag. In a game played over 60 hours, that can lock a villager for the rest of the save. Add a way back, such as an apology scene after a season.

**Finding 5 (judgement).** The best ending requires marriage. Give the friendship path an ending of its own of equal weight.

## Sources (paraphrased, not quoted)

- Joshua Wolens, "Baldur's Gate 3 writer says its Dragon-Agey rep system is there to stop you totally breaking the NPCs, but it 'becomes a dice roll' at points to keep romance natural", PC Gamer, March 23, 2026 ([article](https://www.pcgamer.com/games/baldurs-gate/baldurs-gate-3-writer-says-its-dragon-agey-rep-system-is-there-to-stop-you-totally-breaking-the-npcs-but-it-becomes-a-dice-roll-at-points-to-keep-romance-natural/)). Read; reports an Edge interview.
- Joshua Wolens, "Baldur's Gate 3 had romance system ambitions that got killed by 'time constraints,' like a 'friendship' alternative for the companions you don't smooch", PC Gamer, March 25, 2026 ([article](https://www.pcgamer.com/games/baldurs-gate/baldurs-gate-3-devs-had-bigger-romance-system-ambitions-that-got-killed-by-time-constraints-like-a-platonic-friendship-system-for-the-companions-you-dont-smooch)). Read.
- Kaan Serin, "Ex Dragon Age writer pushes back on RPG casts who are all romanceable and instantly into you", GamesRadar+, May 25, 2025 ([article](https://www.gamesradar.com/au/games/dragon-age/ex-dragon-age-writer-pushes-back-on-rpg-casts-who-are-all-romanceable-and-instantly-into-you-that-limits-the-different-types-of-stories-you-can-do/)). Read.
- Sid Natividad, "Why Polyamory is a 'Nightmare' & All You Need to Know About Warframe's Romance in an Interview with Kathryn Kingsley", The Nerd Stash, March 19, 2025 ([article](https://thenerdstash.com/why-polyamory-is-a-nightmare-all-you-need-to-know-about-warframes-romance-in-an-interview-with-kathryn-kingsley)). Read.
- Alessio Palumbo, "Warframe: 1999 Has Two Novels Worth of Lines Dedicated to Relationship and Romance", Wccftech, December 2, 2024 ([article](https://wccftech.com/warframe-1999-has-two-novels-worth-of-lines-dedicated-to-romance)). Read.
- Alexander Freed, "Writing Romance in (non-Romance) Games: Branching Romances", Game Developer blog, August 8, 2016 ([post](https://www.gamedeveloper.com/design/writing-romance-in-non-romance-games-branching-romances)). Read.
- Greg Buchanan, "How do you approach writing romance in games?", Game Developer blog, April 11, 2018 ([post](https://www.gamedeveloper.com/design/how-do-you-approach-writing-romance-in-games-)). Read.
- Nikhil Murthy, "Thoughts on Romance in System-Driven Games", Game Developer blog, August 27, 2018 ([post](https://gamedeveloper.com/design/thoughts-on-romance-in-system-driven-games)). Read.
- Eric Van Allen, "Love, pain, and hotties: Game devs talk about what makes digital dating tick", Destructoid, May 19, 2023 ([article](https://www.destructoid.com/electric-love-dating-sims-romance-making-of-interview-feature/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
