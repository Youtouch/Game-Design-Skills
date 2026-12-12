# Raids and large-group fights

How to check a fight built for an organised group (often 6 to 20 or more players): what each player must track, whether failure falls on one player or on everyone, how the damage check and the mechanics interact, and how difficulty tiers share one fight. Run the [pressure check](SKILL.md) for the group, and specify the boss's structure and phases with [bosses](../enemy-design/bosses.md). How fights scale with player count is in [co-op and pacing](coop-and-pacing.md); who depends on whom is `social-play-design`.

## What the sources support

All are developer accounts in interviews or a studio blog. None reports measured player outcomes.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Reid 2016 (Guild Wars 2 official blog; read) | Crystal Reid of ArenaNet's raid team on *Guild Wars 2* raids | a lethal attack paired a charge-up sound, a line of dialogue and a directional marker, so it was harsh but manageable once understood; an early version could kill without explanation and was rebuilt, because players must understand why they died; a role that kept a small team running away for the whole fight was replaced; a bomb handed out without warning meant one dropped bomb cost the whole group damage while waiting, and was redesigned; a boss that took damage only from one damage type was changed so it did not favour one kind of build | how often each change was needed in testing |
| Higham 2023 (GameSpot; read) | an interview with Masaki Nakagawa, lead battle content designer on *Final Fantasy XIV* | normal and harder (Savage) versions use the same bosses and are tuned together; design starts six months to a year before release, followed by about four to eight weeks of testing and tuning; hard fights favour mechanics that ask several decisions at once but leave time to think, so practice improves them; reaction-time mechanics are used sparingly because they frustrate players who don't pick them up quickly; proven mechanics are mixed with new ones; player feedback led to fewer phases where the boss can't be hit; one fight proved harder than planned because an attack hit harder than estimated, so groups spent a shared defensive ability on it every time and lost a later recovery ability | expected clear times; damage checks |
| Newman 2025 (PC Gamer; read) | an interview with Ion Hazzikostas, senior game director of *World of Warcraft*, with encounter designer Dylan Barker | combat add-ons had told players where to stand, so designers avoided mechanics add-ons could solve; without them the team can give a few more seconds to reach positions, make fewer players move, or lower the damage needed; mechanics sorted into movement, damage or healing checks, and reacting to changing situations; difficulty also raised by speed, pacing and lethality; the top skill ceiling should stay while average players do better as fights get easier to read; strong players are tested by how much of their potential damage they keep while handling mechanics | whether the changes achieve that |
| Reeves 2016 (Game Informer; read) | an interview with Gavin Irby, lead raid designer at Bungie, on *Destiny* raids | a six-player shooter raid is more chaotic than a larger MMO raid; groups push responsibility onto as few players as they can, so raids must force it to be shared; raids assume voice chat; player damage is harder to predict in a shooter; players carry at most one buff and one debuff, shown through the world rather than icons; first runs are meant to be bewildering; the team plays its raid every day and throws out designs that don't work | clear rates or times |

## Procedure

1. **Write the group and the tiers**: group size, roles (if any), voice chat assumed or not, and each difficulty tier. Decide what differs between tiers (damage, timing, extra mechanics) and tune them together.
2. **List each mechanic by who handles it**: one player, a few marked players, a role, or everyone. Sort each as movement, output (damage or healing), or decision, and note how long players have to read it and respond.
3. **Count each player's load per minute**: mechanics they personally resolve while keeping up damage or healing. Check that the most demanding job is not one the group can hand to one player for the whole fight, unless you want that.
4. **Decide who pays for a mistake**: the player who made it, nearby players, or the whole group (a wipe). Wipes from one player's error multiply: see the worked example.
5. **Check the output target** (step 5 of the skill): health over the time the boss can be hit, against the group's ideal output, after time lost to mechanics. Say what share of their ideal the group must keep.
6. **Plan how the fight teaches**: tells for each mechanic (sound, dialogue, markers, world changes), a clear reason for every death, and how much the first attempt is meant to confuse.
7. **Check what tools solve for players**: add-ons, guides, markers. Decide what you want players to work out and what you want them to execute.
8. **Plan testing and measurement**: internal play from early on, then attempts per clear, where groups wipe, and which mechanic killed them ([`telemetry-plan`](../telemetry-plan/SKILL.md), [`playtest-plan-and-report`](../playtest-plan-and-report/SKILL.md)).

## Worked example: *Hollow Choir*

Synthetic. *Hollow Choir* is an 8-player raid boss: 2 tanks, 2 healers, 4 damage dealers. It has 24 million health and enrages at 8:00. A 60-second intermission makes it untargetable, so it can be hit for 420 seconds. Ideal sustained output, in damage per second: damage dealers 12,000 each, tanks 3,000, healers 1,500, a group total of 57,000. Every 1:30 of the fight *Split Hymn* marks 3 players, who must each reach a different marked spot within 6 seconds or the whole group dies. The arena is 40 m across and players run 7 m/s.

**Finding 1 (calculation).** The group needs 24,000,000 / 420 ≈ 57,100 damage per second, slightly more than its ideal 57,000, so the boss cannot be beaten before enrage even with perfect play and no time lost to mechanics. Shorten the intermission or lower the health: at 21 million the group needs 50,000, about 88% of ideal, and that share is the real tuning choice.

**Finding 2 (calculation).** In the worst case, a marked player on the far side of the arena from the spot needs 40 / 7 ≈ 5.7 seconds to cross the arena, leaving about 0.3 seconds to notice the mark and choose a spot. That makes *Split Hymn* a reaction test, the kind Nakagawa says the *Final Fantasy XIV* team uses sparingly.

**Finding 3 (calculation).** *Split Hymn* is cast 5 times before enrage, marking 15 players in all. If each marked player gets it right 95% of the time, independently, a pull survives all 15 with probability 0.95^15 ≈ 46%; at 99% each, about 86%. So under half of otherwise perfect pulls survive this one mechanic at 95%.

**Finding 4 (judgement).** Lower the health, give 8 to 9 seconds with nearer spots, and make a missed spot kill or badly hurt only that player, so one mistake costs output rather than the attempt. Then see where groups wipe in testing.

## Sources (paraphrased, not quoted)

- Crystal Reid, "Encounter Design: Killing Players in Fun and Interesting Ways", Guild Wars 2 news, March 3, 2016 ([post](https://www.guildwars2.com/en/news/encounter-design-killing-players-in-fun-and-interesting-ways/)). Read.
- Michael Higham, "How Final Fantasy XIV's Toughest Battles Are Designed: A Deep Dive On Savage Raids", GameSpot, September 8, 2023 ([article](https://Gamespot.com/articles/how-final-fantasy-xivs-toughest-battles-are-designed-a-deep-dive-on-savage-raids/1100-6517559/)). Read.
- Heather Newman, "World of Warcraft director admits it's too hard without combat mods and explains how bosses will change in Midnight" (headline continues with a quote), PC Gamer, October 13, 2025 ([article](https://pcgamer.com/games/world-of-warcraft/world-of-warcraft-director-admits-its-too-hard-without-combat-mods-and-explains-how-bosses-will-change-in-midnight-were-not-looking-to-turn-all-our-raid-encounters-into-giant-puzzles-for-people-to-solve)). Read.
- Ben Reeves, "Raiders Of The Lost Art – Bungie's Thoughts On Raid Development", Game Informer, August 22, 2016 ([article](https://gameinformer.com/b/features/archive/2016/08/22/raiders-of-the-lost-art-destinys-developers-explains-their-raid-development-process.aspx)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
