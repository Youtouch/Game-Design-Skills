---
name: companion-design
description: Design or review a companion - an ally, pet, sidekick or escorted character controlled by the game who accompanies the player for a long stretch - by setting its job in play and in story, its power and vulnerability, the burden it adds, what it must never take from the player, the rules it may bend, how it stays present and talks, and how to test it. Use when adding a companion, when players say a companion is useless, in the way, or plays the game for them, or when an escort section frustrates. Enemies are enemy-design; other human players are social-play-design.
---

# Companion Design

A companion is a character the game controls who stays with the player for much of the game. Players judge it as a character and as a teammate at once, so a companion that is lovable but in the way, or useful but lifeless, both fail. This skill specifies the companion's role and behaviour in design terms. Design only; it does not write AI code.

## Inputs

- The player's toolkit, pace and the game's pillars.
- The companion's intended place in the story.
- Where it travels with the player: spaces, modes (combat, stealth, puzzles, traversal) and how long.

## Procedure

1. **Name its job in play and in story.** What does the player get from it in play: information, a skill they lack, protection, carrying, company? What does it carry in the story? Ask the plain question: could the player do this part as well without it? If yes everywhere, its play value is weak. Bouquet and colleagues' review describes companions by story relevance and gameplay relevance, and by power relative to the player.
2. **Set power and vulnerability.** Decide whether it is weaker than, equal to or stronger than the player, and whether it can be hurt, die or fail the mission. In the games Bouquet and colleagues reviewed, weaker companions tended to matter more to story and equals more to play; that describes their sample, not a rule. A companion the player must protect adds to everything else the player tracks; make that a choice, not a default. For animals and mounts (steering, refusals, bond, permanent loss, calling them back): [animals-and-mounts.md](animals-and-mounts.md).
3. **List the burden it adds**, with a decision for each (keep, limit, remove): waiting for it, rescuing it, being blocked by it, it using the player's resources, it revealing the player in stealth, it failing an objective. Escort sections where the player must watch the companion constantly are a common complaint in commentary and in the studies a journalist summarised; check each burden against what the player gains in step 1.
4. **Protect the player's achievement.** List the actions the companion must never take because they belong to the player: the decisive hit, solving the puzzle, choosing the route. A companion that is too strong leaves the player watching, a point researchers quoted on this make repeatedly. Prefer actions that complement what the player is doing over actions that repeat or replace it.
5. **Decide which rules it may bend, and whether players will notice.** Common bends: enemies ignore it while the player hides (Naughty Dog's account of Ellie), it cannot die, it catches up off-screen. Each removes a burden and can break belief when seen. Say for each bend where players might see it and whether that is acceptable.
6. **Plan presence and attention.** Where it stands relative to the player (Irrational placed Elizabeth ahead, in the player's view), what in the world it notices and how often (timers and cooldowns so its attention looks natural), and how it signals from off-screen (a sound that leads the player to it).
7. **Budget what it says and signals.** Which warnings and hints it gives, how often a line may repeat, and how it talks to other characters, not only the player (`narrative-design`, `audio-design`).
8. **Check that its parts agree.** Appearance, awareness, personality and agenda, behaviour, communication, relation to the player, and significance: a human-looking companion raises expectations of human behaviour (a researcher's finding as reported in the press). Where one aspect promises more than another delivers, change one.
9. **Plan tests.** Record time spent waiting for or rescuing it, failures it caused, the share of key actions it took, and what players say unprompted ("babysitting", "watching it play") (`playtest-plan-and-report`, `telemetry-plan`).

## Output

1. Companion card: job in play, job in story, power and vulnerability.
2. Burden table: `burden | when | cost to the player | decision | lever`.
3. Never-take list and complementary actions.
4. Rule bends: `bend | burden removed | where it shows | accepted?`.
5. Presence, attention and communication rules.
6. Consistency notes across aspects; test measures.

Worked example: [example.md](example.md).

## Pitfalls

- Characterisation used to make up for a companion that gets in the way.
- A helper that solves the player's problems for them.
- Protection duty added by default because the companion can be hurt.
- Rule bends that are invisible on paper and obvious in play.

## Sources (paraphrased, not quoted)

- Kimberley Wallace, "By Your Side: Irrational Discusses How It Kept Players Connected With Elizabeth", *Game Informer*, March 18, 2014 ([article](https://gameinformer.com/b/news/archive/2014/03/18/by-your-side-irrational-discusses-how-it-kept-players-connected-with-elizabeth)). Read: report of John Abercrombie's GDC 2014 talk; positioning ahead of the player, independent attention with timers and cooldowns, off-screen cues.
- "Video: Ellie's buddy AI in *The Last of Us*", *Game Developer*, May 14, 2014 ([page](https://www.gamedeveloper.com/design/video-ellie-s-buddy-ai-in-i-the-last-of-us-i-)). Read the page text only, not the talk: Max Dyckhoff on not letting Ellie give the player away, and on bending systems for fun.
- Eric Bouquet, Ville Mäkelä & Albrecht Schmidt, "Exploring the Design of Companions in Video Games", Academic Mindtrek 2021 ([pdf](https://www.medien.ifi.lmu.de/pubdb/publications/pub/bouquet2018mindtrek/bouquet2018mindtrek.pdf)). Read: a descriptive design space from literature and over 40 games, not tested with players or designers.
- Ben Lindbergh, "An Ode to AI Sidekicks", *The Ringer*, June 30, 2020 ([article](https://www.theringer.com/2020/06/30/video-games/last-of-us-part-ii-ai-sidekicks-non-player-characters)). Read: journalism quoting researchers (Emmerich, Cerny, Schrum) on burden, companions that are too strong, and expectations; their studies were not read here.
- Daniel Hunter Dowsing, "A Good Companion: Balancing Emotions and Practicality When Designing Companion Characters", *Game Developer* community blog, October 23, 2015 ([post](https://gamedeveloper.com/design/a-good-companion---balancing-emotions-and-practicality-when-designing-companion-characters)). Read: an opinion piece; usefulness first, burden and lost control as the main faults.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
