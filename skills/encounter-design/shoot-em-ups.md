# Shoot 'em ups and bullet patterns

Reference for shoot 'em ups and other games where the threat is many visible projectiles: how small the player's hit area is, how patterns are built, how to guarantee a way through, keeping bullets readable, waves and level structure, escape tools, and the space dense patterns need. It extends steps 2, 4 and 6 of [encounter-design](SKILL.md). Ship movement values belong to `game-feel`, enemy roles in general to `enemy-design`, and difficulty that changes with play to `difficulty-matrix`.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Koncewicz 2010, *Game Developer* blog | A writer's account of why dense-bullet games shrank the player's hit area | Filling the screen with bullets in games where one hit kills needed a way to stay playable; a hit area of about one pixel, much smaller than the ship, as the classic answer, with near misses feeling like skill rather than unfairness; *Ikaruga*'s two colours, with same-coloured bullets harmless, as another answer | Measured player effects |
| Molinari 2010, *Game Developer* blog (cross-posted from SHMUPtheory) | A practitioner's checklist with named games | Enemy bullets drawn above everything except a minimal interface; strong contrast with backgrounds and different looks for patterns fired together; a small, clearly marked player hit area; no firing from enemies off-screen; enemies that slow, pause or announce themselves before firing; patterns that always leave a way through; an emergency tool such as a bomb, usually with brief invulnerability; boss arrivals clearly announced | Values for speed or density |
| Carotenuto 2015, *Game Developer* blog | A developer's guidelines from the author's own shoot 'em up | A level built on one mechanic: an easy opening wave, a mid-boss once the mechanic is understood, combinations with earlier mechanics after it, a quieter stretch before a boss that sums up the level; waves treated as puzzles; never overloading the screen so the player has no way to survive; bright, high-contrast bullets; backgrounds that cannot be mistaken for hazards | Evidence beyond the author's practice |
| Boghog, "Bullet hell shmup 101" (undated; wiki copy of the author's guide) | A hobbyist designer's guide focused on one Japanese studio's style | Three kinds of pattern, aimed (at the player's current position), static (fixed paths, for obstacles) and random (variety that soon feels unfair), usually combined; enemy streams shaping how players move; tiny hit areas kept consistently centred, with generous hit areas for the player's own shots; bright cores with dark borders, and reds, pinks and purples, which blend less with explosions and gold pickups; bombs as both panic defence and safe boss damage, with a short grace window so a bomb pressed just too late still saves the player; "rank" as difficulty that rises with play | Evidence beyond the genre's conventions |
| McAloon 2017, *Game Developer* | Report of a video with Henri Mustonen, senior level designer at Housemarque, on *Nex Machina* | Every enemy having a clear role, which shows the team what a world is missing; patterns, layout and enemies chosen together to convey information quickly | Values |
| Kerr 2023, *Game Developer* | Interview with Benni Hill and Matthew Reynolds of Bonsai Collective on the first-person *Luna Abyss* | Early patterns that were not dense or complex enough played like an ordinary shooter; denser patterns needing larger arenas for room to dodge | Readability or difficulty in first person |

These are practitioners' guidelines and developers' accounts. None reports a measured effect of a hit-area size, colour or pattern rule on players.

## Procedure

1. **Decide how players survive density.** A tiny hit area (write its size against the ship's), colour polarity, shields or health. If the hit area is much smaller than the ship, show it, at least while moving slowly (Molinari).
2. **Build each pattern from aimed, static and random parts.** Write what each part makes the player do: aimed shots force movement, static ones shape the space, random ones add variety and should stay a small share (Boghog). Note which patterns are meant to push the player in a direction.
3. **Prove a way through.** For every pattern and every combination that can overlap, work out the smallest gap between bullet edges where the player must pass and compare it with the hit area, and the time to reach it at the ship's speed. A pattern with no route is a bug (Molinari; Carotenuto).
4. **Keep bullets readable.** Enemy bullets above everything but the interface; strong contrast with every background in the level; different looks for patterns fired together; bullet colours that differ from pickups and explosions; no background shapes that look like hazards (Molinari; Boghog; Carotenuto). Check each stage's palette, not one screenshot ([feedback-and-readability](../feedback-and-readability/SKILL.md)).
5. **Give each enemy a role and an entrance.** Write each enemy's job in the wave (Mustonen), keep firing for enemies on screen, and let them slow, pause or announce themselves before firing (Molinari). Use weak, numerous enemies to fill gaps between set pieces.
6. **Shape the level around one idea.** Open easy, develop the stage's mechanic, place a mid-boss once it is understood, combine it with earlier ones, give a quiet stretch, then a boss that sums it up (Carotenuto). Courses built this way: [courses built around one idea](../level-brief/one-idea-courses.md).
7. **Set the escape tools.** How many bombs per life, whether they also damage bosses, how long the player is protected, and how many frames late a bomb press still saves them (Boghog). Announce bosses clearly.
8. **Size the space, tune and test.** Denser patterns need more room (*Luna Abyss*); check arena size against step 3. If difficulty rises with play, write what raises and lowers it (`difficulty-matrix`). Record deaths and bomb use per pattern, with the hit-area display on and off, before claiming a pattern is fair.

## Worked example: *Ironfern*

Synthetic. A vertical shoot 'em up with a play field 480 px wide. The ship's sprite is 32 px wide; its hit area is a 4 px circle. The ship moves at 300 px/s, or 150 px/s while focusing. A turret fires rings of 24 bullets (8 px across) and, in the second phase, aimed shots at 400 px/s every 0.25 s from 600 px away. All values are assumptions to test.

**1. Gaps are real long before they look real (calculation, then judgement).** At distance d from the turret, ring bullets are 2πd / 24 apart centre to centre. The hit area fits when 2πd / 24 − 8 > 4, so beyond about 46 px. The whole sprite fits only beyond 2πd / 24 − 8 > 32, about 153 px. Between those distances the ship looks as if it is touching bullets while passing safely. Show the hit area while focusing, or players will treat gaps closer than about 153 px as walls.

**2. The aimed burst outlasts the field (calculation, then judgement).** Each aimed shot takes 600 / 400 = 1.5 s to arrive, and dodging it needs only 2 + 4 = 6 px of sideways movement. Focusing at 150 px/s, the ship moves 37.5 px between shots, so the stream trails behind it. From the centre the ship reaches the wall after 240 / 150 = 1.6 s, and the shots already fired fill the path back for another 1.5 s. A 4 s burst therefore traps players who stream in one direction. Limit bursts to about 1.5 s, or pause so players can turn.

**3. The stage 3 palette hides the bullets (judgement).** Stage 3's background is red and orange, the colours of the turret's bullets and of explosions. Switch the turret to purple cores with dark borders in that stage, keep pickups gold, and check every background the stage scrolls through.

**4. Test each pattern (judgement).** Record deaths and bombs used per pattern and per phase, with the hit-area display on and off, and note deaths that come within a few frames before a bomb press, which suggest the grace window is too short.

## Sources (paraphrased, not quoted)

- Radek Koncewicz, "The 1-Pixel Collision Box", *Game Developer* blog, March 26, 2010 ([post](https://gamedeveloper.com/design/the-1-pixel-collision-box)): why the hit area shrank, and colour polarity. Writer's account.
- Michael Molinari, "The Anatomy of a Shmup", *Game Developer* blog, February 18, 2010 ([post](https://gamedeveloper.com/design/the-anatomy-of-a-shmup)): readability, enemy entrances, routes through patterns, bombs and boss warnings. Practitioner's checklist.
- Attilio Carotenuto, "Designing smart, meaningful SHMUPs", *Game Developer* blog, September 30, 2015 ([post](https://gamedeveloper.com/design/designing-smart-meaningful-shmups)): level structure, waves as puzzles and survivable screens. Developer's guidelines.
- Boghog, "Boghog's bullet hell shmup 101", undated, Shmups Wiki copy of the author's guide ([page](https://shmups.wiki/library/Boghog's_bullet_hell_shmup_101)): pattern types, hit areas, colours, bombs and rank. Hobbyist designer's guide.
- Alissa McAloon, "How Housemarque designed the vibrant bullet hell-scape of *Nex Machina*", *Game Developer*, June 21, 2017 ([article](https://gamedeveloper.com/design/how-housemarque-designed-the-vibrant-bullet-hell-scape-of-i-nex-machina-i-)): enemy roles and patterns chosen with layout; from a video not watched.
- Chris Kerr, "Building the brutal (and brilliant) bullet hell systems of *Luna Abyss*", *Game Developer*, April 14, 2023 ([article](https://gamedeveloper.com/design/building-the-bullet-hell-systems-of-luna-abyss)): pattern density and arena size. Developer interview.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
