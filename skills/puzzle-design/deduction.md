# Deduction games

Reference for games where the player works out facts (who someone is, what happened, how a place works) and the game checks what they enter: identity and fate books, fill-in-the-blank reconstructions, and games where knowledge is the only progress. It extends step 4 (search space) and step 5 (key inference) of [puzzle-design](SKILL.md). Clue placement in space is in [spatial reasoning](../level-metrics-sheet/spatial-reasoning.md); social deduction between players is in [hidden roles](../social-play-design/hidden-roles.md).

## What the sources support

Developer interviews and talks. None reports measured player outcomes beyond what the developers saw in playtests.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Kawase 2019 (AUTOMATON, in Japanese; read through a machine translation) | an interview with Lucas Pope on *Return of the Obra Dinn* | the game confirms fates only in groups of three because instant feedback on each answer let players guess their way through; many players still guessed, and Pope thinks the game ended up too hard, with clues that are few and easy to miss; each confirmed answer removes options for the rest; players are not forced to solve someone before going on; the first full playtest showed it was too hard, and difficulty was lowered in the final month | numbers on how often players guessed |
| Francis 2018 (Game Developer; read) | an interview with Lucas Pope | the mystery shifted from how people died to who they were, as a logic puzzle compared to *Clue*; the crew was planned at 80 and cut to the 60 that Pope could manage | the confirmation rule |
| Couture 2022 (Game Developer; read) | an interview with Andrejs Klavins, designer at Color Gray Games, on *The Case of the Golden Idol* | testing showed that placing given words into slots in a written account worked better than building sentences from scratch; marking a whole page only right or wrong frustrated players in complex scenes; an indicator that says when two or fewer slots are wrong was added, and it made the game easier and shorter; a limited set of inputs invites brute force; each scene was tested at least five to seven times | how many players brute-forced |
| Couture 2023 (Game Developer; read) | Andrejs Klavins on testing the same game | puzzles were tested as early as possible, first as tables or rough prototypes; a regular group of four or five testers per scene; playtest interviews mattered more than numbers; a clue was removed because it let players skip several steps, and an object was redrawn because testers could not recognise it | measured results |
| Graft 2019 (Game Developer; read) | an interview with Alex Beachum and Loan Verneau, designers of *Outer Wilds* | knowledge is the only thing the player keeps when the 22-minute loop resets, so curiosity is the only reason to explore; a compact solar system favouring depth over sprawl, where clues on one planet answer questions and point to the next; heavy-handed prompts to go somewhere were avoided; tuning the small moments of curiosity took a great deal of playtesting | a hint system |
| Parkin 2016 (Game Developer; read) | a report of Sam Barlow's GDC talk on *Her Story* | players search 300 interview clips by words in their transcripts and cannot watch them in order; leaving things unshown lets the player's imagination fill the gaps | anything about checking answers |

## Procedure

1. **Write every fact the player must establish and its proof**: the clues that together prove it, and where each clue is. A fact with no proof can only be guessed (`puzzle-design` step 1).
2. **Decide how answers are entered and checked**: one fact at a time, in batches, a whole page at once, or with a partial signal such as "two or fewer wrong". Write what each check tells the player.
3. **Count the cost of guessing** under that check: how many tries a blind guess takes, and how many once the player has narrowed each answer to a few candidates. Compare it with the effort of reasoning.
4. **Order the facts** so that easy ones come first and narrow the hard ones. Decide whether the player can go on with facts unsolved.
5. **Check every clue can be perceived and recognised**: drawings, faces, sounds and words. Watch for clues that are few and easy to miss.
6. **Hunt for shortcuts**: a single clue that proves a fact without the intended steps. Decide whether it is welcome or a bypass.
7. **For games where knowledge is the progress**, list each thing the player must learn, every place it can be learned, and what points the player to the next question. Prefer several routes to each piece of knowledge over prompts that tell the player where to go. When the world resets and only knowledge carries over, see [time loops](time-loops.md).
8. **Playtest with fresh players every round** (`playtest-plan-and-report`): designers cannot unknow the answer. Note where testers stall, where they guess, and which clue they used for each fact.

## Worked example: *The Lamplighter's Ledger*

Synthetic. The player names 24 lamplighters, each chosen from the same 24 names, from memories of one night. The current build confirms each name the moment it is right, and testers name the last third of the cast quickly without reading the clues. A later chapter has a written account with 6 blanks and 6 given words, marked only right or wrong as a whole.

**Finding 1 (calculation).** With instant checking, a blind guess at one name takes on average (24 + 1) ÷ 2 = 12.5 tries, and fewer as names are used up. Confirming in sets of three, all three right: a player who has narrowed each of three names to 2 candidates needs on average (8 + 1) ÷ 2 = 4.5 tries; at 3 candidates each, 14 tries; at 6 each, 108.5. Batches make blind guessing costly but leave guessing among a few candidates cheap. That is acceptable if only real deduction gets a player down to two or three candidates.

**Finding 2 (calculation).** The account has 6! = 720 orderings, so a whole-page check gives a stuck player almost nothing to work with. A "two or fewer wrong" signal is true for 16 of them (the answer and the 15 single swaps). Once it shows, at most 15 swaps finish the page. That explains why the *Golden Idol* signal made the game easier and shorter; decide whether the last step should be that cheap.

**Finding 3 (judgement).** Testers naming the last third quickly fits Pope's point that each answer removes options. Check whether the final names are solved by elimination alone; if they are meant to need their own clue, add names that fit no one, or move those characters earlier.

**Finding 4 (judgement).** Run each chapter with four or five fresh testers and ask which clue proved each name, as Color Gray Games did. A clue nobody names may be unrecognisable; a fact everyone proves with an unintended clue is a shortcut.

## Sources (paraphrased, not quoted)

- Ayuo Kawase, interview with Lucas Pope on the development of *Return of the Obra Dinn* (Japanese; headline begins "奇才ゲームクリエイターLucas Pope氏インタビュー[開発編]"), AUTOMATON, July 19, 2019 ([page 2](https://automaton-media.com/articles/interviewsjp/20190719-97599/2/)). Page 2 read through a machine translation, page 3 checked; other pages not read.
- Bryant Francis, "For Lucas Pope, *Return of the Obra Dinn* was a bunch of appealing design problems", Game Developer, November 26, 2018 ([article](https://gamedeveloper.com/design/for-lucas-pope-i-return-of-the-obra-dinn-i-was-a-bunch-of-appealing-design-problems)). Read.
- Joel Couture, "Pursuing the 'Aha!' moment with deductive reasoning game *The Case of the Golden Idol*", Game Developer, November 1, 2022 ([article](https://gamedeveloper.com/design/case-of-the-golden-idol)). Read.
- Joel Couture, "*The Case of the Golden Idol* used frequent testing to sharpen its mystery-solving", Game Developer, March 2, 2023 ([article](https://www.gamedeveloper.com/road-to-igf-2023/-the-case-of-the-golden-idol-i-used-frequent-testing-to-improve-its-mystery-solving)). Read.
- Kris Graft, "Live, die, repeat: How *Outer Wilds* piques curiosity in an ambivalent solar system", Game Developer, June 18, 2019 ([article](https://www.gamedeveloper.com/design/live-die-repeat-how-i-outer-wilds-i-piques-curiosity-in-an-ambivalent-solar-system)). Read.
- Simon Parkin, "'Powerful stories require ambiguity': A story about *Her Story*", Game Developer, March 16, 2016 ([article](https://gamedeveloper.com/design/-powerful-stories-require-ambiguity-a-story-about-i-her-story-i-)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
