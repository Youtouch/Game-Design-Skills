# Online play and latency

Reference for designing actions that players perform against each other over a network: what latency does to who sees what first, whose view decides a hit, how fighting games hide delay, and which design choices make the delay matter less. It extends step 2 of [game-feel](SKILL.md) to online play. It covers design decisions, not network engineering; attack frames are in [combat-timing.md](combat-timing.md), defences in [dodge-block-parry.md](dodge-block-parry.md), and maps in [multiplayer maps](../level-metrics-sheet/multiplayer-maps.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| deWet & Straily, Riot Games technology blog (undated) | *VALORANT*'s gameplay and project technical leads on their own game | A breakdown of why the player who moves round a corner sees the other player first (prediction, network trips, server and client buffering, frame times), with their example head start of about 141 ms; that playtesters noticed differences of 10 to 20 ms; the server rewinding to what the shooter saw, with a cap so very high-latency players cannot hit targets long after they reach cover; design levers that favour the player holding an angle (map angles, shoulders visible before the head, inaccuracy while moving, slowing on hit); letting players trade smoothness for lower delay | That these values suit other games; how the playtest observation was measured |
| Infil 2019, *Fightin' Words* (cross-posted on Ars Technica), parts 1, 3, 4 and 5 | A fighting-game writer's explanation of delay-based and rollback netcode, with named games | Delay-based play adds local input delay equal to the expected delay and can change it mid-match, which upsets players' timing; rollback applies local inputs at once, predicts the opponent's input by repeating it, and corrects mistakes by re-simulating, so the opponent's move can appear with its first frames skipped; rollback games often add a small fixed local delay (some let players choose 0 to 8 frames; *Killer Instinct* and *Injustice 2* fix 3); camera events and sounds need care, and rollback is far cheaper to build in early than to add later | Rollback for games with many players or physics; measured player outcomes |
| Grayson 2016, *Kotaku* | News report on *Overwatch*'s 20.8 Hz default server update rate, with quotes from lead engineer Tim Ford and measurements by a YouTube channel | That a game's server rate and its rule of favouring the shooter are visible to players and argued over; Ford's view that a faster rate helps but does not remove delay, and that players must lead projectile shots | The size of the effect in that game; the measurements are a third party's |

These are developer and writer explanations. None reports a controlled study of how latency choices change who wins.

## Procedure

1. **Write the delay budget.** At the target round-trip time (ping), list each part: the trips to and from the server, the server's update interval and how many updates it buffers, the client's buffering and frame time. Add up how late each player sees the other's action. Riot's breakdown is a usable template.
2. **Decide whose view wins, and its limit.** If the server checks hits against what the shooter saw, targets will sometimes be hit after they reach cover on their own screen. Work out how far a target can move in the longest delay the game accepts, and cap how far back the server will look. Players above the cap must lead their shots instead.
3. **Use design to offset what the network cannot.** List which side each delay favours (usually the player who moves first) and the design levers that push back: angles and entry points on maps, what of a character becomes visible first, accuracy while moving, slowing on hit (deWet & Straily). Check them against the map metrics.
4. **For head-to-head timing games, choose how delay is hidden.** Delay-based play keeps the picture correct but changes input timing when the connection changes; rollback keeps input timing fixed but sometimes shows the opponent's move late with its first frames skipped (Infil). Decide on a fixed local input delay, or a setting, and write its value in frames.
5. **Check each reactable action against the delay.** For every attack the other player is meant to react to, subtract the expected delay (or rollback depth) from its startup and telegraph: what remains is what the defender actually sees. Compare with the defensive windows (`dodge-block-parry`). Moves that must be reacted to online need telegraphs long enough after that subtraction.
6. **Decide what must never be predicted or rolled back.** Large camera events, deaths with long animations, sounds that would play twice or cut off, and objects destroyed then restored. Delay those until they are certain (Infil).
7. **Show players the connection.** Show delay and packet loss when they matter, warn before a bad connection hurts play, and decide which buffering settings players may change (deWet & Straily). Decide whether matchmaking limits ping (`ranking-and-matchmaking`).
8. **Test at the pings players will have.** Playtest with added delay at the target and at the worst accepted ping, per side of the map, one change at a time. After release, compare results by ping band and side (`telemetry-plan`). Do not claim a change removed an advantage without that comparison.

## Worked example: *Saltcrag*

Synthetic. A 5v5 online shooter with a melee lunge. Target round trip 60 ms (30 ms each way). Server updates 30 times a second and buffers 2 updates; clients buffer 50 ms. The server checks hits against what the shooter saw, looking back up to 200 ms. Characters run at 5.4 m/s. The lunge has 12 frames of startup at 60 frames per second (200 ms); the shield parry has a 6-frame window.

**1. The corner gives about 177 ms (calculation).** Using Riot's breakdown in simple form: 60 ms of travel + 2 × 33.3 ms of server buffering + 50 ms of client buffering ≈ 177 ms before the holder sees the peeker move. At 64 updates a second with the same 2-update buffer, server buffering drops to 31.25 ms and the total to about 141 ms, a cut of about 35 ms.

**2. Long looks back mean hits behind cover (calculation, then judgement).** A player at 180 ms can hit a target that has run 5.4 × 0.18 ≈ 0.97 m further on its own screen, almost a body width behind a wall's edge. A 120 ms cap limits that to about 0.65 m. Above it, players must lead. Choose the cap with the share of players above each ping in each region, and explain it in the game's netcode notes.

**3. The lunge cannot be parried on reaction online (calculation, then judgement).** The defender sees the lunge 30 + 31.25 + 30 + 50 ≈ 141 ms after it starts (at 64 updates a second), leaving 200 − 141 ≈ 59 ms, about 3.5 frames, of visible startup, less than the 6-frame parry window. Either lengthen the lunge's wind-up so enough of it is still visible after the delay, or make it a move players answer by reading the opponent's position, not by reaction, and say so in the tutorial.

**4. Test it, side by side (judgement).** Play the attacking and defending sides at 60 ms and at 120 ms added delay. Record round wins by side, and lunge parries attempted against parries landed, before and after each change, one change at a time.

## Sources (paraphrased, not quoted)

- Matt deWet & David Straily, "Peeking into VALORANT's Netcode", Riot Games technology blog, undated ([post](https://technology.riotgames.com/node/111)): the head-start breakdown, playtest sensitivity, rewinding with a cap, design levers and player-adjustable buffering. Developers' own account.
- Infil, "Netcode: Explaining how fighting games use delay-based and rollback netcode", *Fightin' Words*, October 16, 2019, also published on Ars Technica (parts [1](https://words.infil.net/w02-netcode.html), [3](https://words.infil.net/w02-netcode-p3.html), [4](https://words.infil.net/w02-netcode-p4.html), [5](https://words.infil.net/w02-netcode-p5.html); parts 2 and 6 not read): how each approach works, fixed and selectable local delay, skipped startup frames, and what to keep out of rollback. Writer's explanation.
- Nathan Grayson, "*Overwatch*'s Low Tick Rate Can Be A Problem", *Kotaku*, May 25, 2016 ([article](https://kotaku.com/overwatchs-low-tick-rate-can-be-a-problem-1778708854)): the default server rate, favouring the shooter, and Tim Ford's comments. News report.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
