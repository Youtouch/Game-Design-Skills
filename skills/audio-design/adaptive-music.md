# Adaptive music

For music that changes with play: combat and calm, progress through a level, bosses, rewards. This reference expands [audio-design](SKILL.md) step 5 (tie music to state). The functions, mix priority and the check with sound off still apply there; the change in music is information, so a change with nothing behind it is a false signal.

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Phillips 2021, three articles from the GDC 2021 talk "From Spyder to Sackboy" (Game Developer; read) | composer Winifred Phillips on Phillips' own scores for *Spyder* and *Sackboy: A Big Adventure* | horizontal resequencing builds a piece from segments the game can reorder, with markers on each beat, at the start of each bar or at other workable points; transitions can be overt or hidden and both can work (song sections heard as sections in one *Sackboy* track; a boss fight's three segments of rising drama joined seamlessly; *Spyder* stealth music that ebbs, flows and falls silent, with over thirty segments per level in random order for variety rather than progress); vertical layering plays instrument layers in sync and changes which sound, tied to progress, location or intensity; no single method is best in every context; a hybrid used seven segments for progress through one level, a choir layer brought in and out for variety, and a six-note success melody on its own layer, played on each objective pickup over any segment and used across the whole game, which Phillips credits with making it memorable; segments fragment a composition, layers do not | measured effects on players |
| Thwaites on *Sackboy: A Big Adventure* (Audiokinetic blog, undated; read) | Joe Thwaites, principal composer and music producer at Sony Interactive Entertainment | consider what the techniques must do for the story and the player before choosing them; the team matched resequencing to momentum, mood shifts and seamless moves to new music, layering (usually drums, bass, lead, accompaniment and vocals, split track by track) to variation and building or releasing tension, stingers to reward and supporting mechanics, and runtime filters and effects to placing the music in the world and reacting to game states | rules for transitions |
| Parkinson 2020 on *Hades* (Gameplay; read) | interview with Supergiant composer Darren Korb | about two and a half hours of music; each area has a short playlist (four tracks in the first area, three in each of the next two); pieces are written as whole songs, then broken into sections and stems; in combat all stems or at least drums and bass play, and the drums drop out when combat ends; outside combat some stems are picked at random, which can leave a quiet stretch; after a couple of rooms the piece can move on at markers placed at bar starts; a mini-boss or boss moves it to a full section with every stem, and an ending tag plays when the fight ends; FMOD Studio runs the logic | how players heard it |

## Procedure

1. **Say what the music must do at each moment**: show progress, build or release tension, add variety, reward, or place the player in the world. Pick the technique from that job, not the other way round (Thwaites).
2. **Write the state map.** List the game states that change the music (exploring, combat, combat ending, boss, objective taken, death) and what each change sounds like. In *Hades* combat brings in drums and bass, the end of combat drops the drums, a boss brings every stem, and the end of the fight gets an ending tag.
3. **Choose the structure per cue**: segments in an order the game controls for progress and structure, layers in sync for intensity, variety and moment-to-moment feedback, or both (Phillips). Decide whether each transition should be heard or hidden before writing.
4. **Set switch points and their delay.** Changes wait for a beat, a bar or a marked point. One bar of 4/4 lasts 4 × 60 / BPM seconds, so work out the worst delay between a state change and the music answering it, and keep exits from combat short so the music does not keep saying "danger" after the danger has gone.
5. **Budget minutes against play time.** Divide expected time in an area by the music written for it to see how often each piece repeats. Shuffled segments, randomly chosen stems and short area playlists stretch the same material (*Spyder*; *Hades*).
6. **Use stingers for rewards and key events**, keep each one the same across the game so repetition makes it familiar, and make it fit harmonically over anything it may land on (Phillips on *Sackboy*).
7. **Write whole, then cut.** Compose each piece as a complete song, then split it into sections and stems (Korb), checking that every layer works with every segment it can meet.
8. **Test the signal.** Log state changes and music changes together and look for false signals (combat music with no threat) and late ones; check repetition over a long session; and check that no cue only the music carries is lost with music off (step 6 of the skill).

## Worked example: *Briarwatch*

Synthetic. *Briarwatch* is an action game. Its combat music is in 4/4 at 140 BPM and changes only at the start of a four-bar phrase. A typical fight lasts 25 s. Each area has three 3-minute exploration tracks, and players spend about 45 minutes per area. Picking up a key plays no music cue.

**Finding 1 (calculation).** One bar lasts 4 × 60 / 140 ≈ 1.71 s, so a four-bar phrase lasts about 6.9 s. After the last enemy falls, combat music can carry on for up to 6.9 s, more than a quarter of a typical fight, telling players that danger remains. Let the combat exit switch at the next bar, within about 1.7 s, with a short ending tag (step 4).

**Finding 2 (calculation).** 45 minutes over 9 minutes of exploration music means each track plays about five times per area. Either write more, shuffle segments, or let layers come and go at random so repeats sound different (step 5).

**Finding 3 (judgement).** A key is an objective, so it could get a short stinger used for every key in the game, written to sit over any exploration track (step 6).

**Finding 4 (judgement).** In playtests, log fight end times against music end times, ask whether players ever thought a fight was still on, and ask after 45 minutes in an area whether the music felt repetitive.

## Sources (paraphrased, not quoted)

- Winifred Phillips, "Horizontal Resequencing and Dynamic Transitions for Game Music Composers (From Spyder to Sackboy: GDC 2021)", Game Developer, September 15, 2021 ([article](https://www.gamedeveloper.com/audio/horizontal-resequencing-and-dynamic-transitions-for-game-music-composers-from-spyder-to-sackboy-gdc-2021-)). Read.
- Winifred Phillips, "Pure vertical layering for game music composers (From Spyder to Sackboy: GDC 2021)", Game Developer, October 20, 2021 ([article](https://www.gamedeveloper.com/game-platforms/pure-vertical-layering-for-game-music-composers-from-spyder-to-sackboy-gdc-2021-)). Read.
- Winifred Phillips, "Hybrid horizontal-vertical structure for game music composers (From Spyder to Sackboy: GDC 2021)", Game Developer, November 18, 2021 ([article](https://www.gamedeveloper.com/game-platforms/hybrid-horizontal-vertical-structure-for-game-music-composers-from-spyder-to-sackboy-gdc-2021-)). Read.
- Joe Thwaites, "How to Use Interactive Music to Score Gameplay", Audiokinetic blog, undated ([post](https://www.audiokinetic.com/en/blog/how-to-use-interactive-music-to-score-gameplay/)). Read.
- James Parkinson, "The Sound of Hades", Gameplay, December 24, 2020 ([article](https://gameplay.co/hades-game-music-sound-design-darren-korb-supergiant-games/)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
