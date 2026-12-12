# Adapting difficulty to the player

The matrix sets difficulty by design. This file covers the choices for letting difficulty change per player: who changes it, when, which parameters, and what the evidence says. Access needs are covered in `accessibility-review`; this file is about challenge level.

## 1. Five ways to adapt

| Way | Who decides | When | Example |
|---|---|---|---|
| Fixed mode | player | before play | easy, normal, hard chosen at start |
| Player-set assists | player | any time | a slider for lifetime, an invincibility toggle |
| Offered assists | game offers, player accepts | after a signal of struggle | "turn on slower wilt?" after repeated failures |
| Embedded choice | player, through play | in play | an optional harder route, a booster the player can pick up or skip |
| Automatic adjustment | game | in play | parameters change with performance, disclosed or hidden |

## 2. Questions to settle

1. **Is the parameter part of the challenge the pillars promise?** If it is, changing it silently changes what the game is for that player. Prefer ways where the player decides.
2. **What signal triggers a change, and how noisy is it?** A few failures can come from bad luck or a misread cue; adjusting execution parameters for a perception problem fixes the wrong thing (see the Demands step in [SKILL.md](SKILL.md)). Hunicke & Chapman note that their estimates were least reliable on small samples and that frequent in-play changes can make enemies seem inconsistent.
3. **Which parameters may move, and which stay fixed?** Name them in the matrix. Parameters players plan around or read as signs (timings shown by a cue, tells) are the riskiest to move silently.
4. **What happens if players find out?** Hidden adjustment may feel unfair once noticed, especially with scores, leaderboards, achievements or other players. Denisova & Cairns raise this as an open question; their study did not test it.
5. **How will you know it works?** Plan observation across more than one session (`playtest-plan-and-report`, `telemetry-plan`): completion, quits, what players say about difficulty, and whether they noticed.

## 3. Evidence (what was found, and its limits)

| Source | Type | Finding | Limits |
|---|---|---|---|
| Denisova & Cairns 2015 | experiment, 42 adults, one game, one session | a hidden timer that shortened or lengthened by performance raised total immersion (medium effect); scores clustered nearer the target; nobody noticed the change | single short session, one game; long-term effect of discovery untested |
| Smeddinck et al. 2016 | two experiments, 40 and 18 players | embedded choices raised felt autonomy over automatic adjustment; most players preferred choosing manually, yet rated automatic adjustment positively; embedded choice raised effort and frustration in the second study | small samples, short casual sessions, the two studies differ in how choices were reached |
| Chen 2007 | essay | argues players differ in skill and expectations, so offer choices built into the core activity rather than menus | no data; conceptual |
| Hunicke & Chapman (undated workshop paper) | system proposal (Hamlet) | adjusting supply and enemy properties by predicted damage | evaluation planned, no results reported; lists risks (inconsistent enemies, loops of change) |

Read together: there is short-session evidence that both hidden and player-chosen adaptation can be received well, and none here on long-term effects or discovery. Choosing among the five ways is still a design judgement tied to the pillars.

## 4. Synthetic application: the sprout seed

The current design (from the [accessibility example](../accessibility-review/example.md)) is an **offered assist**: after a player fails a chain room five times, the game offers "slower wilt" (lifetime × 1.5).

A proposed alternative is **hidden automatic adjustment**: lifetime +0.1 s per failure in a room, up to +1.0 s.

- In a band 4 room (L = 2.0 s, chain slack S = 1.2 s), ten failures would raise L to 3.0 s and S to 2.2 s, the band 1–2 lifetime, without the player knowing.
- Lifetime is a timing the player plans around ("Plan, then move"); a leaf that lasts longer each attempt changes the plan the player is practising.
- Recommendation: keep the offered assist, which states the change and leaves the choice with the player. If the team wants an automatic version, disclose it in the room ("the leaves will wait a little longer") and test discovery over several sessions.

## Sources (paraphrased, not quoted)

- Alena Denisova & Paul Cairns, "Adaptation in Digital Games: The Effect of Challenge Adjustment on Player Performance and Experience", CHI PLAY 2015, pp. 97–101 ([doi:10.1145/2793107.2793141](https://doi.org/10.1145/2793107.2793141); [pdf](https://www-users.york.ac.uk/~pc530/pubs/Denisova_CHIPLAY15.pdf)).
- Jan D. Smeddinck, Regan L. Mandryk, Max V. Birk, Kathrin M. Gerling, Dietrich Barsilowski & Rainer Malaka, "How to Present Game Difficulty Choices? Exploring the Impact on Player Experience", CHI 2016, pp. 5595–5607 ([doi:10.1145/2858036.2858574](https://doi.org/10.1145/2858036.2858574)).
- Jenova Chen, "Flow in Games (and Everything Else)", *Communications of the ACM* 50(4), 2007, pp. 31–34 ([pdf](https://khoury.northeastern.edu/~lieber/courses/csu670/f08/materials/p31-chen-flow-in-games.pdf)).
- Robin Hunicke & Vernell Chapman, "AI for Dynamic Difficulty Adjustment in Games", Northwestern University workshop paper; venue and year not shown on the copy read ([pdf](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)).
- Located but not read: Thomas Constant & Guillaume Levieux, "Dynamic Difficulty Adjustment Impact on Players' Confidence", CHI 2019, paper 463. Its findings are not summarised here.
