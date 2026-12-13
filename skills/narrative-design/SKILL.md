---
name: narrative-design
description: "Fit story to play: state what the narrative is for, check where rules and fiction agree or contradict each other, choose how each story beat is delivered (told, enacted, embedded in space, evoked, emergent), pick a choice structure that the content budget can afford, and plan what the player must understand and when. Use when writing or reviewing a game's story, lore, characters or dialogue systems, when the story and the mechanics seem to pull apart, when players miss or misread the story, or before committing to branching."
---

# Narrative Design

Narrative design decides how a game's story is carried by what the player does, sees and chooses, not only by what they are told. This skill works at the level of structure and delivery; it does not write prose or dialogue. Branch state, flags and quest dead ends belong to `quest-design`. Design only.

## Inputs

- Pillars, audience, genre and session shape.
- The story as it stands: premise, the player's role, main beats, characters, and any lore.
- Core verbs and systems (from the GDD, `core-loop-analysis` or `mechanic-atomizer`).
- Budget: writing, voice, animation and localisation capacity, even roughly.

## Procedure

1. **State what the narrative is for** in this game: motivation, context for mechanics, character, theme, world, reward, or a frame for stories players make themselves. A game can want little story; say so rather than adding it.
2. **Fix the player's role.** Who the player is in the fiction, what the character knows that the player does not (and the reverse), and how much the player authors the character. For a character creator, see [character creators](character-creators.md).
3. **Check rules against fiction.** List what the story claims and what the rules make the player do. Where they contradict, note the effect and whether it is intended. Clint Hocking named a version of this conflict *ludonarrative dissonance* (2007); the term has since been broadened and disputed, so describe the specific conflict rather than using the label as a verdict. A deliberate contradiction can be the point.
4. **Choose a delivery channel for each important beat.** Told (cutscene, dialogue, text); enacted (the player performs it); embedded (placed in the space to be found and pieced together); evoked (borrowing what players already associate with a place or genre); emergent (arising from systems). The last four follow Henry Jenkins's "narrative architecture" essay. For each beat, ask whether the player could do or find it rather than watch it, and what that would cost. See [structures](structures.md). For staging scenes in a space and traces of play (the chain of clues, where players look, props that suggest actions, testing the reading), see [environmental storytelling](environmental-storytelling.md). For the conversation system itself (branching, hubs, what each choice varies, paraphrased options, timed choices and interruptions, repeated lines), see [dialogue](dialogue.md).
5. **Pick a choice structure** that serves the purpose and the budget: from linear, through branch-and-bottleneck or loop-and-grow, to state-driven pools of short scenes (storylets) or content selected by world state. Compare the authored content each needs before committing ([structures](structures.md), section 2). Then trace flags with `quest-design`. For romance and friendship with characters, see [romance and relationships](relationships.md). For moral choices, morality meters and reputation with groups, see [moral choices](moral-choices.md). If the text will be translated (whole sentences over joined fragments, variables and their grammar, who speaks to whom, space for longer text), see [writing for localization](localization.md).
6. **Plan understanding.** List what the player must know to act and to follow the main line, and where they learn it. Never put required understanding only in missable embedded content. Separate intended mystery (not knowing the answer) from confusion (not knowing what is going on).
7. **Pace beats against play.** Place narrative beats on the `level-beat-chart`; avoid taking control away at peak intensity, and use calm stretches for told content.
8. **Plan the check.** The cheapest test of a narrative is whether players can retell what happened and why, compared with the intended account (`playtest-plan-and-report`). Feelings about characters are reported experience and need asking, not inferring.

## Output

1. Narrative purpose, player role, and the knowledge gap between player and character.
2. Rules-versus-fiction table: `story claim | rule or behaviour | effect on the player | intended?`.
3. Beat table: `beat | must-know? | channel | alternative channel | cost`.
4. Choice structure with a content estimate.
5. Risks and the retell check.

Worked example: [example.md](example.md).

## Pitfalls

- Writing story the game does not need. Purpose first.
- Choices whose consequence the player never sees (see `quest-design`, step 5).
- Branching without counting the content: unmerged branches grow exponentially.
- Lore as the only route to understanding the main line.
- Taking control away just as the play is most intense.
- Treating the label "ludonarrative dissonance" as an argument. Name the conflict and its effect.

## Sources (paraphrased, not quoted)

- Henry Jenkins, "Game Design as Narrative Architecture", in Noah Wardrip-Fruin & Pat Harrigan (eds.), *First Person*, MIT Press, 2004 ([online text](https://web.mit.edu/~21fms/People/henry3/games&narrative.html)): designers as builders of narrative spaces; evoked, enacted, embedded and emergent narrative.
- Clint Hocking, "Ludonarrative Dissonance in Bioshock", Click Nothing blog, October 2007: conflict between what a game's rules and its story ask of the player. Reviewed through secondary accounts, including Pitt's games blog on how the term's meaning has shifted ([article](https://www.games.pitt.edu/ludonarrative-dissonance-what-it-meant-and-what-it-means/)), not the original post.
- Sam Kabo Ashwell, "Standard Patterns in Choice-Based Games", January 26, 2015 ([post](https://heterogenoustasks.wordpress.com/2015/01/26/standard-patterns-in-choice-based-games/)), reviewed through the IFWiki mirror: eight branching patterns and their costs.
- Emily Short, "Beyond Branching: Quality-Based, Salience-Based, and Waypoint Narrative Structures", April 12, 2016 ([post](https://emshort.blog/2016/04/12/beyond-branching-quality-based-and-salience-based-narrative-structures/)): state-driven alternatives to branching trees.

These are practitioner and scholarly frameworks for describing structure, not studies of what players prefer.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
