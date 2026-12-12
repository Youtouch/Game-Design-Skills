# Worked example: a harpoon hero for *Kilnyard*

Synthetic game and numbers. *Kilnyard* is a 3v3 arena brawler with 4-minute rounds. Every hero has 200 HP, runs at 5 m/s and has a 4 m dash on an 8 s cooldown. Picks are locked for the round.

**Request.** "Here's Anchor, our fifth hero. Is the kit ready for a first playtest?"

## Roster

| Kit | Job | How it wins | Intended weakness |
|---|---|---|---|
| Bulwark | frontline | shields an ally within 6 m: absorbs 150 damage for 3 s, 12 s cooldown | low damage |
| Ember | ranged damage | 40 damage per second at up to 12 m | dies quickly when reached |
| Mender | support | heals one ally within 8 m for 25 HP per second | no escape beyond the dash |
| Viper | dive | leaps 6 m onto a target for 80 damage, 9 s cooldown | weak after the leap is spent |

## 1. Identity (as proposed)

- **Fantasy:** a whaler with a harpoon.
- **Job:** catch.
- **How it wins:** pulls one enemy into his team.
- **Should lose when:** his harpoon misses, since he has no movement beyond the shared dash.

## 2. Abilities

| Ability | Effect | Cooldown | Range | Tell and time to effect | Enables | Answered by |
|---|---|---|---|---|---|---|
| Harpoon | 30 damage; pulls the target 6 m toward Anchor; stuns 1.0 s | 10 s | 14 m | arm draws back with a creak, 0.25 s; projectile 20 m/s, so 0.55 s at 6 m and 0.95 s at 14 m | the catch | dash or step aside before the hit; nothing from the target after it |
| Brace | takes 40% less damage for 3 s | 14 s | self | instant, visible glow | surviving a dive | waiting it out |
| Undertow | slows enemies within 4 m by 30% for 2 s | 8 s | 4 m around Anchor | instant, water ring | keeping a target close | staying out of 4 m |
| Hook | 20 damage per second | — | 3 m | — | melee pressure | range |

## 3–5. Findings

**1. Once the harpoon lands, the target has no answer of its own (calculation).** During the 1.0 s stun, Anchor's harpoon (30), a Viper leap (80) and one second of Ember fire (40) deal 150 of the target's 200 HP. The target can do nothing in that second; only an ally can help. Bulwark's shield (150) covers all of it if Bulwark is within 6 m and reacts inside the second; Mender's healing restores 25 of it. So the counterplay is entirely before the hit: 0.55 s at 6 m, 0.95 s at full range, and only while the target's dash is ready (8 s cooldown against the harpoon's 10 s). Some decisiveness suits a catch hero; a whole second without a response, next to the roster's strongest burst, is a choice to make on purpose. Rival view: the team might value exactly this, and a playtest could show targets dodging often enough. Levers:

| Lever | Keeps | Cost |
|---|---|---|
| A. Pull without a stun: the target can dash as soon as it lands | the catch itself; position still changes | Anchor's team must follow up fast; may feel weak against heroes with ready dashes |
| B. Stun 1.0 → 0.5 s | the burst window, shorter | damage inside the window falls only to about 30 + 80 + 20 = 130 if Viper lands within it, so it may not change much |
| C. Minimum range 6 m | the long-range dodge window | Anchor has no catch up close, which may suit "pulls into his team" |

Prototype A first: it removes the no-response second while keeping the job, and B's arithmetic suggests it would change little.

**2. Anchor and Viper share a job but not a method (rule trace).** Both catch an isolated enemy. Viper goes to the target and fights where it is; Anchor brings the target to his team. Keep that difference written into both identities, so later tuning does not turn Anchor into a ranged Viper.

**3. The intended weakness is not in the rules (rule trace).** The identity says Anchor should lose when the harpoon misses. After a miss he still has Brace and Undertow ready, so a Viper diving him meets 40% damage reduction and a slow. Lever: Brace becomes available only for 4 s after a harpoon hit. A miss then leaves him with the dash and Undertow alone, which is the losing situation the identity describes. Cost: one rule to learn.

## 6–7. Roster place, floor and ceiling

Anchor is the roster's only skillshot disable. Floor: Brace and Undertow are easy to use well on day one. Ceiling: leading a 20 m/s projectile and choosing whom to pull. Roster mix after Anchor: two high-ceiling kits (Viper, Anchor) and three lower ones.

## 8. First playtest plan

Run lever A against the current kit. Record harpoon throws and hits, whether the target's dash was ready, deaths within 2 s of a hit, and Brace use after misses. Keep expert and newer testers' ratings apart; a skillshot disable may look unfair to newer players and average to experts, or the reverse. Round win rate alone will not show which finding matters.
