# Guilds and clans

How to plan and check lasting player groups (guilds, clans, crews) in an online game: what the groups are for, the sizes they will really have, how shared progression and group goals are paced, what group activities force on group size, how individual content depends on the group, how contributions are recognised, what leaders and newcomers need, and what to measure. One-off teams and matchmaking are in `ranking-and-matchmaking`; behaviour between players is in [disruptive-behaviour.md](disruptive-behaviour.md).

## What the sources support

Two peer-reviewed studies of *World of Warcraft* guilds from 2005 and 2006, and three developer accounts of clan features, two of which report launch problems. None compares retention of players with and without a group in a controlled way.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Ducheneaut, Yee, Nickell and Moore 2006 (CHI; full text read) | a census of 129,372 *World of Warcraft* characters over several months in 2005 | 66% of characters were in a guild, 90% from level 43; mean guild size 14.5, median 6, 90th percentile 35, largest 257; about 21% of guilds seen one month were gone the next; players knew at most about 1 in 4 guildmates and played with about 1 in 10, and ties thinned as guilds grew; a small core played together far more than other members; most play was outside groups, with others as audience and presence ("alone together"); characters who never grouped levelled about twice as fast; level gaps stopped guildmates grouping; the authors suggest public rosters, activity summaries and open chat | games other than *World of Warcraft* in 2005 |
| Williams and colleagues 2006 (*Games and Culture*; most of the text read, to the discussion) | 16 months of play in guilds of several sizes, a census of three servers and 48 interviews in 2006 | guild sizes from small (1 to 10) to huge (over 150); goals social, player-versus-player, raiding or role-play, most guilds mixing them; most small guilds started from real-life friends or family; leaders worked unpaid and many found it hard; members left over drama, elitism, poor leadership and mismatched seriousness; 40-player raids pushed members of small guilds into large raiding guilds, a mechanic shaping social choices; the game offered only a roster and a chat channel, so players built the rest | the conclusion section, not read |
| Wald 2020 (GamesRadar; read) | a conference talk by Lara Coulson, Ubisoft game designer on *The Division 2*'s clans | focus groups found that players who had never joined a clan found clans intimidating; the team aimed for clans open to every kind of player; just under half of players joined a clan within weeks of launch; the team expected an average clan of 35 and got 5, so clans could not reach experience thresholds or weekly challenges, and both were rebalanced | how the rebalance changed behaviour |
| Wawro 2017 (Game Developer; read) | M.E. Chung, *Destiny 2* social lead at Bungie, quoted from the *Financial Post* | clans were meant to feel like being on a team; rewards modelled on a championship ring given to everyone who contributed, not only the stars; clans gained shared progression, banners and rewards in the game itself | how the rewards worked or performed |
| Riaboshapka 2023 (Plarium company blog; read) | Daria Riaboshapka, game design team lead at Plarium, on clans in *RAID: Shadow Legends* | clan features planned as a connected system over several years; the team estimated three years for an average clan to reach the top level, but players calculated ten, because one source of clan experience was missing at launch; tying the number of each player's quests to clan level left many players without quests, since the team had assumed players would share quests and most did not, and the store rating suffered | the article's retention figures, which come from another project and a comparison between games |

## Procedure

1. **Say what the groups are for**: friends playing together, a team for hard group content, competition between groups, role-play, or a place to belong among strangers. Expect most groups to mix these, and decide which the features serve first.
2. **Size every group feature for the sizes groups will really have.** In *World of Warcraft* the median guild had 6 members; *The Division 2* expected 35 and got 5. For each group target (weekly goal, level threshold), compute what a median group and a 90th-percentile group can reach with typical play. Scale targets to active members where groups vary widely.
3. **Pace shared progression with every source counted.** Work out time to each group level for small, median and large groups, with only the sources that will exist at launch. Publish the pace players can compute, or they will compute it themselves, as *RAID*'s players did.
4. **Keep individual content independent of the group.** Do not tie a player's own quests, rewards or access to group level or group activity unless the game is built around groups. Where it is, check what a player in a small or inactive group gets.
5. **Check what group activities force on group size.** For each activity, the number of players it needs and how long it takes. If it needs more than most groups have, players will leave small groups for large ones, as 40-player raids did. Allow mixed groups, smaller versions or open matchmaking for that activity.
6. **Recognise everyone who contributes.** Rewards for the whole group after a shared goal, not only for those who did the most, as in *Destiny 2*'s ring idea. Check what a member who plays little receives and whether others resent it.
7. **Support leaders and newcomers.** Give leaders tools for rosters, roles, recruiting, activity summaries and removing members, since without them leaders build their own or burn out. Make joining easy and unintimidating for players who have never been in a group: clear goals and expectations in each group's listing.
8. **Plan for members alone together, and measure.** Most members will play apart most of the time; shared chat, visible activity and group spectacle give presence without forcing grouping. Track group size distribution, share of members active each week, churn of groups, how often members play together, and goal completion by size band.

## Worked example: *Kestrel Reach*

Synthetic. An online action role-playing game with guilds of up to 50. A weekly guild project needs 50,000 points; a member earns about 1,500 points in a typical week. Guild level 10 needs 40 completed projects. Guild raids need 12 players. Each player's daily quests unlock with guild level: 1 quest at level 1, 3 at level 10. In beta, the median guild had 7 active members and the 90th percentile 22.

**Finding 1 (calculation).** The median guild earns 7 × 1,500 = 10,500 points a week, 21% of the project; the 90th-percentile guild earns 33,000, 66%. Completing it needs 50,000 / 1,500 ≈ 34 active members. Almost no guild finishes. Set the target per active member (for example, 1,200 points each), so any guild with typical play can finish.

**Finding 2 (calculation, then judgement).** With the current target, a guild that completes the project every week reaches level 10 in 40 weeks; a median guild never does. Whatever the fix, publish the expected time to level 10 for a guild of 7.

**Finding 3 (calculation, then judgement).** Raids need 12 players and the median guild has 7, so most guilds cannot raid without outsiders. Expect players to leave small guilds for large ones. Allow raids with players from other guilds or open matchmaking, or a smaller raid size.

**Finding 4 (judgement).** Tying daily quests to guild level gives players in small guilds a third of the quests of players in large ones, the problem *RAID* met. Give every player the same daily quests and let guild level add group rewards instead.

## Sources (paraphrased, not quoted)

- N. Ducheneaut, N. Yee, E. Nickell and R. J. Moore, "'Alone Together?' Exploring the Social Dynamics of Massively Multiplayer Online Games", CHI 2006 ([full text](https://scispace.com/pdf/alone-together-exploring-the-social-dynamics-of-massively-2199ib5pkn.pdf)). Read; figures not included in that copy.
- D. Williams, N. Ducheneaut, L. Xiong, Y. Zhang, N. Yee and E. Nickell, "From Tree House to Barracks: The Social Life of Guilds in World of Warcraft", *Games and Culture* 1(4), 338–361, 2006 ([text](https://www.readkong.com/page/from-tree-house-to-barracks-5803776)). Read to the discussion; the copy stops there.
- Heather Wald, "How Ubisoft designed its Division 2 Clans to create a new social system for all players", GamesRadar, March 12, 2020 ([article](https://www.gamesradar.com/how-ubisoft-designed-its-division-2-clans-to-create-a-new-social-system-for-all-players)). Read; the talk itself not seen.
- Alex Wawro, "How Destiny 2's clan system is shaped by Super Bowl rings", Game Developer, July 21, 2017 ([article](https://gamedeveloper.com/design/how-i-destiny-2-i-s-clan-system-is-shaped-by-super-bowl-rings)). Read.
- Daria Riaboshapka, "Systemic Game Design of Clans in RAID: Shadow Legends: The Experience of the Plarium Team", Plarium, November 7, 2023 ([article](https://company.plarium.com/en/articles/systemic-game-design-of-clans-in-raid-shadow-legends-the-experience-of-the-plarium-team)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
