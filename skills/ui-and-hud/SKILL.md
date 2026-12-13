---
name: ui-and-hud
description: Plan and review a game's HUD, menus and settings screens as an information and task design - what the player needs to know when, where each element lives (in the fiction or not, in the world or on the screen), how menus are navigated with the target input, and how many steps common tasks take - then run a heuristic pass whose findings are checked with players. Use when designing or reviewing a HUD, menus, an inventory or map screen, settings, or controller and touch navigation, or when players miss status information or get lost in menus.
---

# UI and HUD

A game's interface is how the player gets the information and controls the play needs. This skill plans that interface: what is shown, where, when, and how players move through menus. It builds on `feedback-and-readability`, which specifies signs and feedback for single events; this skill organises the whole screen and the menus around it. Design only: describe content, placement, flow and states, not layout code or art.

## Inputs

- The decisions the player makes and the information each needs (from `feedback-and-readability` step 2, or listed here).
- Platforms, input methods (controller, mouse and keyboard, touch), screen sizes and viewing distance.
- Genre and the game's dominant mode (competitive, role or character play, sensation), and the pillars.
- Existing menus or wireframes, and any reports of players missing information or getting lost.

## Procedure

1. **Inventory information by need.** For each item, write the decision it serves and how often it is needed: always, in a context (combat, aiming, shopping), on demand, or rarely. An item that serves no decision is a candidate for removal.
2. **Place each item with two questions:** is it part of the game's fiction (could the character perceive it)? Is it placed in the game's space or on a screen overlay? Fagerholt & Lorentzon's design space separates elements this way (a health bar on screen; an outline drawn on an object; a readout on the character's suit). Their hypothesis, tested with small groups, is that fiction-integrated UI matters most when the game is about inhabiting a character, and least when it is about competing, where clarity wins. Treat that as a lead, not a rule.
3. **Set hierarchy and density.** Rank items for attention, decide what appears only in context, and keep a budget of always-on elements. Hiding an item saves space but costs recall: if players need it to decide, show it where the decision is made (Nielsen's "recognition rather than recall"). For health, ammunition, enemy health and hit confirmation (numbers, bars, in-world states, toggles): [status-display.md](status-display.md).
4. **Map menu flows as tasks.** For each frequent task (resume, change a setting, equip, check the map, quit), list the steps from play to done and back. Check: a way back from every screen; consistent confirm and back inputs; confirmation only for actions that lose something; sensible defaults; the last-used position remembered where it saves steps. For settings screens (what must be reachable before play, presets, descriptions, previews, restarts, changes during play): [settings screens](settings-screens.md).
5. **Check navigation for each input method.** Controller: every element reachable by directional input, focus always visible, no element only reachable by pointer. Pointer and touch: targets large enough for the device and far enough apart. Text: sized for the viewing distance (`accessibility-review` for text size, contrast, subtitles and remapping).
6. **Run a heuristic pass.** Use game heuristics (Pinelle, Wong & Stach: predictable responses, adjustable settings, sensible computer-controlled behaviour, unobstructed views, skippable content, intuitive and customisable input, responsive controls, visible status, training and help, readable visual representations) and general ones (Nielsen's ten). Each finding is a candidate problem to check, not a verdict: heuristics miss things and can over-report.
7. **Plan task-based tests.** Give players tasks ("turn on subtitles", "find where you can plant next"), and record success, steps taken, hesitations and errors (`playtest-plan-and-report`).

## Output

1. Information table: `item | decision served | frequency | in fiction? | in world space? | placement | shown when | priority`.
2. Flow table: `task | steps from play | steps back | dead ends or traps | fix`.
3. Navigation checks per input method.
4. Heuristic findings, each with severity, evidence type, and the test that would confirm it.

Worked example: [example.md](example.md).

## Pitfalls

- Designing screens before listing decisions. Layout follows information need.
- Making everything diegetic for immersion when the game needs fast, unambiguous status.
- A clean HUD that forces players to open a menu to make a routine decision.
- Menus that work with a mouse and trap a controller player.
- Treating a heuristic pass as a usability test.

## Sources (paraphrased, not quoted)

- Erik Fagerholt & Magnus Lorentzon, *Beyond the HUD: User Interfaces for Increased Player Immersion in FPS Games*, master's thesis, Chalmers University of Technology, 2009 ([pdf](https://publications.lib.chalmers.se/records/fulltext/111921.pdf)): a design space for UI elements by fiction and by placement in the game's space, and a hypothesis linking the value of fiction-integrated UI to the game's dominant mode. Small qualitative studies with console shooters, done with one studio; the commonly cited four-way summary (diegetic, non-diegetic, spatial, meta) simplifies their model.
- David Pinelle, Nelson Wong & Tadeusz Stach, "Heuristic Evaluation for Games: Usability Principles for Video Game Design", CHI 2008, pp. 1453–1462 ([pdf](https://course.ccs.neu.edu/is4300f15/ssl/pinelle-chi08.pdf)): ten heuristics derived from usability problems in 108 PC game reviews across six genres; a preliminary check with five evaluators on one game. The authors note the PC, single-player scope.
- Jakob Nielsen, "10 Usability Heuristics for User Interface Design", Nielsen Norman Group, 1994, last reviewed January 30, 2024 ([article](https://www.nngroup.com/articles/ten-usability-heuristics/)): general interface heuristics, not game-specific.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
