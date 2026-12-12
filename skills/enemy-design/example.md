# Worked example: the pump-house roster

Synthetic. Builds on the [pump-house fight](../encounter-design/example.md): same player toolkit (36 effective DPS, 125 effective HP, a dodge roll, cover) and the same enemy stats. All timings are design estimates; nothing here has been playtested.

## 1. Roster matrix

| Pressure | Grunt (ranged anchor) | Runner (flanker) | Medic (support) | Brute (elite) |
|---|---|---|---|---|
| Forces movement | — | yes, from side routes | — | yes, slam area |
| Punishes standing in the open | yes | — | — | — |
| Demands priority | — | — | yes, heals allies | — |
| Demands reading a tell | — | — | — | yes, slam |
| Punishes hiding in cover for long | **no** | partly, if they reach the player | — | partly |

**Gap:** nothing pushes a player out of cover while the grunts are alive. Grunts only peek and shoot, so the safe strategy in waves 1 and 3 is to stay behind one pump housing.

**Proposed change (for the team):** give grunts a grenade. Trigger: the player has stayed behind the same cover for 4 s. Tell: an audible fuse plus a voice line, 1.0 s before it explodes; the grenade lands where it can be seen from that cover. Counter: move to another cover. This adds the missing pressure without a new enemy. It changes the encounter's damage numbers only for players who do not move.

## 2. Behaviour sheets

**Runner (flanker)**

- **Senses and memory:** sees in a 120° arc to 25 m; hears gunfire anywhere in the room; keeps the player's last known position for 6 s, then searches.
- **States and signs:** idle (walks a route, no sound); alerted (stops, shouts); flanking (runs a side route out of the player's view, footsteps from that corridor); engaging (melee); searching (slower walk, calls to allies).
- **Designed mistakes:** commits to a side route once chosen, so a player who hears it can turn and meet it; loses the player after 6 s out of sight.
- **Banned failures:** running into geometry; flanking through a route the player is looking down.
- **Intent signals:** a line when it commits to a side ("going left") and when it loses the player.
- **Group rules:** no cap on runners attacking at once in wave 2 (the encounter's own decision). Runners space at least 2 m apart so a single area attack cannot hit all of them.
- **Difficulty levers:** memory time (6 s normal, 10 s hard), run speed. Not the shout before flanking.

**Brute (elite)**

- **Senses and memory:** sees in a 90° arc to 20 m; hears gunfire anywhere in the room; keeps the last known position for 4 s, then walks to it. A player who breaks line of sight can make it slam empty ground.
- **States and signs:** entering (slow walk through the gate, heavy footsteps); engaging (approaches, slams); searching (stops, turns its head, a low growl); staggered (after a weak-point hit, if added).
- **Designed mistakes:** the long recovery after a slam; slamming where the player was last seen.
- **Intent signal:** the slam tell itself, which is also the attack's warning.
- **Difficulty levers:** recovery time (1.5 s normal, 1.2 s hard) and damage. Not the 0.8 s tell.

## 3. Attack table

| Attack | Trigger | Tell | Active | Recovery | Damage | Counter | Punish window | Cycles to defeat |
|---|---|---|---|---|---|---|---|---|
| Brute slam | player within 3 m | raised arms, rising sound, 0.8 s | 0.2 s | 1.5 s | 30 | dodge sideways | about 2.0 s of fire per cycle (assumed) | about 5.6 |
| Grunt shot | player in sight | muzzle glint, 0.3 s | instant | 1.5 s between shots | 8 | cover | not needed | — |
| Grunt grenade (proposed) | player behind same cover 4 s | fuse sound and line, 1.0 s | blast | 6 s cooldown | 25 | change cover | — | — |

**Brute cycles.** The slam cycle is 0.8 + 0.2 + 1.5 = 2.5 s, matching the 2.5 s attack interval in the encounter. Assume the dodge costs about 0.5 s of firing per cycle (the dodge's duration is not yet specified, so this is a guess). Safe damage per cycle ≈ 2.0 s × 36 = 72, so 400 HP takes about 5.6 cycles, about 14 s. That is close to the encounter's 11.1 s time to kill, which assumed continuous fire, so the encounter numbers hold.

**Risk:** the brute has one attack, so by the third cycle the player has solved it and the remaining cycles are repetition. One option, for the team to weigh, is a weak point exposed only during recovery that takes double damage: about 3.2 cycles instead of 5.6 (recovery fire doubled: 1.5 s × 72 + 0.5 s × 36 = 126 per cycle), a shorter fight that still turns on reading the tell. It would change the encounter's wave 3 numbers, so `encounter-design` would need its pressure check rerun.

## 4. Observations for playtest

| Question | Observation |
|---|---|
| Do players read the runner's flank? | Did players turn toward the corridor after the shout, before the runner arrived? |
| Does the grenade move players or just hurt them? | Did players change cover during the fuse, or take the blast? |
| Is the brute repetitive? | What players say about the brute after the fight; how many cycles until their dodge timing stopped changing |
