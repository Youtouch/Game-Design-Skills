# New game plus and repeat playthroughs

Reference for games with an ending that let the player start again after finishing, keeping some of what they earned (new game plus, NG+): whether to offer it, what carries over and what resets, how the challenge is rescaled, what the second run shows that the first did not, how the story treats the restart, content held back for later runs, endless cycles, and the cost of building and testing it. It extends steps 6 and 7 of [progression-curve](SKILL.md). Games built from short runs that reset by design are in [run-based games](run-based.md); content seen only on some routes is in `narrative-design` ([structures](../narrative-design/structures.md)); achievements that ask for a second run are in [achievements](achievements.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Nelson 2019, *PC Gamer* | A feature with comments from the developers of five games | NG+ as part of the design, though most players may never see it; *Omensight*: scripting layered over repeated visits to the same spaces was very complicated, and difficulty tuning is more than numbers because wave timings, hit counts and heal rates interact; *State of Decay 2*: surviving characters carried into a new run, with generated characters and missions, which made specific scripted moments harder to build; *Lucah: Born of a Dream*: the player's skill carried across two runs and tied into the story; *Heaven's Vault*: the knowledge and translation systems make second-run puzzles feel new and more specific; *The Messenger*: one extra item locked in at the start of each cycle, shortening the second half, with enemies far deadlier by around the fourteenth cycle and the mode turning into a test of how far the player gets | How many players used any of these modes |
| Mazanko 2021, *TheGamer* | Report of Dinga Bakaba's Game Informer interview on *Deathloop* | Leaving NG+ out because replay is built into the structure (every weapon and ability unlocked in one run, only some carried at once); not wanting players who finish to feel they are repeating what they just did, or that the loop never ended | Whether a later mode was added |
| Daniels 2026, *GamingBolt* | Report of Todd Howard's GamesRadar interview on *Starfield* | NG+ written into the story as a question to the player about leaving a world behind; losing items and relationships meant to carry weight; a later update letting players bring up to 50 items | How players chose |
| Wood 2022, *GamesRadar* | Report with producer Yasuhiro Kitao on *Elden Ring* | Gear and spells kept, items tied to progression reset; enemies stronger on each repeat; branching near the end, so 100% in one run is, in Kitao's word, technically impossible | Scaling figures |
| Ramsey 2022, *Push Square* | Report of a 4Gamer interview with director Hiroshi Takai on *Final Fantasy XVI* | Abilities, equipment and the hero's level carried over, with enemy levels adjusted to match | Tuning detail |
| Richardson 2023, *MP1st* | A writer's opinion piece with no developer quotes | NG+ costing engineering and testing time, such as checking for exploits when a fully upgraded character revisits early areas; content locked behind a second run (*Armored Core VI*) and a platinum trophy that needs NG+ (*Miles Morales*) drawing criticism; several games adding NG+ after launch | The writer's claims about why studios choose, or how many players use NG+ |

These are reports of developer interviews and one opinion piece. None measures how many players start or finish a second run.

## Procedure

1. **Decide whether the game needs it.** Write what a second run would give that the first did not. If the structure already asks players to replay and choose (Bakaba, in Mazanko), or a restart would feel like repeating what they just did, leave it out. Treat it as part of the design if it is in (Nelson), and budget for it, or plan it after launch (Richardson's examples).
2. **List what carries over and what resets.** For each kind of progress (level, gear, abilities, currency, key items, companions, knowledge, story choices), choose carry, reset or partial. Key items that gate progress usually reset (*Elden Ring*, in Wood). Name the reason for each loss; *Starfield* makes the losses the point (Howard, in Daniels). A partial carry can be a choice the player makes, such as one item locked in per cycle (*The Messenger*, in Nelson) or a capped number of items (Daniels).
3. **Rescale the challenge to the carried power.** Compare the player's power at the start of NG+ with what each area was tuned for. Raise enemies per cycle (*Elden Ring*) or match enemy level to the player's (*Final Fantasy XVI*, in Ramsey). Tune timings, hit counts and healing together, not only stats (Spearhead, in Nelson).
4. **Give the second run something new.** Changed context in the same spaces, systems that make familiar puzzles more specific, branches a single run cannot all reach, or the player's own knowledge used by the story (Nelson; Kitao, in Wood). Tell the player what is new, so the run does not read as a repeat.
5. **Decide how the story treats the restart.** Ignore it, explain it, or make it a choice with a cost (Howard, in Daniels; *Lucah*, in Nelson).
6. **Be careful with content held back for later runs.** Strong items or trophies that need a second run push players who do not want one; Richardson reports criticism of both. Prefer extras that reward a second run over requirements.
7. **Decide what happens after many cycles.** Either cap the cycles or turn them into a challenge of how far the player gets, with rising difficulty and a record to beat (*The Messenger*, in Nelson).
8. **Test it as its own mode.** Run every early area, scripted sequence and puzzle with a fully carried character and log what breaks or becomes trivial (Richardson). Scripting over repeated spaces costs more than expected (Spearhead, in Nelson). Log in `telemetry-plan` how many finishers start NG+ and how far they get.

## Worked example: *Halcyon Reach*

Synthetic. A 30-hour action role-playing game. Areas are tuned from level 1 to level 60, and players finish at about level 60. Player damage grows 5% per level. The draft NG+ keeps level, gear and abilities and multiplies all enemy health and damage by 1.5, compounding each cycle. Forty percent of the content sits in three mutually exclusive branches of equal size near the end. Twelve scripted sequences in the first five areas assume the player cannot yet double jump; the double jump carries over.

**Finding 1 (calculation, then judgement).** At level 60 the player deals 1.05⁵⁹ ≈ 17.8 times level-1 damage. An opening enemy that took 12 hits now takes 12 × 1.5 ÷ 17.8 ≈ 1 hit, while a final-area enemy takes 12 × 1.5 = 18 hits. A flat multiplier leaves the first half trivial and the end slower. Match enemy level to the player's (*Final Fantasy XVI*, in Ramsey), then apply the cycle multiplier on top.

**Finding 2 (calculation).** Compounding 1.5 a cycle gives 1.5, 2.25, 3.4 and 5.1 times the base by the fourth NG+ cycle. Decide under step 7 whether to cap it or turn it into a record of how far players get.

**Finding 3 (calculation, then judgement).** The main path is 60% of the content and each branch about 13.3%. One run shows 73%, a second run on a new branch 87%, and a third is needed for all of it. Let NG+ open by choosing the branch, and mark which branches are unseen (step 4).

**Finding 4 (judgement).** The carried double jump meets 12 sequences built without it. Test each with a fully carried character and either gate it, accept the shortcut, or add a reason for the double jump to matter there (step 8).

## Sources (paraphrased, not quoted)

- Xalavier Nelson Jr., "In praise of games that get New Game Plus right", *PC Gamer*, June 27, 2019 ([article](https://www.pcgamer.com/uk/in-praise-of-games-that-get-new-game-plus-right)).
- Vlad Mazanko, "Arkane Explained Why Deathloop Doesn't Have A New Game Plus Mode", *TheGamer*, April 7, 2021 ([article](https://www.thegamer.com/arkane-explain-deathloop-new-game-plus/)).
- Joelle Daniels, "Starfield's Unity Ending, New Game+ Was a 'Weird, Deep Question' Todd Howard Wanted to Ask Players", *GamingBolt*, April 13, 2026 ([article](https://gamingbolt.com/?p=641520)).
- Austin Wood, "Elden Ring new game plus works just like FromSoftware's previous games", *GamesRadar*, January 24, 2022 ([article](https://gamesradar.com/elden-ring-new-game-plus-works-just-like-fromsoftwares-previous-games)).
- Robert Ramsey, "Final Fantasy 16 Has a Full New Game+ Mode, Story and Hardcore Difficulty Settings", *Push Square*, November 5, 2022 ([article](https://pushsquare.com/news/2022/11/final-fantasy-16-has-a-full-new-gameplus-mode-story-and-hardcore-difficulty-settings)).
- Josh Richardson, "Why Do Some Games Release Without New Game Plus?", *MP1st*, November 19, 2023 ([article](https://mp1st.com/features/why-do-some-games-release-without-new-game-plus)).

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
