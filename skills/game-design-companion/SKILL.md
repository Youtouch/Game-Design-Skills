---
name: game-design-companion
description: Entry point for game and level design help. Routes a request to the right design skills in this set, and states the rules they share (start from the brief, keep claim types apart, label synthetic content). Use when a design request is broad or unclear ("help me design…", "what do you think of my game?"), or spans several skills.
---

# Game Design Companion

Pick the smallest set of skills that answers the actual decision. Most requests need one or two. Design only.

## 1. Find the decision

Ask, or infer and state: what is being decided, for whom, at what stage, under which constraints? If intent is missing, give conditional answers rather than inventing a goal.

## 2. Route

| The request is about… | Start with | Often followed by |
|---|---|---|
| a new idea, a jam theme, "give me concepts" | `concept-ideation` | `game-design-doc` (one-pager) |
| what makes a game tick, retention, "no hook" | `core-loop-analysis` | `economy-model`, `progression-curve` |
| session length, mobile play in short gaps, build or chest timers, "players must check in too often" | `core-loop-analysis` (sessions and timers reference) | `monetization-review`, `live-content-plan` |
| farming game, life sim, cozy game, real-time clock, "the days feel like chores" | `core-loop-analysis` (farming and daily-life sims reference) | `economy-model`, `playtest-plan-and-report` |
| minigames, side activities, a card game or fishing inside a bigger game, "the minigame is the best way to make money" | `core-loop-analysis` (minigames reference) | `economy-model`, `card-game-design` |
| photography game, camera as the main action, photo scoring or grading, photo mode, "the game rated my best photo badly", wrong subject detected in a photo | `core-loop-analysis` (photography games and photo modes reference) | `feedback-and-readability`, `progression-curve` |
| learning from an existing game | `design-teardown` | `core-loop-analysis` |
| a mechanic that gets old, a solved system, expanding an existing design | `design-deepening` | `prototype-plan` |
| what to prototype next, a prototype nobody can interpret | `prototype-plan` | `playtest-plan-and-report` |
| writing or updating a doc or spec | `game-design-doc` | — |
| a rulebook, quick-start or player aid; "players keep asking how X works" | `game-design-doc` (rules writing reference) | `playtest-plan-and-report`, `card-game-design` |
| breaking down a mechanic, tuning parameters | `mechanic-atomizer` | `difficulty-matrix` |
| controls, jumping, camera, "feels floaty" | `game-feel` | `level-metrics-sheet` |
| VR movement, teleport, snap turning, "testers feel sick in VR" | `game-feel` (VR comfort reference) | `accessibility-review`, `playtest-plan-and-report` |
| touchscreen controls, mobile port, virtual sticks, gestures, "the controls feel bad on phones" | `game-feel` (touch controls reference) | `ui-and-hud`, `accessibility-review` |
| motion controls, fitness game, exergame, dance or boxing game played with the body, VR workout, arm fatigue, "is this real exercise?", "players stop after a week" | `game-feel` (movement and fitness games reference) | `accessibility-review`, `playtest-plan-and-report` |
| third-person or 3D camera, "the camera fights me", motion sickness | `game-feel` (camera-3d reference) | `accessibility-review`, `level-metrics-sheet` |
| melee attacks, combos, cancels, "unsafe" or "can't punish" | `game-feel` (combat-timing reference) | `enemy-design`, `ability-kit-design` |
| online lag, tick rate, netcode, rollback, peeker's advantage, "I died behind the wall" | `game-feel` (online latency reference) | `level-metrics-sheet`, `ranking-and-matchmaking` |
| thumbstick aiming, dead zones, aim assist, controller against mouse, "aim assist is too strong" | `game-feel` (aiming reference) | `balance-table-check`, `accessibility-review` |
| dodge rolls, invincibility frames, blocking, parry or deflect windows, posture or stagger meters, "everyone just parries" | `game-feel` (dodge, block and parry reference) | `enemy-design`, `accessibility-review` |
| simple or assisted controls, one-button specials, motion inputs, "is the easy scheme too strong" | `game-feel` (control-schemes reference) | `accessibility-review`, `balance-table-check` |
| sports game, football, basketball, AI teammates, "long balls skip the midfield" | `game-feel` (sports reference) | `social-play-design`, `level-metrics-sheet` |
| cars, karts, boats, steering, drifting, "it understeers" | `game-feel` (vehicles reference) | `level-metrics-sheet`, `accessibility-review` |
| planes, starfighters, spaceships, dogfights, flight assist, HOTAS, "the chase never ends" | `game-feel` (flight reference) | `accessibility-review`, `balance-table-check` |
| grappling hooks, web-swinging, wall-running, climbing with stamina, gliding, "traversal feels slow" | `game-feel` (traversal reference) | `level-metrics-sheet`, `accessibility-review` |
| on-beat inputs, timing windows, audio latency, note charts per difficulty, "I hit it but it missed" | `game-feel` (rhythm-timing reference) | `accessibility-review`, `telemetry-plan` |
| difficulty ramps, bands, spikes | `difficulty-matrix` | `level-beat-chart` |
| one difficulty, no easy mode, hard action game in the style of *Dark Souls*, "players quit at the third boss" | `difficulty-matrix` (one-difficulty reference) | `enemy-design`, `social-play-design` |
| checkpoints, lives, respawn, "dying is tedious", whether to have a fail state | `difficulty-matrix` (failure-cost reference) | `level-beat-chart`, `narrative-design` |
| save systems, save points, autosave, save scumming, Ironman or no-reload modes, "players lose progress when they quit" | `difficulty-matrix` (saving reference) | `core-loop-analysis`, `telemetry-plan` |
| AI opponent for a strategy, card or board game, AI difficulty levels, "the AI cheats", "the AI is too easy once you learn it" | `difficulty-matrix` (computer opponents reference) | `balance-table-check`, `playtest-plan-and-report` |
| tutorials, onboarding, teaching order | `mechanic-introduction-plan` | `feedback-and-readability` |
| educational, serious or training game; quizzes between rounds; "they love it but test scores don't move" | `educational-game-design` | `mechanic-introduction-plan`, `playtest-plan-and-report` |
| players misreading or missing something | `feedback-and-readability` | `accessibility-review` |
| hit chances, success odds, "the RNG is rigged" | `feedback-and-readability` (displayed-odds reference) | `loot-table-design` |
| randomness, RNG, luck versus skill, input or output randomness, "it's all luck", how often the better player wins | `design-deepening` (randomness reference) | `feedback-and-readability`, `loot-table-design` |
| rumble, vibration, haptics, adaptive or resistive triggers, "the controller never stops buzzing" | `feedback-and-readability` (haptics reference) | `game-feel`, `accessibility-review` |
| HUD, menus, settings screens, navigation | `ui-and-hud` | `accessibility-review` |
| options menu, graphics settings, presets, settings before the first scene, "players can't find the subtitles setting", "every change needs a restart" | `ui-and-hud` (settings screens reference) | `accessibility-review`, `game-feel` |
| health bars, damage numbers, diegetic or no HUD, "players can't tell if a hit landed", "players die without knowing they were low" | `ui-and-hud` (status display reference) | `feedback-and-readability`, `accessibility-review` |
| sound, music, cluttered mix, "play by sound" | `audio-design` | `feedback-and-readability` |
| adaptive or interactive music, combat music, music layers, stingers, music repeats too often | `audio-design` (adaptive music reference) | `feedback-and-readability`, `level-beat-chart` |
| systemic interactions, unintended combos | `systems-interaction-map` | `balance-table-check` |
| physics or element sandbox, many solutions, building tools, destructible worlds, "everyone solves it the same way" | `systems-interaction-map` (sandboxes reference) | `puzzle-design`, `playtest-plan-and-report` |
| day-night cycle, weather, storms, "nobody goes out at night", "rain is just annoying" | `systems-interaction-map` (time and weather reference) | `level-beat-chart`, `telemetry-plan` |
| stat tables, dominant options | `balance-table-check` | — |
| going first, seat or side advantage, "player 2 always loses" | `balance-table-check` (turn-order reference) | `card-game-design`, `telemetry-plan` |
| shooter weapons against other players, time to kill, "one gun is best at every range" | `balance-table-check` (shooter weapons reference) | `level-metrics-sheet`, `telemetry-plan` |
| real-time strategy units and counters, rushes and openings, "one unit wins everything" | `balance-table-check` (real-time strategy armies reference) | `telemetry-plan`, `level-metrics-sheet` |
| creature collecting, type chart, team building, fusion, "everyone uses the same type" | `balance-table-check` (creature rosters reference) | `telemetry-plan`, `progression-curve` |
| a card game, deck-builder or set; "my deck never works", "games are decided by the draw" | `card-game-design` | `balance-table-check`, `loot-table-design` |
| auto battler, auto chess, shared unit pool, shop odds, "everyone plays the same team" | `card-game-design` (auto battlers reference) | `balance-table-check`, `economy-model` |
| roguelike deckbuilder, card offers after fights, card removal, "I never draw my best card" | `card-game-design` (deckbuilders reference) | `progression-curve`, `telemetry-plan` |
| board or tabletop game, turn length, player count, upkeep, setup time, "it runs twice as long as the box says", "five players is boring" | `tabletop-game-design` | `card-game-design`, `game-design-doc` (rules writing reference) |
| cooperative board game, quarterbacking, alpha player, "one player plays for everyone", the game as opponent, co-op win rate | `tabletop-game-design` (cooperative board games reference) | `social-play-design`, `difficulty-matrix` |
| legacy board game, campaign board game, sealed boxes or envelopes, stickers and permanent changes, a chapter that cannot be replayed | `tabletop-game-design` (legacy and campaign games reference) | `narrative-design`, `progression-curve` |
| tabletop roleplaying game, TTRPG, game master or GM tools, moves and partial success, session prep, random tables, safety tools, "our GM keeps forcing the plot", "rolls take forever" | `tabletop-game-design` (tabletop roleplaying games reference) | `narrative-design`, `game-design-doc` (rules writing reference) |
| a hero, class or loadout kit; "this character is unfair, useless or samey" | `ability-kit-design` | `balance-table-check`, `enemy-design` |
| fighting-game cast, archetypes, reach and matchups, "our roster is all rushdown" | `ability-kit-design` (fighting-game rosters reference) | `game-feel`, `balance-table-check` |
| stuns, fears, roots, slows, crowd control chains, diminishing returns, "I spent the fight stunned", "bosses are stunlocked" | `ability-kit-design` (crowd control reference) | `enemy-design`, `balance-table-check` |
| poison, burning, bleeding, curses, debuffs, damage over time, effects stacking or refreshing, "poison never matters", bosses immune to everything | `ability-kit-design` (status effects reference) | `balance-table-check`, `systems-interaction-map` |
| currencies, sinks, grind | `economy-model` | `loot-table-design` |
| crafting, recipes, stations, dismantling, merge-game boards and item chains, "crafting feels pointless" | `economy-model` (crafting reference) | `core-loop-analysis`, `progression-curve` |
| hunger, thirst, survival meters, "I spend the whole game eating" | `economy-model` (survival needs reference) | `systems-interaction-map`, `difficulty-matrix` |
| colony or city builder, production chains, haulers, "my colonists are always idle or starving" | `economy-model` (colony builders reference) | `systems-interaction-map`, `encounter-design` |
| management or tycoon sim, hospital, theme park, zoo or museum, customers, prices, "guests leave unhappy" | `economy-model` (management sims reference) | `mechanic-introduction-plan`, `telemetry-plan` |
| factory or automation game, machine ratios, belts, byproducts, "my production keeps stopping" | `economy-model` (factory games reference) | `systems-interaction-map`, `mechanic-introduction-plan` |
| inventory, bag space, carry weight, grid inventory, stash, "my bag is always full" | `economy-model` (inventory reference) | `loot-table-design`, `ui-and-hud` |
| player trading, auction house, market, "nobody farms, they just buy" | `economy-model` (player trading reference) | `loot-table-design`, `telemetry-plan` |
| shop, premium currency, loot boxes, live-ops offers | `monetization-review` | `economy-model` |
| battle pass, season pass, premium reward track, tier skips, "the pass is a grind" | `monetization-review` (battle pass reference) | `live-content-plan`, `economy-model` |
| update or season calendar, events, reward tracks, "events feel like a chore" | `live-content-plan` | `economy-model`, `monetization-review` |
| level editor, player-made levels, sharing, ratings, curation, "nobody plays new levels" | `live-content-plan` (player-made content reference) | `telemetry-plan`, `level-brief` |
| drop rates, gacha, pity, collections | `loot-table-design` | `economy-model` |
| item affixes, rarity tiers, item power, legendary effects, "every drop is junk", "too much time in the inventory" | `loot-table-design` (itemization reference) | `economy-model`, `progression-curve` |
| XP and power curves, time-to-level | `progression-curve` | — |
| achievements, trophies, secret achievements, "nobody earns our achievements", "the trophy list is a grind" | `progression-curve` (achievements reference) | `core-loop-analysis`, `telemetry-plan` |
| collectibles, collect-a-thons, hidden items across a map, "nobody bothers collecting", "players use a guide to find them" | `progression-curve` (collectibles reference) | `level-metrics-sheet`, `level-beat-chart`, `telemetry-plan` |
| idle or incremental game, generators, prestige resets, "the wall" | `progression-curve` (incremental reference) | `economy-model`, `telemetry-plan` |
| 4X or grand strategy late game, victory conditions, "the last hours are just clicking end turn" | `progression-curve` (strategy endgames reference) | `social-play-design`, `telemetry-plan` |
| skill, talent or tech trees, builds, respec, "everyone takes the same build" | `progression-curve` (skill trees reference) | `ability-kit-design`, `telemetry-plan` |
| roguelike or roguelite runs, permanent unlocks, "too grindy between runs" | `progression-curve` (run-based reference) | `procedural-generation`, `difficulty-matrix` |
| new game plus, NG+, second playthrough, carrying gear into a replay, "the second run is too easy" | `progression-curve` (new game plus reference) | `difficulty-matrix`, `narrative-design` |
| a new level, blockout readiness | `level-brief` | `level-beat-chart`, `level-metrics-sheet` |
| match-3 or tile puzzle levels, move limits, blockers, pass rates, "players quit at level 44" | `level-brief` (match-3 levels reference) | `telemetry-plan`, `monetization-review` |
| one gimmick per level, kishōtenketsu, introduce-develop-twist-conclude, platformer course ideas, "the level runs out of ideas" | `level-brief` (one-idea courses reference) | `mechanic-introduction-plan`, `level-metrics-sheet` |
| speedrun or time-trial mode, target times, medals, shortcuts, skips, score attack, "the gold times feel impossible" | `level-brief` (speed and score reference) | `difficulty-matrix`, `ranking-and-matchmaking` |
| pacing of a level | `level-beat-chart` | — |
| open world, map density, "empty world", too many map icons | `level-beat-chart` (open worlds reference) | `level-metrics-sheet`, `quest-design` |
| side quests as a whole, fetch quests, "side content feels like chores", generated jobs | `quest-design` (side quests reference) | `narrative-design`, `level-beat-chart` |
| horror, dread, jump scares, chase sequences, "it stopped being scary" | `level-beat-chart` (tension-and-horror reference) | `enemy-design`, `accessibility-review` |
| jumps, routes, sightlines, getting lost | `level-metrics-sheet` | — |
| metroidvania, ability gates, backtracking, shortcuts, sequence breaks | `level-metrics-sheet` (ability-gated worlds reference) | `level-beat-chart`, `feedback-and-readability` |
| wayfinding, getting lost, landmarks, yellow paint on ledges, waypoints, minimap or compass, "players can't find the way" | `level-metrics-sheet` (wayfinding reference) | `feedback-and-readability`, `playtest-plan-and-report` |
| multiplayer map, spawns, lanes, choke points, high ground, "one side always wins" | `level-metrics-sheet` (multiplayer maps reference) | `social-play-design`, `telemetry-plan` |
| battle royale, shrinking zone, landing, extraction, "the zone kills me on foot" | `level-metrics-sheet` (battle royale reference) | `social-play-design`, `telemetry-plan` |
| location-based or GPS game, real-world play points, "nothing to do in the countryside", playing while driving | `level-metrics-sheet` (location-based games reference) | `accessibility-review`, `telemetry-plan` |
| racing track, corners, braking points, overtaking, "everyone crashes at the same corner" | `level-metrics-sheet` (racing tracks reference) | `game-feel`, `level-beat-chart` |
| a combat fight | `encounter-design` | `feedback-and-readability` |
| co-op scaling by player count, "too easy with friends", a pacing director | `encounter-design` (co-op and pacing reference) | `social-play-design`, `telemetry-plan` |
| raid, large-group boss, mechanics per player, damage check, "one mistake wipes the raid" | `encounter-design` (raids reference) | `enemy-design`, `social-play-design` |
| turn-based tactics, squad maps, cover, "missions drag", interleaved turns | `encounter-design` (tactics maps reference) | `balance-table-check`, `feedback-and-readability` |
| fog of war, scouting, vision and sensor range, showing what enemies will do next, "I keep getting shot from the dark" | `encounter-design` (hidden information reference) | `feedback-and-readability`, `balance-table-check` |
| turn-based RPG battles, party commands, weaknesses and extra turns, MP across a dungeon, "every battle is just attack" | `encounter-design` (turn-based party battles reference) | `enemy-design`, `balance-table-check` |
| tower defense, waves, tower costs, "enemies always leak on wave 2" | `encounter-design` (tower defense reference) | `economy-model`, `balance-table-check` |
| shoot 'em up, shmup, bullet hell, bullet patterns, hitbox, bombs, "there was no way through" | `encounter-design` (shoot 'em ups reference) | `feedback-and-readability`, `difficulty-matrix` |
| beat 'em up, brawler, hack-and-slash crowds, attack tokens or tickets, enemies taking turns, "I got hit from behind" | `encounter-design` (crowd combat reference) | `enemy-design`, `game-feel` |
| an enemy or boss, a roster, "the AI feels dumb" | `enemy-design` | `encounter-design` |
| stealth, guards, detection, "I got spotted and don't know why" | `enemy-design` (stealth reference) | `feedback-and-readability`, `level-metrics-sheet` |
| boss fights, phases, "the boss is unfair" | `enemy-design` (bosses reference) | `encounter-design`, `difficulty-matrix` |
| a companion, pet, sidekick or escort; "it's in the way", "it plays the game for me" | `companion-design` | `enemy-design`, `narrative-design` |
| horse or mount, animal companion, pet bond, "my horse won't come", "the horse keeps throwing me" | `companion-design` (animals and mounts reference) | `game-feel`, `progression-curve` |
| a puzzle or puzzle chain | `puzzle-design` | — |
| co-op puzzle, split information, one player describes and one acts, "one of us just waits" | `puzzle-design` (co-op puzzles reference) | `social-play-design`, `playtest-plan-and-report` |
| mystery or detective game, deducing identities, "players just guess", knowledge as progress | `puzzle-design` (deduction games reference) | `narrative-design`, `level-metrics-sheet` |
| time loop, repeating day, knowledge carries over, "repeating the same steps every loop" | `puzzle-design` (time loops reference) | `narrative-design`, `quest-design` |
| escape room, puzzle room against a clock, game master hints, meta puzzle, "half the team stands around", "too much searching" | `puzzle-design` (escape rooms reference) | `social-play-design`, `educational-game-design` |
| word game, daily word puzzle, guess-the-word, word list, letter set, grouping puzzle, red herring words, "nobody knew that word", "today's word broke my streak" | `puzzle-design` (word games reference) | `procedural-generation`, `telemetry-plan` |
| block-pushing puzzle, Sokoban-like, grid puzzle, turn-based puzzle levels, unintended solution or bypass, "the designer thought this level was easy", level order in a puzzle game, undo and restart | `puzzle-design` (block-pushing and grid puzzles reference) | `procedural-generation`, `telemetry-plan` |
| falling-block puzzle, Tetris-like, Puyo-like, piece randomizer, long piece never comes, top speed impossible, garbage and targeting in versus, "the pieces fall too fast to move" | `puzzle-design` (falling-block puzzles reference) | `game-feel`, `audio-design` |
| generated levels, dungeons, items or worlds; "samey" generated content | `procedural-generation` | `level-metrics-sheet` |
| levels built from hand-made rooms or chunks, room templates, "some generated levels are over instantly", enemy placement in generated levels | `procedural-generation` (assembled levels reference) | `level-metrics-sheet`, `encounter-design` |
| endless runner, auto-runner, course generated as the player runs, speed ramp, "the gap was impossible", "the first mission takes forever", rest between obstacles | `procedural-generation` (endless runners reference) | `game-feel`, `progression-curve` |
| quests, branching, consequences | `quest-design` | — |
| story, lore, dialogue systems, story vs mechanics | `narrative-design` | `quest-design` |
| character creator, avatar customization, body types, pronouns, presets or sliders, "players can't make someone who looks like them" | `narrative-design` (character creators reference) | `ui-and-hud`, `accessibility-review` |
| romance, dating, friendship or approval systems, affection meters, "players marry everyone in two weeks" | `narrative-design` (romance and relationships reference) | `companion-design`, `quest-design` |
| moral choices, karma or morality meters, good and evil paths, faction reputation, "everyone plays the saint" | `narrative-design` (moral choices reference) | `quest-design`, `progression-curve` |
| dialogue trees, hubs, dialogue wheels and paraphrased options, timed choices, barks, "conversations feel like a menu" | `narrative-design` (dialogue reference) | `quest-design`, `accessibility-review` |
| environmental storytelling, staged scenes, "what happened here", props and traces that tell a story, "players walk past the story" | `narrative-design` (environmental storytelling reference) | `level-metrics-sheet`, `feedback-and-readability` |
| localization, translation, text expansion, string variables, plurals and grammatical gender, "the translation broke our sentences" | `narrative-design` (writing for localization reference) | `ui-and-hud`, `procedural-generation` |
| co-op, versus, roles, griefing | `social-play-design` | — |
| toxicity, abusive chat, reports and penalties, commendations or endorsements, voice chat defaults, "our players are toxic" | `social-play-design` (disruptive behaviour reference) | `ranking-and-matchmaking`, `telemetry-plan` |
| guilds, clans, crews, clan progression or weekly clan goals, "small clans can't finish anything" | `social-play-design` (guilds and clans reference) | `progression-curve`, `encounter-design` |
| tank, healer and damage roles, role queues, "nobody wants to tank", long waits for one role, threat and aggro | `social-play-design` (team roles reference) | `ranking-and-matchmaking`, `ability-kit-design` |
| party game, couch co-op, phones as controllers, mixed groups, "too hard with two, too easy with four" | `social-play-design` (party games reference) | `playtest-plan-and-report`, `mechanic-introduction-plan` |
| asynchronous play, turns hours apart, ghosts, messages or structures from other players, "matches take weeks" | `social-play-design` (asynchronous play reference) | `telemetry-plan`, `ranking-and-matchmaking` |
| build and raid, players attack each other's bases or dungeons, base layouts, "one army beats every base", "I lose everything overnight" | `social-play-design` (build and raid reference) | `live-content-plan`, `ranking-and-matchmaking` |
| pings, ping wheel, quick chat, playing without voice, "they spam pings at me when I die" | `social-play-design` (pings reference) | `accessibility-review`, `telemetry-plan` |
| spectators, streaming, esports broadcast, audience voting, "viewers can't follow it" | `social-play-design` (spectators reference) | `feedback-and-readability`, `ui-and-hud` |
| snowballing, "games are decided early", catch-up or comeback rules | `social-play-design` (leads-and-comebacks reference) | `systems-interaction-map` |
| one versus many, killer and survivors, monster and hunters, "nobody wants to play the killer" | `social-play-design` (one versus many reference) | `ranking-and-matchmaking`, `telemetry-plan` |
| social deduction, hidden roles, impostors, voting, "the impostors always win" | `social-play-design` (hidden roles reference) | `playtest-plan-and-report`, `telemetry-plan` |
| ranked play, matchmaking, queues, smurfs, "unfair matches" | `ranking-and-matchmaking` | `social-play-design` |
| placement matches, rank points, demotion, season or split resets, tier distribution, "I win half my games and still drop" | `ranking-and-matchmaking` (visible ranks reference) | `telemetry-plan`, `live-content-plan` |
| barriers for disabled players, assist options | `accessibility-review` | — |
| a playtest plan or notes to summarize | `playtest-plan-and-report` | — |
| what to log, analytics, heatmaps, a dashboard number | `telemetry-plan` | `playtest-plan-and-report` |
| how many players finish, where they stop, game length, "nobody sees the last chapter" | `telemetry-plan` (completion funnels reference) | `progression-curve`, `playtest-plan-and-report` |
| "what do you think?", reviewing a design | `design-critique` | whichever skill its main finding points to |

## 3. Shared rules

- **Keep claim types apart.** A rule trace or calculation, an available cue, a player's interpretation, and a reported experience are established in different ways. Arithmetic can settle feasibility; it cannot settle enjoyment.
- **Check the decisive numbers yourself.** Recompute; do not inherit arithmetic from the user, a source, or an earlier answer.
- **Principles guide, they don't rule.** Breaking a convention can serve the brief. Name who benefits, the cost, and what would reveal a problem.
- **Be honest about evidence.** Do not claim play, playtests, or readings that did not happen. Label invented examples as synthetic.
- **End with the next check:** the smallest observation, prototype, or calculation that could change the recommendation.

## Example

See [example.md](example.md) for three requests and how they route.
