---
name: audio-design
description: Design or review game audio as information and experience - what each sound tells the player and how urgently, whether it can be identified and located by ear, what happens when many sounds play at once (mix priority by importance rather than loudness), how variation affects learning, and how music, ambience and voice follow game state. Use when specifying a feature's sounds, when players miss audio cues in busy moments, when the mix is cluttered, or when the game should be playable by sound. Single-event cue choices are feedback-and-readability.
---

# Audio Design

Sound tells players what happened, what is coming and where, often before or without sight. This skill specifies audio at the level of the whole soundscape: function, identity, position, priority and state. `feedback-and-readability` picks the cue for each event; this skill makes those cues work together. Design only: no middleware setup or asset lists.

## Inputs

- The event list with its signs and feedback (`feedback-and-readability`), and the threats or opponents (`enemy-design`).
- Moments of highest load: the busiest fights, the tightest timing.
- Platforms and listening setups (TV speakers, headphones, phone speakers, muted play).

## Procedure

1. **Give each sound a function.** Jørgensen's analysis of multiplayer play separates sounds that answer the player's action (confirm or reject) from sounds that demand attention (warnings, notifications), and adds orientation (where, how far, when) and identification (who, what changed). Mark each sound with its function and urgency. A sound with no function is ambience; decide if it earns its place.
2. **Make important sounds identifiable.** Each threat, character or state change needs a sound players can tell apart from the others by ear, including friend from foe. Blizzard's audio team on *Overwatch* report deliberately cutting variations so players learn sounds faster; treat that as a practitioner's account, and weigh it against repetition fatigue for frequent, unimportant sounds.
3. **Make position readable** where the player needs to know where: direction, distance, and whether something is behind a wall. Note which sounds must stay positional and which can be non-positional (interface and music).
4. **Set mix priority by importance.** List what can play together at the busiest moment. Decide what wins: the *Overwatch* team describe ranking enemies by whether they are looking at or shooting the player and how close they are, then raising those sounds and lowering the rest, instead of letting the loudest sound win. Write a rule for your game: which sounds are always audible, which duck, which drop.
5. **Tie music, ambience and voice to state.** Which game states change the music or ambience, and is the change itself information (combat starts, a timer is running out)? For adaptive music (segments, layers, stingers, combat entry and exit, repetition against play time): [adaptive-music.md](adaptive-music.md). Voice lines and barks: which carry information, how often they may repeat, and which never play (taunts, for example).
6. **Check without sound and with only sound.** Without sound: every critical cue needs a non-audio equivalent (`accessibility-review`). With sound alone: can a player identify and locate each critical event? Run both as observation tasks (`playtest-plan-and-report`).

## Output

1. Sound table: `sound | event | function | urgency | identifiable from | positional? | priority group | visual equivalent`.
2. Mix rules for the busiest moment: always audible, ducked, dropped.
3. State map for music, ambience and voice.

Worked example: [example.md](example.md).

## Pitfalls

- Letting loudness decide what is heard in a busy moment.
- Many random variations on a sound players must learn.
- A critical cue that is sound-only, or sound that is decoration only.
- Two important sounds that are only different in a detail lost on small speakers.
- Music changes that signal nothing or signal falsely (combat music with no threat).

## Sources (paraphrased, not quoted)

- Kristine Jørgensen, "Audio and Gameplay: An Analysis of PvP Battlegrounds in *World of Warcraft*", *Game Studies* 8(2), 2008 ([article](https://gamestudies.org/0802/articles/jorgensen)): functions of game audio (reactive and proactive usability, urgency, orientation, identification) and sound that serves usability while belonging to the fiction; a qualitative analysis of recorded play by four players.
- Steven Messner, "How Overwatch uses sound to pinpoint threats you can't see", PC Gamer, March 21, 2016 ([article](https://www.pcgamer.com/how-overwatch-uses-sound-to-pinpoint-threats-you-cant-see/)): report of Scott Lawlor and Tomas Neumann's account of an importance-based mix, distinct footsteps per character and friend-or-foe voice design.
- Audiokinetic, "Overwatch: Game Audio Using Wwise (part 2/2)" ([blog](https://www.audiokinetic.com/en/blog/overwatch-game-audio-using-wwise-part-2/)): the same team on occlusion and distance cues and on reducing variation so sounds are learned faster. Both are practitioner accounts, not studies.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
