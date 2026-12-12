# Failure cost, checkpoints and retries

What a failure takes from the player, where they start again, and how fast. McMillen treats the penalty as one of two factors of difficulty, with the chance of failing: the same jump is a different challenge when missing it costs one second or two minutes. Applies to any game with a fail state, and to games deciding whether to have one. Saves, reloading and quitting are in [saving](saving.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Juul 2009 (*The Video Game Theory Reader 2*; read) | one simple prototype; 9 pilot testers and 85 online players, mostly men and console owners | four kinds of punishment: energy (closer to losing a life), life (closer to game over), game over, and setback (replaying part of the game or losing abilities); players who failed some and then finished rated the game highest (3.9 not finished, 4.8 finished after losses, 4.0 finished without loss; just short of significance, p = 0.06); players who blamed their own mistake rated it higher than those who blamed difficulty (4.9 against 3.9, p < 0.016) | that failing causes liking (the data are correlational); results for commercial games or other audiences |
| McMillen on *Super Meat Boy* (Game Developer, 2010) | a designer's account | difficulty as roughly the chance of dying times the penalty for dying; the game has no lives, so the penalty is the restart time plus the length of the short level; respawn is near instant and transitions are shortened | measured frustration |
| Yacht Club Games on *Shovel Knight* checkpoints (blog, 2014) | the team's account of three versions | invisible checkpoints on nearly every other screen gave no feedback and felt excessive; paid checkpoints confused players and failed the novices who needed them; the final checkpoints can be broken for gold, which removes them and sends the player to the previous one; a death screen showing checkpoints made that consequence clear | numbers for spacing or gold |
| Foch & Kirman 2021 (players; abstract read) | online survey of 244 players, thematic analysis | players describe value in failure as learning, social interaction and strong emotion | how often, or for whom |
| Foch & Kirman 2022 (designers; read) | interviews with 13 designers at small and medium studios on single-player games | die-and-retry is a default some designers question; alternatives include continuing the story after failure, consequences without a reset, outcomes that differ rather than worsen, and no fail state; designers stress saying when and why failure happened; one developer reported under 10% of players reached the ending before difficulty options were added | that any alternative works better; multiplayer games |

## Procedure

1. **Say what failure is for** in this game: learning a pattern, tension, story, or none. Write the pillar it serves. If it serves nothing, consider an alternative to reset (step 7).
2. **List what each failure costs**, by kind: energy, life, game over, setback (Juul), time (respawn delay, replayed distance), resources (gold, items), and story consequences.
3. **Calculate time between attempts at the hardest demand**, and the share of total time spent replaying content the player had already cleared. Use the failure chances from `difficulty-matrix` bands or playtest logs. In McMillen's terms, difficulty is the chance of failing times the penalty; a long route back raises the penalty for the demand at its end.
4. **Place restarts against that number.** A long easy stretch before a hard demand turns the easy stretch into the penalty. Keep the setback where it is the intended tension, and say so.
5. **Make restarts and their consequences visible**: where the player will start, what was lost, and why they failed (*Shovel Knight*'s death screen; the designers' emphasis on saying why).
6. **Consider player-chosen stakes or assists**: breakable checkpoints that trade safety for reward, difficulty options, or skipping a section. Decide what stays fixed (`accessibility-review`, [adaptation](adaptation.md)).
7. **Consider alternatives to reset**: continue with consequences, a different rather than worse outcome, or no fail state (`narrative-design` for story consequences).
8. **Test**: log each failure with position, cause, and time since the last restart; ask players why they failed and compare with the logged cause (`playtest-plan-and-report`, `telemetry-plan`).

## Worked example: *Bramblewick* bell-tower climb

Synthetic. *Bramblewick* is the platformer from the [GDD example](../game-design-doc/example.md); one pillar is *Kind failure*. The bell-tower climb takes 90 s on a clean run: five ordinary jumps 16 s apart (each missed 5% of the time in playtests), then a hard jump at the top 10 s after the last (missed 40% of the time). There is one checkpoint, at the bottom; respawn takes 3 s.

| Setup | Expected time to clear | Expected failures | Time between tries at the hard jump |
|---|---|---|---|
| Checkpoint at the bottom only | 176 s | 1.15 | about 93 s, with a 23% chance of failing on the way |
| Second checkpoint before the hard jump | 113 s | 0.96 | about 13 s |
| Bottom only, respawn cut to 0.5 s | 173 s | 1.15 | about 91 s |

**Finding 1 (calculation).** With one checkpoint, a player spends about 86 s more than a clean run, almost all of it climbing jumps they had already cleared. Cutting the respawn delay saves 3 s; moving the restart saves 63 s.

**Finding 2 (calculation).** The extra checkpoint also lowers expected failures, because players no longer risk the easy jumps again on each retry.

**Finding 3 (judgement, to test).** *Kind failure* points to the second checkpoint. If the climb is meant to build tension, keep one checkpoint but show its position on the failure screen so players know the cost before the hard jump. Check in playtests whether players blame the hard jump or the climb back.

## Sources (paraphrased, not quoted)

- Jesper Juul, "Fear of Failing? The Many Meanings of Difficulty in Video Games", in B. Perron & M. J. P. Wolf (eds.), *The Video Game Theory Reader 2*, Routledge, 2009, pp. 237–252 ([author's copy](https://jesperjuul.net/text/fearoffailing/)). Read.
- Edmund McMillen, "*Super Meat Boy*'s McMillen Explains 'Why So Hard?'", Game Developer, April 21, 2010 ([article](https://www.gamedeveloper.com/game-platforms/-i-super-meat-boy-i-s-mcmillen-explains-why-so-hard-)). Read.
- Yacht Club Games, "Check Point Design", June 19, 2014 ([post](https://www.yachtclubgames.com/blog/check-point-design)). Read.
- Charline Foch & Ben Kirman, "'Slow down and look': Desirable aspects of failure in video games, from the perspective of players", 2021 ([record](https://eprints.whiterose.ac.uk/176162/)). Abstract read.
- Charline Foch & Ben Kirman, "'The game doesn't judge you': Game designers' perspectives on implementing failure in video games", Foundations of Digital Games 2022 ([author's version](https://eprints.whiterose.ac.uk/192938/1/Designers_paper_Charline_Foch_AUTHORS_VERSION.pdf)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
