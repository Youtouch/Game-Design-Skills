# Spectators, streams and audiences

How to check a game for the people who watch it: viewers of a stream, an esports broadcast, or friends in the room, and audiences who join in by voting. This file adds what watchers need to follow play, what changes when play goes through a stream, and how an audience can take part. Making information readable to the player is in `feedback-and-readability`; this file applies the same idea to someone who is not holding the controller.

## What the sources support

Developer interviews, one studio's feature list, a reported reaction from event attendees, and outside developers' opinions. None reports measured viewer numbers for a design change.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Cameron 2015 (Game Developer; read) | interviews with Adam Saltsman (*Canabalt*, *Overland*) and Rami Ismail (Vlambeer, *Nuclear Throne*) | Saltsman: designing for streams runs parallel to designing for players; viewers and new players need the same clarity (what is happening, am I in danger, how am I doing, what just happened); *Street Fighter* shows state, past and likely future in one screenshot; legibility is harder in a new genre without conventions; Ismail: critical information must stay readable at all times, not only when first introduced; players know their intent but viewers cannot see it, so *Nuclear Throne* began showing the name of a chosen mutation for a few seconds, which also helped players remember their picks; a game for streams needs teaching that runs all the time, for viewers who drop in | Saltsman's rough comparison of streaming audiences as a measurement |
| Grayson 2017 (Kotaku; read) | reactions of attendees at an *Overwatch* tournament to new spectator tools; no developer quoted | team colours on characters and effects made matches easier to follow, though one attendee found a light-blue team against a white team hard to tell apart; replays, including slow motion, let commentators explain complex plays; an overhead map was wanted on screen more often; one viewer warned that looking away for a moment can mean missing a decisive play | that the tools changed viewer numbers |
| Francis 2016 (Game Developer; read) | opinions of four developers outside Blizzard on *Overwatch* as an esport | Doug Hill's view that audiences do not want to watch many areas at once, and that single objectives and one main fight help; matches under 10 minutes suit broadcasts; the article's report, without naming anyone, of complaints that the spectator mode was hard to read because deaths were decided off screen | Blizzard's own reasoning |
| Portillo 2021 (Jackbox Games blog; read) | the studio's list of streaming features in *The Jackbox Party Pack 8* | extended timers are recommended to make up for stream delay; moderators can remove content before it is shown, with a profanity filter, passwords, a Twitch login requirement and a hidden room code for play with strangers; audiences vote on answers or outcomes, and in one game the audience plays as a single team of up to ten against the streamers | how many streams use these settings |
| Wen 2023 (Game Developer; read) | an interview with Allard Laban, chief creative officer at Jackbox Games | sales rose as streamers found the games let their communities vote and play along; streamers act as the people who show others how to play | figures for that rise |

## Procedure

1. **Name the watchers**: people in the room, stream viewers, a broadcast audience. For each, what they know about the game, and whether they can take part or only watch.
2. **Take the screenshot test.** Pick frames from the busiest and the most decisive moments. Can a viewer who knows the rules tell who is winning, who is in danger and what just happened (Saltsman's four questions)? List what each frame fails to show.
3. **Show intent and choices.** For each decision the player makes in a menu or in their head (a build pick, a target), decide how a viewer sees it, such as a brief on-screen name, as *Nuclear Throne* did.
4. **Count where the action is.** How often are two or more decisive fights or events happening at once, and how much of what decides the match happens where a single camera is not looking? Use objectives, map layout or replay tools to bring it back into view.
5. **Make sides easy to tell apart** at a glance and at broadcast size: team colours on characters and effects, checked for pairs that look alike and for colour-blind viewers (`accessibility-review`).
6. **Give watchers a way to catch up**: replays of decisive moments, an overview map, a short summary between rounds, and rules that keep being taught for viewers who arrive late (Ismail).
7. **For audience participation, design around the stream.** Time limits must allow for stream delay; decide what the audience does (votes, guesses, plays as a team), how many can join, and how content from strangers is filtered and moderated before it reaches the screen.
8. **Watch people watch** (`playtest-plan-and-report`): have people who do not play follow a recorded match, and ask them what happened at set points.

## Worked example: *Glasswing Arena*

Synthetic. A 3-against-3 arena game has two objectives that can be fought over at once. In recorded matches, two fights happen at the same time for 40% of play, and kills split evenly between them. A streaming mode lets viewers vote on a map hazard; the vote lasts 20 seconds, and the team assumes an 8-second stream delay. Teams wear blue and teal.

**Finding 1 (calculation).** If the camera follows one fight, the other holds half of the kills during that 40% of play: 0.4 × 0.5 = 20% of all kills happen off camera, if kills are spread evenly over time.

**Finding 2 (calculation).** Viewers see the vote open 8 seconds late, leaving 12 of 20 seconds, 60% of the window. A 40-second vote leaves 32 seconds, 80%.

**Finding 3 (judgement).** Blue against teal is the kind of pair the *Overwatch* attendee found hard to tell apart. Choose team colours that differ in brightness as well as hue, and check them at stream size.

**Finding 4 (judgement).** Add replays of off-camera kills between rounds or a picture-in-picture of the second fight, and test whether non-players can say why a round was won.

## Sources (paraphrased, not quoted)

- Phill Cameron, "Spectators and players need the same thing from your game design", Game Developer, October 20, 2015 ([article](https://gamedeveloper.com/business/spectators-and-players-need-the-same-thing-from-your-game-design)). Read.
- Nathan Grayson, "Fans Are Loving Overwatch's New Spectator Tools", Kotaku, November 6, 2017 ([article](https://kotaku.com/fans-are-loving-overwatchs-new-spectator-tools-1820195864)). Read.
- Bryant Francis, "Does Overwatch have what it takes to become a popular eSport?", Game Developer, June 13, 2016 ([article](https://gamedeveloper.com/design/does-i-overwatch-i-have-what-it-takes-to-become-a-popular-esport-)). Read.
- Belia Portillo, "Streaming, Moderation, and Accessibility Features in The Jackbox Party Pack 8", Jackbox Games blog, September 22, 2021 ([post](https://www.jackboxgames.com/streaming-moderation-accessibility-features-jackbox-party-pack-eight/)). Read.
- Alan Wen, "Allard Laban dives into the past, present, and future of Jackbox Games", Game Developer, November 20, 2023 ([article](https://gamedeveloper.com/business/allard-laban-dives-into-the-past-present-and-future-of-jackbox-games)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
