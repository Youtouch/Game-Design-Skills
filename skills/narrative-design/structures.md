# Delivery channels and choice structures

Reference for steps 4 and 5 of [narrative-design](SKILL.md). Paraphrased from the sources listed there.

## 1. Delivery channels

| Channel | What it is | Good for | Costs and risks |
|---|---|---|---|
| Told | cutscene, dialogue, text, voice | precise information, character voice, tone | removes control; skippable, so cannot carry required understanding alone if skipped content is never repeated |
| Enacted | the player performs the event within the game's goals and obstacles; small local incidents count | beats the player should own; stakes | needs mechanics that can express the event; the player may perform it "wrong" |
| Embedded | story placed in the space for the player to find and piece together | history, mystery, optional depth | missable; needs readable cues (`feedback-and-readability`); players may assemble a different story |
| Evoked | the space borrows associations players already have (a genre, a known story, a kind of place) | fast setup with little content | depends on the audience sharing the associations; can feel derivative |
| Emergent | stories arise from systems and player activity | replayable, personal stories | the designer controls conditions, not outcomes; needs systems with legible state |

## 2. Choice structures

Branching patterns from Ashwell (2015). Patterns combine; few games use one alone.

| Pattern | Shape | Strength | Cost |
|---|---|---|---|
| Time cave | heavy branching, rarely rejoins, many endings | replay, open premises | most content unseen per play; grows exponentially |
| Gauntlet | mostly linear; side branches end, backtrack or rejoin quickly | cheapest; most content seen | can feel constrained |
| Branch and bottleneck | branches rejoin at shared events | character growth with manageable plot | needs state tracking; effects need room to show |
| Quest | modular clusters rejoining to a few endings | exploration of a consistent world | large minimum size; can feel episodic |
| Open map | reversible movement between places | leisurely exploration | slow pacing; much state tracking |
| Sorting hat | early branching assigns one of a few mostly linear tracks | strong early influence | several games' worth of content |
| Floating modules | encounters unlocked by state or chance, no main thread | flexible worlds | hard to keep coherent; few assumptions about the past |
| Loop and grow | a repeating thread; state opens and closes options each pass | momentum with a stable world | repetition needs a reason in the fiction |

State-driven structures (Short, 2016):

- **Quality-based (storylets):** short scenes unlocked by numeric qualities (items, skills, relationships). Content can be added in modules and played in many orders; large pools can overwhelm players, and progression needs bookkeeping.
- **Salience-based:** the system picks the content that best fits the current world state, without a player choice, starting from general defaults and adding specific variants. Cheap to extend; nothing guarantees a dramatic shape, and scores are tuned by trial.
- **Waypoint:** conversation topics as nodes that characters steer toward, with lines on the transitions. Content added makes it more responsive; characters, not the player, drive much of the progress.

## 3. Counting content before committing

For k choice points with b options each:

- **No rejoining (time cave):** scenes after the opening = b + b² + … + b^k, and b^k endings.
- **Rejoining after every choice (branch and bottleneck):** k·b branch scenes plus k + 1 shared scenes.

Check the count against the writing budget, and remember that each scene a player never sees still had to be written and, where relevant, voiced and localised.
