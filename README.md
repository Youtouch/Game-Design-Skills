# Game Design Skills

Agent skills for a game designer and level designer AI companion.

## Scope

- **Design only.** Skills help reason about, document, and critique game and level design. They do not cover engine implementation, code, or asset production.
- Covers general game design and level design, including Rational Game Design and Rational Level Design.
- Skills keep claims of different kinds apart: a rule trace or calculation, an available cue, a player's interpretation, and a reported experience are checked in different ways. See [design critique](skills/design-critique/SKILL.md) and [source boundaries](skills/design-critique/sources.md).

## Skills

Every skill has a worked example. Examples are synthetic and labelled as such.

Not sure where to start? [game-design-companion](skills/game-design-companion/SKILL.md) routes a request to the right skills and states the rules they share.

**Concept and structure**

| Skill | Use it to |
|---|---|
| [concept-ideation](skills/concept-ideation/SKILL.md) | generate varied concepts from a brief, then narrow by riskiest assumption and cheapest test ([novelty check](skills/concept-ideation/novelty.md)) |
| [core-loop-analysis](skills/core-loop-analysis/SKILL.md) | map loops by timescale and one-time arcs; find broken or disconnected loops ([motivation models and their limits](skills/core-loop-analysis/motivation.md), [sessions and timers](skills/core-loop-analysis/sessions-and-timers.md), [farming and daily-life sims](skills/core-loop-analysis/daily-life-sims.md), [minigames and side activities](skills/core-loop-analysis/minigames.md), [photography games and photo modes](skills/core-loop-analysis/photography.md)) |
| [design-teardown](skills/design-teardown/SKILL.md) | analyse a reference game and extract principles with their supporting conditions |
| [design-deepening](skills/design-deepening/SKILL.md) | deepen an existing mechanic or system with the smallest change: decision inventory, skill ladder, shallowness diagnosis ([randomness, luck and skill](skills/design-deepening/randomness.md)) |
| [prototype-plan](skills/prototype-plan/SKILL.md) | pick the riskiest question, the cheapest fidelity that can answer it, and pass/fail criteria before building |
| [game-design-doc](skills/game-design-doc/SKILL.md) | write one-pagers, feature specs, and system specs anchored on pillars ([player-facing rules](skills/game-design-doc/rules-writing.md)) |

**Mechanics and Rational Game Design** (one example mechanic, the sprout seed, runs through these)

| Skill | Use it to |
|---|---|
| [mechanic-atomizer](skills/mechanic-atomizer/SKILL.md) | split a mechanic into atoms, skill loops, and tunable parameters |
| [difficulty-matrix](skills/difficulty-matrix/SKILL.md) | turn parameters into provisional difficulty bands and interactions ([adapting difficulty per player](skills/difficulty-matrix/adaptation.md); [failure cost and checkpoints](skills/difficulty-matrix/failure-cost.md); [games with one difficulty](skills/difficulty-matrix/one-difficulty.md); [computer opponents](skills/difficulty-matrix/computer-opponents.md); [saving, reloading and quitting](skills/difficulty-matrix/saving.md)) |
| [mechanic-introduction-plan](skills/mechanic-introduction-plan/SKILL.md) | sequence teaching, practice, challenge, and combination |
| [educational-game-design](skills/educational-game-design/SKILL.md) | design a game that teaches something outside the game: build the content into the winning action, remove cues that bypass it, plan scaffolding, spaced sessions and a test outside the game |
| [feedback-and-readability](skills/feedback-and-readability/SKILL.md) | specify signs and feedback across channels, with priority and timing ([displayed odds](skills/feedback-and-readability/displayed-odds.md); [haptics and resistive triggers](skills/feedback-and-readability/haptics.md)) |
| [game-feel](skills/game-feel/SKILL.md) | specify movement, jump arcs, forgiveness windows, and camera as parameters tied to level metrics ([attack timing, cancels and buffers](skills/game-feel/combat-timing.md); [dodges, blocks and parries](skills/game-feel/dodge-block-parry.md); [aiming and aim assistance](skills/game-feel/aiming.md); [online play and latency](skills/game-feel/online-latency.md); [3D cameras](skills/game-feel/camera-3d.md); [rhythm and timing windows](skills/game-feel/rhythm-timing.md); [vehicle handling](skills/game-feel/vehicles.md); [flight and space combat](skills/game-feel/flight.md); [traversal moves: swinging, grappling, wall-running, climbing](skills/game-feel/traversal.md); [adapting a real sport](skills/game-feel/sports.md); [VR locomotion and comfort](skills/game-feel/vr-comfort.md); [simplified control schemes](skills/game-feel/control-schemes.md); [touch controls](skills/game-feel/touch-controls.md); [movement and fitness games](skills/game-feel/exertion.md)) |
| [ui-and-hud](skills/ui-and-hud/SKILL.md) | plan HUD and menus by information need, placement, flows and input navigation; heuristic pass ([health, damage and status display](skills/ui-and-hud/status-display.md), [settings screens](skills/ui-and-hud/settings-screens.md)) |
| [audio-design](skills/audio-design/SKILL.md) | specify sounds by function, identity, position and mix priority; music and voice by state ([adaptive music](skills/audio-design/adaptive-music.md)) |
| [systems-interaction-map](skills/systems-interaction-map/SKILL.md) | map systemic interactions, trace chains and loops, protect forbidden outcomes ([physics and chemistry sandboxes](skills/systems-interaction-map/sandboxes.md), [day-night cycles and weather](skills/systems-interaction-map/time-and-weather.md)) |

**Numbers: balance, economy, progression, chance**

| Skill | Use it to |
|---|---|
| [ability-kit-design](skills/ability-kit-design/SKILL.md) | design or review a character, class or loadout kit: identity, intended weakness, counterplay, roster overlap, skill floor and ceiling ([fighting-game rosters](skills/ability-kit-design/fighting-rosters.md); [crowd control](skills/ability-kit-design/crowd-control.md); [status effects](skills/ability-kit-design/status-effects.md)) |
| [balance-table-check](skills/balance-table-check/SKILL.md) | find dominated options and cost-curve outliers (with a [helper](skills/balance-table-check/balance_check.py)); [turn order and first-player advantage](skills/balance-table-check/turn-order.md), [type charts and creature rosters](skills/balance-table-check/creature-rosters.md), [shooter weapons and time to kill](skills/balance-table-check/pvp-weapons.md), [real-time strategy armies](skills/balance-table-check/rts-armies.md) |
| [card-game-design](skills/card-game-design/SKILL.md) | design or review a card game or set: draw consistency of deck plans, resource curve, complexity where new players are, cards that read simply and play deeply, randomness ([deckbuilders in a run](skills/card-game-design/deckbuilders.md), [auto battlers](skills/card-game-design/auto-battlers.md)) |
| [tabletop-game-design](skills/tabletop-game-design/SKILL.md) | design or review a board game where players run the rules: time per turn, waits at each player count, scaling, upkeep players must remember, what the table shows, setup and the first game ([cooperative board games](skills/tabletop-game-design/cooperative.md), [legacy and campaign games](skills/tabletop-game-design/legacy.md), [tabletop roleplaying games](skills/tabletop-game-design/roleplaying.md)) |
| [economy-model](skills/economy-model/SKILL.md) | model sources, sinks, converters, and time-to-earn ([crafting and merge boards](skills/economy-model/crafting.md), [survival needs](skills/economy-model/survival-needs.md), [colony builders](skills/economy-model/colony-builders.md), [player trading](skills/economy-model/player-trading.md), [factory games](skills/economy-model/factories.md), [management sims](skills/economy-model/management-sims.md), [inventory limits](skills/economy-model/inventory.md)) |
| [progression-curve](skills/progression-curve/SKILL.md) | design XP and power curves against time targets ([run-based games and meta-progression](skills/progression-curve/run-based.md), [new game plus](skills/progression-curve/new-game-plus.md), [skill trees](skills/progression-curve/skill-trees.md), [incremental and idle games](skills/progression-curve/incremental.md), [strategy endgames](skills/progression-curve/strategy-endgames.md), [achievements and trophies](skills/progression-curve/achievements.md), [collectibles](skills/progression-curve/collectibles.md)) |
| [loot-table-design](skills/loot-table-design/SKILL.md) | compute drop and collection waits, pity, and disclosure (with a [helper](skills/loot-table-design/reward_math.py); [itemization](skills/loot-table-design/itemization.md)) |
| [live-content-plan](skills/live-content-plan/SKILL.md) | plan updates, seasons and events against team capacity and player play time; missed, late and returning players; creep ([player-made levels and sharing](skills/live-content-plan/player-made-content.md)) |
| [monetization-review](skills/monetization-review/SKILL.md) | review shops, currencies and paid random items for real cost, dark patterns, the free path and disclosure ([rules and evidence](skills/monetization-review/references.md), [battle passes](skills/monetization-review/battle-passes.md)) |

**Levels, encounters, enemies, puzzles, quests, story**

| Skill | Use it to |
|---|---|
| [level-brief](skills/level-brief/SKILL.md) | set a level's goals, mechanics, constraints, and success criteria ([levels for speedrunning and score chasing](skills/level-brief/speed-and-score.md), [match-3 and tile puzzle levels](skills/level-brief/match-3.md), [courses built around one idea](skills/level-brief/one-idea-courses.md)) |
| [level-beat-chart](skills/level-beat-chart/SKILL.md) | chart pacing and demands for linear and nonlinear routes ([tension and horror](skills/level-beat-chart/tension-and-horror.md), [open worlds](skills/level-beat-chart/open-worlds.md)) |
| [level-metrics-sheet](skills/level-metrics-sheet/SKILL.md) | model routes, traversal, and sightlines; audit a layout ([spatial lessons](skills/level-metrics-sheet/spatial-reasoning.md), [multiplayer maps](skills/level-metrics-sheet/multiplayer-maps.md), [racing tracks](skills/level-metrics-sheet/racing-tracks.md), [ability-gated worlds](skills/level-metrics-sheet/ability-gated-worlds.md), [battle royale](skills/level-metrics-sheet/battle-royale.md), [wayfinding and guidance cues](skills/level-metrics-sheet/wayfinding.md), [location-based games](skills/level-metrics-sheet/location-based.md)) |
| [encounter-design](skills/encounter-design/SKILL.md) | design combat encounters with roles, arenas, waves, and a pressure check ([co-op scaling and adaptive pacing](skills/encounter-design/coop-and-pacing.md), [tower defense](skills/encounter-design/tower-defense.md), [raids](skills/encounter-design/raids.md), [turn-based tactics maps](skills/encounter-design/tactics-maps.md), [turn-based party battles](skills/encounter-design/turn-based-battles.md), [fog of war and enemy intent](skills/encounter-design/hidden-information.md), [shoot 'em ups and bullet patterns](skills/encounter-design/shoot-em-ups.md), [crowd combat and simultaneous attackers](skills/encounter-design/crowd-combat.md)) |
| [enemy-design](skills/enemy-design/SKILL.md) | specify enemies and rosters: senses, states, attack timelines and punish windows, designed mistakes, intent signals ([stealth](skills/enemy-design/stealth.md); [bosses](skills/enemy-design/bosses.md)) |
| [companion-design](skills/companion-design/SKILL.md) | design allies, pets and escorts: job in play and story, burden, what it must never take from the player, rule bends, presence ([animals and mounts](skills/companion-design/animals-and-mounts.md)) |
| [puzzle-design](skills/puzzle-design/SKILL.md) | prove solvability, find unintended solutions and soft-locks, write hint ladders ([deduction games](skills/puzzle-design/deduction.md); [co-op puzzles](skills/puzzle-design/coop.md); [time loops](skills/puzzle-design/time-loops.md); [escape rooms](skills/puzzle-design/escape-rooms.md); [word games](skills/puzzle-design/word-games.md); [block-pushing and grid puzzles](skills/puzzle-design/grid-puzzles.md); [falling-block puzzles](skills/puzzle-design/falling-blocks.md)) |
| [procedural-generation](skills/procedural-generation/SKILL.md) | specify a generator's purpose, guarantees, intent metrics and expressive range; seeds and player evaluation ([levels assembled from hand-made rooms](skills/procedural-generation/assembled-levels.md); [endless runners](skills/procedural-generation/endless-runners.md)) |
| [quest-design](skills/quest-design/SKILL.md) | structure quests and trace branch state for dead ends and lost content ([side quests](skills/quest-design/side-quests.md)) |
| [narrative-design](skills/narrative-design/SKILL.md) | fit story to play: rules against fiction, delivery channels, choice structure and its content cost ([character creators](skills/narrative-design/character-creators.md); [romance and relationships](skills/narrative-design/relationships.md); [moral choices and reputation](skills/narrative-design/moral-choices.md); [environmental storytelling](skills/narrative-design/environmental-storytelling.md); [dialogue and conversation systems](skills/narrative-design/dialogue.md); [writing for localization](skills/narrative-design/localization.md)) |

**Review and evidence**

| Skill | Use it to |
|---|---|
| [design-critique](skills/design-critique/SKILL.md) | give a prioritized critique against the design's goals, with optional [perspective synthesis](skills/design-critique/perspectives.md) |
| [ranking-and-matchmaking](skills/ranking-and-matchmaking/SKILL.md) | skill estimates and their uncertainty, first games, parties, match quality against waiting time, rating incentives, visible rank ([ranks, placements and seasons](skills/ranking-and-matchmaking/visible-ranks.md)) |
| [social-play-design](skills/social-play-design/SKILL.md) | design co-op, competitive, and asymmetric play around the intended relationship between players ([leads and comebacks](skills/social-play-design/leads-and-comebacks.md), [hidden roles](skills/social-play-design/hidden-roles.md), [build and raid](skills/social-play-design/build-and-raid.md), [one versus many](skills/social-play-design/one-versus-many.md), [spectators and streams](skills/social-play-design/spectators.md), [party games](skills/social-play-design/party-games.md), [asynchronous play](skills/social-play-design/asynchronous.md), [pings and quick chat](skills/social-play-design/pings.md); [toxicity and disruptive behaviour](skills/social-play-design/disruptive-behaviour.md); [guilds and clans](skills/social-play-design/guilds-and-clans.md); [team roles and role queues](skills/social-play-design/team-roles.md)) |
| [accessibility-review](skills/accessibility-review/SKILL.md) | separate intended challenge from incidental barriers and propose options ([flash thresholds, CVAA, APX](skills/accessibility-review/references.md)) |
| [playtest-plan-and-report](skills/playtest-plan-and-report/SKILL.md) | plan a playtest and turn notes into a findings report ([sample size, RITE, rating scales](skills/playtest-plan-and-report/measurement.md)) |
| [telemetry-plan](skills/telemetry-plan/SKILL.md) | plan gameplay telemetry from design questions: metrics with denominators, events, drop-outs, privacy, and reading it with context ([completion funnels and game length](skills/telemetry-plan/completion-funnels.md)) |

## How the skills connect

```mermaid
graph LR
  idea[concept-ideation] --> gdd[game-design-doc]
  idea --> proto[prototype-plan]
  teardown[design-teardown] --> idea
  gdd --> loop[core-loop-analysis]
  loop --> atom[mechanic-atomizer]
  loop --> deep[design-deepening]
  atom --> matrix[difficulty-matrix] --> intro[mechanic-introduction-plan]
  atom --> feedback[feedback-and-readability]
  atom --> feel[game-feel] --> metrics
  feedback --> ui[ui-and-hud]
  feedback --> audio[audio-design]
  loop --> econ[economy-model]
  econ --> loot[loot-table-design]
  econ --> money[monetization-review]
  econ --> live[live-content-plan]
  econ --> prog[progression-curve]
  econ --> balance[balance-table-check]
  balance --> card[card-game-design]
  card --> tabletop[tabletop-game-design]
  intro --> brief[level-brief]
  intro --> edu[educational-game-design]
  brief --> beats[level-beat-chart]
  brief --> metrics[level-metrics-sheet]
  brief --> enc[encounter-design]
  enemy[enemy-design] --> enc
  enemy --> comp[companion-design]
  brief --> puzzle[puzzle-design]
  brief --> pcg[procedural-generation]
  brief --> quest[quest-design]
  gdd --> story[narrative-design]
  story --> quest
  atom --> systems[systems-interaction-map]
  feedback --> access[accessibility-review]
  loop --> social[social-play-design]
  kit[ability-kit-design] --> balance
  kit --> social
  social --> rank[ranking-and-matchmaking]
  beats --> test[playtest-plan-and-report]
  test --> tele[telemetry-plan]
  test --> critique[design-critique]
```

These are typical hand-offs, not a required order.

## Using the skills

Copy or symlink the whole `skills/` folder into a skills directory your agent reads (for Claude Code: `.claude/skills/` in a project, or `~/.claude/skills/` for personal use). Keep the folders together: skills link to each other's lessons with relative paths such as `../design-critique/sources.md`.

The two helpers are standard-library Python 3 scripts. Run them from their skill folder; each prints usage with `--help`.

## Repository

- `skills/<name>/SKILL.md`: one folder per skill, with examples and references beside it.
- `docs/`: [multi-lens design analysis](docs/multi-lens-design-analysis.md) (accepted reasoning direction) and [evaluation cases](docs/evaluation-cases.md).
- `scripts/validate_skills.py`: checks frontmatter, folder names, relative links, and this catalog.
- `tests/`: unit tests for the helpers (`python -m unittest discover tests`).
- `AGENTS.md`: conventions for agents contributing to this repo.

## Protecting `main`

[`.github/rulesets/protect-main.json`](.github/rulesets/protect-main.json) is a ruleset for the default branch. It requires changes to arrive by pull request with the `validate` check passing and review threads resolved, and blocks force-pushes and deletion. It requires no approvals, so a solo maintainer can still merge their own PRs. GitHub does not apply it from the file: import it under **Settings → Rules → Rulesets → New ruleset → Import a ruleset**, review, and save. Raise `required_approving_review_count` once there are other reviewers.

## License

Apache-2.0. See [LICENSE](LICENSE).
