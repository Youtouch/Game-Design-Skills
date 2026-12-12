# Tension and horror pacing

For levels and games meant to frighten or build dread: how to chart threat, relief and scares over time, and how to test fear, which players find hard to describe. Use with the beat chart in [level-beat-chart](SKILL.md); failure during chases and scares is costed in [failure cost](../difficulty-matrix/failure-cost.md).

## What the sources support

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Grip on *Amnesia* (Game Developer, 2014; read) | interview with Frictional's creative director | design from the intended fear, not from fun, and cut features that undercut it (weapon upgrades would have); test by having developers play long sessions late at night as if new, using few outside testers because players struggle to say what scared them; let players fill unclear spaces with their own fears, though that effect fades as empty spaces grow familiar | that the studio's method works elsewhere |
| Lay, Grip and Morin on jump scares (Game Developer, 2018, summarising a PC Gamer feature; read) | short quotes from the writer of *Alien: Isolation* and the heads of Frictional and Red Barrels | a jump scare is a minor tool against sustained threat and slow dread; a fake-out can tell the player they may relax for a moment; once players expect scares, anticipation raises fear across scenes; a scare's impact depends on what leads up to it | how often to use them |
| Lynch & Martins 2015 (*Journal of Broadcasting & Electronic Media*; read through a BPS Research Digest report and the university's press release) | online survey of 269 undergraduates | darkness, the unknown and disfigured humans were the triggers named most; interactivity and loss of control were the most often volunteered causes of fear; first-person games were named more than third-person; 44.1% said they enjoyed being scared; men played and enjoyed frightening games more but reported fear no more often than women; some reported disturbed sleep afterwards | causes (self-report, not an experiment); other ages |
| Mitchell 2015 (Game Developer blog; read) | a portfolio essay analysing commercial games from the author's own play and videos | tension is strongest once the player knows the problem and before they solve it; scares land better after the player has done the same action safely; reusing one scare mechanism teaches players to expect it (Mitchell suggests once or twice per game); chase routes whose choices rejoin add stress without punishing wrong turns; a chase works better when the player has met the threat before | measured effects; the once-or-twice figure is opinion |

## Procedure

1. **Name the fear each beat aims for**: dread (something may happen), alarm (it is happening), relief. Mark mechanics or rewards that would undercut it (Grip's weapon upgrades).
2. **Chart the threat per beat**: unknown or only heard, seen, hunting, attacking; and how much control the player has (move, hide, fight, none). Loss of control was the most named cause of fear in Lynch & Martins's survey.
3. **Place relief on purpose.** Without relief, dread may flatten; under constant attack, players may get used to the threat. Treat both as risks to check. Decide how the player knows relief has started (a safe room, music, a fake-out, Lay's point).
4. **Place scares after their lead-up**: the player has done the same action safely, or has the problem in mind but not yet the answer. List every scare by mechanism and count repeats (Mitchell).
5. **Design chases** with the threat introduced earlier, a readable route, choices that rejoin or dead ends the player can see coming, and a stated failure cost.
6. **Plan for wear.** Empty dark spaces lose force as players learn them (Grip). Change the threat's behaviour, location or senses between visits rather than repeating a beat.
7. **Offer comfort options** where they do not break the intended experience (content warnings, a mode with fewer scares or a non-hunting threat) and check with `accessibility-review`; some players report effects after play.
8. **Test by watching, then asking.** Players find fear hard to put into words, so log and observe behaviour (pauses, backtracking, hiding time, speed through dark rooms) and interview after play with open questions (`playtest-plan-and-report`).

## Worked example: the *Hollowmere* east wing

Synthetic. *Hollowmere* is a first-person horror game. The east wing beat chart (minutes from entering):

| Minutes | Beat | Threat | Player control | Scare |
|---|---|---|---|---|
| 0–4 | explore ward | heard only | full | — |
| 4–6 | locker room | heard only | full | locker bursts open |
| 6–9 | records office puzzle | heard only | full | locker bursts open |
| 9–14 | corridor search | hunting | hide only | — |
| 14–16 | chase to stairwell | attacking | run | — |
| 16–20 | stairwell, dark | heard only | full | locker bursts open |

**Finding 1 (count).** The same scare is used three times in 20 minutes, the second in the very next beat. By Mitchell's account the second and third are likely expected. Keep one locker; give the other beats different scares or none.

**Finding 2 (chart).** The threat is present in every beat for 20 minutes, with no beat where the player is told it is safe. Add a relief beat after the chase (a lit room with a clear signal) before the stairwell.

**Finding 3 (chart).** The first time the player sees the threat is during the hunt, and the chase follows directly. Show the threat earlier at a safe distance so the chase is about a known danger.

**Finding 4 (judgement, to test).** Whether the stairwell still frightens after a relief beat is not known from the chart. Watch hiding time and speed there in playtests, and ask afterwards.

## Sources (paraphrased, not quoted)

- Kris Graft, "Four ways to design for horror, from *Amnesia* dev Frictional Games", Game Developer, May 8, 2014 ([article](https://gamedeveloper.com/design/four-ways-to-design-for-horror-from-i-amnesia-i-dev-frictional-games)). Read.
- Alissa McAloon, "The time and place for jump scares, according to horror devs", Game Developer, March 7, 2018 ([article](https://gamedeveloper.com/design/the-time-and-place-for-jump-scares-according-to-horror-devs)). Read; it summarises a PC Gamer feature that was not read.
- Teresa Lynch & Nicole Martins, "Nothing to Fear? An Analysis of College Students' Fear Experiences With Video Games", *Journal of Broadcasting & Electronic Media* 59(2), 298–317, 2015. Read through Mathias Clasen's report, BPS Research Digest, July 6, 2015 ([report](https://www.bps.org.uk/research-digest/how-do-horror-video-games-work-and-why-do-people-play-them)), and Indiana University's release, June 29, 2015 ([release](https://www.eurekalert.org/news-releases/865605)); the paper itself was not read.
- Jared Mitchell, "Creating Horror through Level Design: Tension, Jump Scares and Chase Sequences", Game Developer blog, October 14, 2015 ([article](https://gamedeveloper.com/design/creating-horror-through-level-design-tension-jump-scares-and-chase-sequences)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
