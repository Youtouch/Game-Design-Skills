# Open-world activity density

How to check where things to do sit in an open world: how far apart they are at the player's travel speed, where the gaps fall along the routes players actually take, and which places are marked on the map. This adds to [step 1](SKILL.md), which attaches beats to places for exploration; the quest structure inside each place belongs to `quest-design`, and route modelling to `level-metrics-sheet`.

## What the sources support

All are developer accounts or a blogger's estimates. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Wallace 2021 (Game Informer; read) | interviews with directors and designers of *Ghost of Tsushima*, *Assassin's Creed Valhalla*, *Spider-Man: Miles Morales*, *Immortals Fenyx Rising* and *Cyberpunk 2077* | Jason Connell (Sucker Punch): not something every 10 s, but never three minutes with nothing; reward a player within about 30 s to a minute of heading off in a direction; players stared at the compass and icons, so the map stayed minimal, with wind pointing the way. Philippe Bergeron (Ubisoft Montreal): content placed along the straight line from where one quest ends to where the next begins; icons coloured by kind of reward. Cameron Christian (Insomniac): the city tuned to swing speed, about one large building per two swings. Scott Phillips (Ubisoft Quebec): environmental cues such as glows and whirlwinds; a reveal ability that ended up a bit too easy. CD Projekt Red: density placed deliberately (Miles Tost), small loot hidden rather than marked (Bartosz Ochman); the article notes cities usually hold more than countryside | those figures as targets for other games |
| Adamkiewicz 2012 (Game Developer blog; read) | a blogger's own estimates from play | the gaps between activities shape how a world feels as much as the activities; Adamkiewicz's estimates: in *Skyrim* and *Fallout 3* something meaningful about a minute away at most; a 3 to 5 minute ride with nothing on the way in *Fallen Earth*; a smaller city that felt larger and more tedious with few landmarks and travel limited to streets (*L.A. Noire*) | any measurement: the times are the author's estimates |
| Francis 2022 (Game Developer; read) | Piotr Pawlaczyk, lead level designer on *Dying Light 2* | rooftops and narrow streets favoured over roads so players move fast; a generated city base, then individual places hand-built or reworked so it did not repeat; nooks filled with activities, story details and collectibles; a smaller world with more in it can work better than a larger, emptier one | numbers for density |

## Procedure

1. **Fix travel speeds**: on foot, mount or vehicle, and traversal moves, with how often each is used. Density only means something in seconds at a speed.
2. **Place the activities and tag them**: kind, size (a minute or twenty), reward, and whether they are marked on the map, revealed by a cue in the world, or found by looking.
3. **Compute spacing by region.** For scattered places, mean distance to the nearest one is about 1 / (2√density) if placement were random; that is a rough check, not a model of hand placement. Convert to seconds at each speed. Compare regions rather than the whole map, since an average hides empty regions.
4. **Trace the routes players take**: between quests, from fast-travel points to objectives, along roads. List the gaps along each in seconds. Connell's three minutes and 30 s to a minute are one game's goals; set your own from the intended experience, and decide where long quiet stretches are wanted.
5. **Place on the routes**: Bergeron's straight line between quests is one method. Check what a player can see from the route (`level-metrics-sheet` step 4): an activity behind a hill does not fill a gap.
6. **Decide what is marked**: what the map shows from the start, what a cue in the world reveals, and what stays hidden. More icons can pull eyes to the map and compass, as Connell describes.
7. **Measure in play** (`telemetry-plan`): time between activity starts, share of activities found unmarked, time spent on the map screen, and fast-travel use by region. Heavy fast travel out of one region may point to an empty one.

## Worked example: *Thistledown Isle*

Synthetic. The island is 2 km by 2 km with 40 activities: 36 in the coastal half and 4 in the inland half. Players run at 6 m/s and ride at 14 m/s. The main quest route crosses the inland half for 1,800 m with one activity at its middle.

| Region | Activities per km² | Nearest, if random | On foot | On horseback |
|---|---|---|---|---|
| Whole island | 10 | about 158 m | 26 s | 11 s |
| Coast | 18 | about 118 m | 20 s | 8 s |
| Inland | 2 | about 354 m | 59 s | 25 s |

**Finding 1 (calculation).** The island-wide figure (26 s on foot) hides an inland half where the nearest activity averages about a minute away on foot, nearly three times the coast. If the inland half is meant to be quiet, say so in the beat chart; if not, it needs more than its 4.

**Finding 2 (calculation).** The main quest route has two inland gaps of 900 m: 150 s each on foot and 64 s on horseback, with one activity between them. A player on foot goes about two and a half minutes twice with nothing new. **Lever:** move two of the inland activities onto the route, one in each gap, which halves each gap to 450 m (75 s on foot); check they can be seen from the path.

**Finding 3 (judgement, to test).** All 40 activities are marked from the start. With every place on the map, players may travel from icon to icon. Try leaving the small rewards unmarked with cues in the world, as *Cyberpunk 2077* and *Ghost of Tsushima* did in different ways, and log the share found unmarked and time on the map screen.

## Sources (paraphrased, not quoted)

- Kimberley Wallace, "More Than Just Dots On A Map: The Challenges Behind Open-World Game Creation", Game Informer, May 20, 2021 ([article](https://www.gameinformer.com/2021/05/20/more-than-just-dots-on-a-map-the-challenges-behind-open-world-game-creation)). Read.
- Aleksander Adamkiewicz, "The importance of content-spacing and level-design in free-roam games.", Game Developer blog, June 3, 2012 ([post](https://gamedeveloper.com/design/the-importance-of-content-spacing-and-level-design-in-free-roam-games-)). Read.
- Bryant Francis, "Here's why Dying Light 2's open world is hypnotic to navigate", Game Developer, February 10, 2022 ([article](https://www.gamedeveloper.com/design/here-s-why-dying-light-2-s-open-world-is-hypnotic-to-navigate)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
