# Co-op puzzles

Reference for puzzles that two or more players solve together, especially when each holds information or controls the other lacks: one player sees the state and another holds the rules, players separated in space, or puzzles that need both to act. It extends step 1 (rules as players understand them) and step 5 (key inference) of [puzzle design](SKILL.md) to information split between people. Co-op combat pacing is in [co-op encounters](../encounter-design/coop-and-pacing.md); party games for mixed groups are in [party games](../social-play-design/party-games.md).

## What the sources support

Developer talks and interviews; none reports measured player outcomes beyond what the teams saw in testing.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Wawro 2016 (Game Developer; read) | a report of Ben Kane's GDC talk on *Keep Talking and Nobody Explodes* (Steel Crate Games) | both sides need distinct information to trade; the game is about communication more than bombs; rules must be unambiguous, because guessing feels unfair when wrong and hollow when right; examples found by watching players (a capital O read as zero, "the second wire" without a direction), which no group reported; simple, deliberate inputs so the decisions are the hard part; a hidden pacing system that adds surprises for players doing well, aiming for close finishes without a spiral of failure; failure the team can see as its own; learning by listening to players talk | timer values (none given) |
| Graft 2016 (Game Developer; read) | Kane, Brian Fetter and Allen Pestaluky | the idea came from watching spectators of a VR player who had a different view; one defuser and one or more experts with the manual | outcomes beyond the team's observations |
| Couture 2018 (Game Developer; read) | Lucia De Visser and Benjamin Van Hemert of Total Mayhem Games on *We Were Here* | puzzles where players can only describe what they see, by voice; distinct roles; testing with real escape rooms and walkie-talkies before code; the hardest problem was keeping both players busy and under pressure, since one sometimes had less to do | a general solution to idle players |
| Xbox Wire 2023 (read; posted by jsherwood, role not shown on the page) | the *We Were Here Forever* team | every puzzle should depend on communication, and ones that do not are cut; one player holding a "dictionary" while the other acts; when players are stuck, the cause should be their cooperation, not an unclear puzzle; prototypes from cardboard to engine, and puzzles rarely surviving unchanged | how difficulty was measured |
| Francis 2010 (PC Gamer; read) | Josh Weier, project lead, and Erik Wolpaw, writer, on *Portal 2* co-op | each co-op puzzle needs both players' portals; one player guiding while the other acts; players kept together most of the time, split only briefly; timed puzzles more fun with a partner than alone; death with no penalty and quick respawn, so mistakes stay funny | which puzzles worked best |

## Procedure

1. **Write who knows what.** For each puzzle, list every fact needed to solve it and which player can perceive it: the state, the rules, the inputs. A puzzle where one player holds every deciding fact makes the other a pair of hands.
2. **Make both sides trade.** Check that each player holds something the other needs, across the puzzle or across a run of puzzles. Count which player decides each puzzle; a long run where the same player decides leaves the other idle (Van Hemert's balance problem).
3. **Remove ambiguity in what players must describe.** List every symbol, word and instruction that crosses between players and look for pairs that can be described the same way, and instructions without a reference point ("second" from which end). Expect players not to report these; watch for them (*Keep Talking*).
4. **Keep inputs simple.** Failure should come from the decision or the communication, not from a precise input one player could not perform. Widen timing windows that test execution.
5. **Set time pressure from the talk, not the action.** Estimate how long describing and looking up take, add room for one misunderstanding, and set limits from that. Consider surprises for teams doing well rather than harder limits for those struggling.
6. **Decide how long players are apart.** Separation makes describing necessary; *Portal 2* kept it brief, *We Were Here* built on it. Say which you intend and where players meet again.
7. **Make failure cheap and readable.** Quick resets that keep what players learned, and failure the team can trace to what they said (*Portal 2*'s penalty-free deaths; Kane's point on failure players own).
8. **Prototype with people talking.** Paper, cardboard or a real room with walkie-talkies before code; record the conversation, not just the result, and look for where descriptions broke down (see step 9 of the parent skill).

## Worked example: *Lighthouse for Two*

Synthetic. Two players; the Keeper is in the lamp room and sees a dial of six symbols; the Archivist is below with a four-page rule book. Each puzzle has a 90-second limit. No numbers here were measured.

**Proposal.** Five puzzles. In four, the Archivist reads the rule and tells the Keeper what to set; in one, the Keeper reads a sequence the Archivist must enter. Two dial symbols are a spiral and a coiled rope. One rule says "pull the second lever". The final lever must be pulled within 0.2 s of a light flash. A failed puzzle resets the dial and the book page.

**Finding 1 (calculation).** The Archivist decides 4 of 5 puzzles; the Keeper mostly turns the dial. Move one rule set to the lamp room, so each side decides at least two puzzles and puzzle 3 needs facts from both.

**Finding 2 (judgement).** "Spiral" and "coiled rope" are likely to be described alike, and "the second lever" has no reference point. Redraw one symbol and number the levers from the window.

**Finding 3 (judgement).** The 0.2 s lever pull tests the Keeper's timing, not the pair's communication. Widen it or remove the timing.

**Finding 4 (calculation, then judgement).** Estimate for one puzzle: describing four symbols at about 10 s each, 40 s, plus about 30 s to find and read the rule, 70 s, leaving 20 s of the 90. One misdescribed symbol, about 10 s to describe again plus 10 s to act on it, uses that margin. Decide whether the 90-second limit should allow one mistake; if so, raise it, and test the estimate with a paper version.

**Finding 5 (judgement).** Resetting the dial and the page on failure throws away what the pair worked out. Keep the dial position and the open page; reset only the lamp.

## Sources (paraphrased, not quoted)

- Alex Wawro, "Finding the fun in bomb defusal with Keep Talking and Nobody Explodes", Game Developer, March 14, 2016 ([article](https://gamedeveloper.com/design/finding-the-fun-in-bomb-defusal-with-i-keep-talking-and-nobody-explodes-i-)). Read.
- Kris Graft, "Road to the IGF: Steel Crate Games' Keep Talking and Nobody Explodes", Game Developer, January 29, 2016 ([article](https://gamedeveloper.com/design/road-to-the-igf-steel-crate-games-i-keep-talking-and-nobody-explodes-i-)). Read.
- Joel Couture, "Road to the IGF: Total Mayhem Games' We Were Here", Game Developer, February 5, 2018 ([article](https://www.gamedeveloper.com/game-platforms/road-to-the-igf-total-mayhem-games-i-we-were-here-i-)). Read.
- "Co-op Puzzle Design for We Were Here Forever", Xbox Wire, January 31, 2023 ([post](https://news.xbox.com/en-us/?p=190237)). Read; posted by jsherwood, role not shown.
- Tom Francis, "Interview: Valve on their insane Portal 2 ideas", PC Gamer, September 10, 2010 ([article](https://www.pcgamer.com/interview-valve-on-their-insane-portal-2-ideas)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
