# Character creators

How to plan and check a character creator: what the created character does in the story, which identity choices to offer and keep apart, what each option costs in assets, how players shape a face or body, whether every option looks right in the game's lighting, what is open at the start, whether gear fights the look players chose, and what to test. The player's role and how much they author the character come from step 2 of the [main procedure](SKILL.md); menu layout and steps per task are in `ui-and-hud`; paid cosmetics are in `monetization-review`.

## What the sources support

Developer interviews, one studio post and one developer's blog. None reports a measured effect of a creator design on players.

| Source | What it rests on | Supports | Does not support |
|---|---|---|---|
| Kerr 2023b (Game Developer; read) | an interview with Alena Dubrovina, lead character artist on *Baldur's Gate 3* at Larian | identity, voice and genitals chosen separately, on the view that gender is not defined by body or voice; coiled hairstyles need a different modelling technique and more volume; faces and bodies from presets rather than sliders, because scanning showed tiny changes make or break a face and heavy slider use risks characterless faces, a choice critics found limiting; the creator was started only once the art pipeline was settled; plan extra time for it | that presets serve players better than sliders |
| Green 2022a (Game Developer; read) | an interview with Allie Ast, Aubrey Scott and Sara Hagstrom of Sundew Studios on *Witchy Life Story* | no sex or gender selection; pronouns offered because the story uses them; clothing and romance not tied to gender; wheelchairs cut because many illustrations would need redrawing | player response beyond a warm reception |
| Green 2022b (Game Developer; read) | part two, with Scott and Hagstrom | 20 options in six categories, 241 choices; five body types, each with its own assets; no choice restricts another; blend modes let one asset serve every skin tone and hair colour; static 2D poses multiply the cost of every choice, which cut mobility aids and more face shapes; Scott's criticism of creators that group options into a binary | the same costs in 3D |
| Kerr 2021 (Game Developer; read) | an interview with John Ribbins, creative director of *OlliOlli World* at Roll7 | about 2,700 frames of pixel animation would have needed redrawing to drop one shirt; moving to 3D let garments share one rig; over 1,000 items; hair, skin tone, body type and some clothing open from the start so players can look like themselves without playing far | measured effects of the open start |
| Couture 2017 (Game Developer; read) | an interview with Leighton Gray and Vernon Shaw, creators of *Dream Daddy* | the created character as a participant in the story; many creators work well only with lighter skin, so lighting that suits dark skin was a priority; keeping one art style across several artists was hard | outcomes |
| Kerr 2023a (Game Developer; read) | an interview with Rod Humble, head of Paradox Tectonic, on *Life by You* | traits, backstory and relationships created alongside looks and used by the simulation; height and limb length adjustable, which needed inverse kinematics so objects such as chairs still work | how players used it |
| Ásgeirsson 2010 (Game Developer; read) | an article by the art director of *EVE Online* at CCP, with the producer and creative director | a new creator that minimised sliders in favour of shaping the face directly; existing players' attachment to their portraits kept the old style of each race | player data on the new creator |
| Cryer 2024 (GamesRadar+; read) | reports *Dragon's Dogma 2* director Hideaki Itsuno's developer notes | nearly 80 scanned faces as base heads; more options than the first game while keeping it simple to make an appealing character; height and weight change how the character plays | how players responded |
| Valentine 2026 (Kotaku; read) | reports an interview with *Dragon's Dogma 2* director Kento Kinoshita and producer Naoto Oyama | the team was surprised how many players dress for looks over the strongest gear; good-looking pieces often have weak stats and strong ones look odd, worst early on when money is short | how many players chose looks |
| Liu 2023 (Game Developer blog; read) | a developer's blog post with no stated method or sample | players struggle with facial terms, aesthetics and making features fit together; suggests simple and expert modes, templates, randomised faces, shared codes, undo and reset | evidence for these suggestions |

## Procedure

1. **Write what the created character does.** A face behind the camera, a speaking lead in the story (*Dream Daddy*'s participant), or a person the simulation runs on (*Life by You*'s traits and backstory). Every option the story or systems read becomes content to write and test; every option they ignore is looks only.
2. **Keep identity choices apart.** List body, voice, pronouns, and any gender or sex setting, and keep each separate unless the story needs them joined (*Baldur's Gate 3*). Offer pronouns when the story uses them (*Witchy Life Story*); leave out a gender setting the game never reads. Check that no option locks or hides another (Scott).
3. **Count the asset multiplier.** For each option, multiply by body types, poses or expressions, and every garment or hat it must fit. Static 2D art multiplies fastest (*Witchy Life Story* cut mobility aids and face shapes; *OlliOlli World* faced 2,700 frames for one shirt). Ways to cut the multiplier: a shared rig, blend modes for colour, hair with a variant under hats. Body proportions also touch animation and objects (*Life by You*). Settle the art pipeline before building the creator (Dubrovina).
4. **Choose how faces and bodies are shaped.** Presets from scans (*Baldur's Gate 3*, *Dragon's Dogma 2*'s nearly 80 heads), sliders, or direct sculpting (*EVE Online*). Presets keep faces coherent but limit some players; sliders reach further but risk faces that do not hold together. Liu's suggestions (simple and expert modes, randomise, undo, reset) are untested opinion; test before adopting.
5. **Check every option where it will be seen.** Each skin tone and hair type under the creator's lighting and the game's own (Gray on dark skin; coiled hair needs its own technique). A creator lit for one skin tone fails the others.
6. **Decide what is open at the start.** Open the choices that let players look like themselves before they play far (*OlliOlli World* opened hair, skin tone, body type and some clothing); lock only extras.
7. **Check whether gear fights the look.** If gear with the best stats looks wrong, players choose between power and appearance, most of all early when money is short (*Dragon's Dogma 2*). Decide whether that choice is wanted. If body settings change play (height and weight in *Dragon's Dogma 2*), say so in the creator.
8. **Test the creator** (`playtest-plan-and-report`). Record time in the creator, which options are changed, preset and randomise use, and where players stop. Whether players feel represented is reported experience: ask, do not infer. Include players whose looks your team does not share.

## Worked example: *Quillmoor*

Synthetic. A 3D fantasy RPG with a speaking protagonist. The creator offers two body types tied to a male/female choice, which also sets the pronouns other characters use; 120 armour pieces; sliders only. No numbers here were measured.

**Finding 1 (calculation, then judgement).** Each armour piece needs a fit for each body type: 120 × 2 = 240 fits. Adding two body types makes 480, 240 more. At the team's own estimate of 1.5 days per fit, that is 360 days of art work. Before cutting the plan, check how many pieces can share a fit through a shared rig or morphs; this is where the cost is decided.

**Finding 2 (judgement).** Pronouns follow the body type, so a player cannot choose one without the other. Separate them: a pronoun choice of its own, with every line that names the protagonist's gender found and written for each pronoun set. Count those lines before promising more sets.

**Finding 3 (judgement).** In the creator's warm studio light, the three darkest skin tones lose facial detail. Check all tones under the creator light and in the game's night and interior lighting, and fix the creator light first.

**Finding 4 (judgement).** First-session testers spent a long time on slider faces and several asked to start from something. Add presets and a randomise button, then test whether time in the creator and faces players keep change.

**Finding 5 (judgement).** The best early armour is a mismatched set, so players cover the character they just made. Decide between an appearance slot separate from stats and better-looking early armour, and test with players who care about looks.

## Sources (paraphrased, not quoted)

- Chris Kerr, "How the Baldur's Gate 3 character creator brings modern flair to old school fantasy", Game Developer, November 17, 2023 ([article](https://www.gamedeveloper.com/art/building-an-inclusive-character-creator-for-the-fantasy-world-of-baldur-s-gate-3)). Read.
- Holly Green, "Character creators are more important than ever: An interview with the team of Witchy Life Story", Game Developer, December 7, 2022 ([article](https://www.gamedeveloper.com/design/why-character-creators-are-more-important-than-ever-an-interview-with-the-team-of-witchy-life-story)). Read.
- Holly Green, "The technical logistics of designing a diverse character creator in Witchy Life Story", Game Developer, December 7, 2022 ([article](https://www.gamedeveloper.com/art/how-to-make-a-diverse-character-creator)). Read.
- Chris Kerr, "Express yourself: Designing an inclusive character creator for OlliOlli World", Game Developer, October 5, 2021 ([article](https://gamedeveloper.com/design/express-yourself-designing-an-inclusive-character-creator-for-i-olliolli-world-i-)). Read.
- Joel Couture, "Designing Dream Daddy's character creator to deepen engagement", Game Developer, August 8, 2017 ([article](https://gamedeveloper.com/design/designing-i-dream-daddy-s-i-character-creator-to-deepen-engagement)). Read.
- Chris Kerr, "Building a 'world class' character creator in The Sims rival Life by You", Game Developer, April 3, 2023 ([article](https://gamedeveloper.com/design/life-by-you-creator-and-the-sims-vet-rod-humble-on-building-a-world-class-character-creator)). Read.
- Ásgeir Jon Ásgeirsson, "Revamping Character Creation In EVE Online", Game Developer, December 9, 2010 ([article](https://gamedeveloper.com/design/revamping-character-creation-in-i-eve-online-i-)). Read.
- Hirun Cryer, "Why is Dragon's Dogma 2's character creator so good? Its director says the RPG's team scanned 'nearly 80 faces for base head variations' for starters", GamesRadar+, March 20, 2024 ([article](https://gamesradar.com/why-is-dragons-dogma-2s-character-creator-so-good-its-director-says-the-rpgs-team-scanned-nearly-80-faces-for-base-head-variations-for-starters)). Read.
- Rebekah Valentine, "Dragon's Dogma 2 Devs Are Surprised Players Like To Dress Up So Much", Kotaku, July 13, 2026 ([article](https://kotaku.com/dragons-dogma-2-devs-surprised-players-dress-up-2000715277)). Read; reports an interview by Restart.run.
- Yongcheng Liu, "How to help non-professional players better customize their character faces?", Game Developer blog, August 29, 2023 ([post](https://www.gamedeveloper.com/design/how-to-help-non-professional-players-better-customize-their-character-faces-)). Read; opinion without method.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
