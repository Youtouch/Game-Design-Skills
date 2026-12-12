# Fighting-game rosters

How to place characters in a one-on-one fighting game's roster: mapping the cast by how each character wins, giving each one a weakness the opponent can find, checking the physical traits that decide matchups, pricing easier inputs, and deciding how far to tune characters toward each other. Frame data, cancels and buffers are in [combat timing](../game-feel/combat-timing.md); simplified input schemes are in [control schemes](../game-feel/control-schemes.md); the matchup matrix is step 6 of [the balance table check](../balance-table-check/SKILL.md).

## What the sources support

All are developer interviews; none publishes matchup data.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Francis 2015 (Game Developer; read) | an interview with Dan Fornace on *Rivals of Aether*, a platform fighter | building characters around movesets rather than fitting moves to existing characters; a roster map on two axes, rushing against zoning and ground against air; zoning characters tend to be harder to play because there is more to manage; weaknesses opponents can exploit, such as one character's weak recovery, kept on purpose; resisting requests to tweak every move, because constant changes push characters toward each other; setting design targets and keeping them | traditional one-on-one fighters without the platform format; any balance data |
| Thang 2020 (Unreal Engine developer interview; read) | Cygames and Arc System Works staff on *Granblue Fantasy: Versus* | each candidate character summarised by range (close or long), power, speed and technicality, then matched to a fighting style so the cast could be balanced; characters added one at a time, each playtested and balanced as it arrived; shared rules applied across the roster; a launch roster with varied styles, from fast characters to grapplers | how the theories on roster layout were applied |
| Shea 2016 (Game Informer; read) | Yoshinori Ono, executive producer of *Street Fighter V* | new characters chosen partly by fighting style and origin; a new character planned from the start to have the second-longest reach in the cast; a character with no value as a combat tool if too strong or too weak; characters with easier inputs given drawbacks elsewhere; balance adjusted from beta testing and player feedback; returning characters reworked while keeping their core identity | the size of any drawback |
| Wawro 2015 (Game Developer; read) | developers of Japanese fighting games, including Kamone Serizawa of *Under Night In-Birth* | Serizawa: matchup balance comes down to character design, including the length of a character's weapon and the character's height; disagreement among developers about how far to simplify inputs | measured effects of reach or height |
| Weber 2022 (GamesRadar+; read) | Takayuki Nakayama, director of *Street Fighter 6* | competitiveness is considered, but a character has to be fun first; a shared system that supports many play styles; players should be able to picture a character's moves from its look | how fun was judged |

## Procedure

1. **Map the roster.** Place every character on two or three axes that describe how it wins (for example close against far, ground against air), and add a short profile: range, power, speed, input difficulty. Fornace's axes and Granblue's profile are two working versions; pick axes that fit your game.
2. **Find gaps and crowding.** Count characters per cell. An empty cell is a possible new character; two characters in the same cell need different ways to win in it, or one of them is redundant (`ability-kit-design` step 6).
3. **Write each character's weakness as something the opponent can do.** "Weak recovery" becomes the situations where the opponent can punish it. Keep weaknesses that have counterplay when players ask for them to be removed, as Fornace did; remove ones with none.
4. **Check the traits that decide matchups.** Longest useful attack range, body size and hurtbox height, walk and dash speed. For each pair of extremes (longest against shortest reach, fastest against slowest), work out how far the shorter character must travel to reach its range, and what tool it has for that.
5. **Price easier inputs.** If a character or scheme has easier inputs, decide what it gives up (damage, a cooldown, fewer options), or decide it gives up nothing and say why ([control schemes](../game-feel/control-schemes.md)).
6. **Add characters one at a time and test each.** Granblue's team playtested and balanced each character as it was added; test the new character against the extremes of the roster first.
7. **Decide how far to tune.** For each balance change, ask whether it moves the character toward the others. Fornace warns that answering every request makes the cast alike; Ono warns that a character too strong or too weak stops being a choice. Write the design target before changing numbers.
8. **Check fun alongside strength.** Nakayama put fun first; in testing, record whether players enjoy playing and playing against each character, not only matchup results (`playtest-plan-and-report`).

## Worked example: *Lanternfall*

Synthetic. A 2D one-on-one fighter with 8 characters. Axes: rushing against zoning, ground against air. No numbers here were measured.

| Character | Rush or zone | Ground or air | Longest useful normal | Walk speed | Note |
|---|---|---|---|---|---|
| Brask | rush | ground | 1.1 m | 2.4 m/s | |
| Ilen | rush | ground | 1.3 m | 2.6 m/s | |
| Torvi | rush | ground | 1.4 m | 2.2 m/s | |
| Mae | rush | ground | 1.2 m | 2.8 m/s | |
| Sorrel | zone | ground | 1.6 m | 1.9 m/s | weak recovery after projectiles |
| Quill | zone | ground | 1.8 m | 1.7 m/s | |
| Petra | rush | air | 1.3 m | 2.5 m/s | easier one-button specials, no drawback |
| Vashe | rush | ground | 1.5 m | 2.3 m/s | |

**Finding 1 (calculation).** Rush and ground: 5 characters; zone and ground: 2; rush and air: 1; zone and air: 0. The empty cell is a candidate for the next character; five ground rushers need different ways to win.

**Finding 2 (judgement).** Brask and Mae are both short-reach ground rushers. Mae is faster; Brask needs a different way to win (for example, throws), or one of them is redundant.

**Finding 3 (calculation, then judgement).** A proposed grappler has a 0.9 m longest normal and walks at 1.8 m/s. The roster's median longest normal is 1.35 m, so the grappler is 0.45 m short of it, about 0.25 s of walking, during which the opponent can attack without reply. Give the grappler a way across (an armoured step or a longer command grab) and test against Quill, the longest-reach character, first.

**Finding 4 (judgement).** Petra's easier inputs come with no drawback. Decide what they cost, or state why they cost nothing.

**Finding 5 (judgement).** Players ask to remove Sorrel's recovery after projectiles. It is Sorrel's intended weakness and rushers can punish it; keep it, and check in testing that rushers can actually reach Sorrel in that window.

## Sources (paraphrased, not quoted)

- Bryant Francis, "A Super Smash Bros.-inspired design, designed backwards", Game Developer, October 21, 2015 ([article](https://gamedeveloper.com/design/a-i-super-smash-bros-i--inspired-design-designed-backwards)). Read.
- Jimmy Thang, "Inventive combat in 'Granblue Fantasy: Versus' combines accessibility with new layers of depth", Unreal Engine developer interview, June 8, 2020 ([article](https://www.unrealengine.com/en-US/developer-interviews/inventive-combat-in-granblue-fantasy-versus-combines-accessibility-with-new-layers-of-depth)). Read.
- Brian Shea, "The New World Warriors: Street Fighter V's Familiar Cast Is More Different Than You Think", Game Informer, February 11, 2016 ([article](https://gameinformer.com/b/features/archive/2016/02/11/the-new-world-warriors-yoshinori-ono-street-fighter-v-characters)). Read.
- Alex Wawro, "How Japanese fighting game devs balance accessibility against complexity", Game Developer, November 20, 2015 ([article](https://gamedeveloper.com/design/how-japanese-fighting-game-devs-balance-accessibility-against-complexity)). Read.
- Rachel Weber, "Street Fighter 6's biggest changes explained by game director Takayuki Nakayama", GamesRadar+, updated July 20, 2022 ([article](https://gamesradar.com/street-fighter-6s-biggest-changes-explained-by-game-director-takayuki-nakayama)). Read.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
