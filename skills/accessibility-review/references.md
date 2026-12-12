# Reference thresholds, legal scope and pattern names

Supports steps 3, 5 and 7 of [accessibility-review](SKILL.md). These references were written for web content, broadcast television or communications law, not for game design; they are cross-checks after the demand analysis, and none certifies a game as safe or compliant.

## 1. Photosensitivity: flashes and patterns

Two widely used references define a flash the same way in outline: a pair of opposing changes in brightness (brighter then darker, or the reverse).

| Point | WCAG 2.x SC 2.3.1, "Three Flashes or Below Threshold" (Level A) | ITU-R BT.1702-3 (November 2023), broadcast television |
|---|---|---|
| Frequency | no more than three flashes in any one-second period, or else below both thresholds | a sequence is not permitted when flashes are more than three in any one second **and** cover more than 25% of the screen |
| Size | concurrent flashes no larger than 25% of any 10° field of view (W3C's example: about 341 × 256 px on a 1024 × 768 screen); test at the largest size a player can view, such as full screen | more than 25% of the screen area |
| Brightness | a change of at least 10% of maximum relative luminance, with the darker state below 0.80 | for SDR, a change of 20 cd/m² or more where the darker image is below 160 cd/m²; an HDR contrast rule above that |
| Red | transitions involving saturated red count separately | any transition to or from saturated red is potentially harmful whatever its brightness |
| Other | — | isolated single, double or triple flashes are acceptable; long flashing sequences (over about five seconds) may still pose a risk; regular stripe patterns are a separate concern |

Design-stage use:

- **Spec flashing effects with a rate, an area and a contrast**, and check the worst case: the largest the effect can appear on screen (close camera, full-screen damage flashes, lightning, explosions, strobing menus), not the typical case.
- **A safe default beats a setting.** Keep effects under three flashes per second by design; a reduce-flashing option is an addition, not the fix.
- **Measure, do not eyeball.** Analysis tools exist (W3C lists the Harding flash and pattern analyser as a related resource). Capture footage at the highest brightness and largest scale the game allows.
- **Stripes and high-contrast patterns that move** (scrolling grates, rotating spirals) are covered by BT.1702's pattern guidance as a separate risk from flashes.

## 2. Communications law in the United States (CVAA)

The Twenty-First Century Communications and Video Accessibility Act (CVAA) covers *advanced communications services* in games: in-game text and voice chat, and the interface used to reach and operate them. The FCC's waiver for video games ended on December 31, 2018, so games released after that date with such features are covered, as reported at the time. The FCC's consumer guide (last reviewed April 2025) says these features must be accessible and usable by people with disabilities unless that is not achievable; examples it gives include text-to-speech for chat and speech-to-text for voice chat. Non-communication parts of a game are outside it.

Use: if a design adds chat, flag it for the producer and legal review early, and include chat and its menus in the demand review. This note is not legal advice, and other regions have their own laws.

## 3. Pattern vocabulary: AbleGamers APX

AbleGamers' Accessible Player Experiences (APX) is a set of 22 open design patterns, built from player feedback and organised around barriers rather than diagnoses. Each pattern states a problem, why it matters, and broad directions for solutions. It has two groups:

- **Access** (sending input and receiving information): Second Channel, Flexible Text Entry, Clear Text, Leave It There, Same Controls But Different, Improved Precision, Do More With Less, Flexible Displays, Personal Interface, Flexible Controllers, Distinguish This From That, Clear Channels.
- **Challenge** (adding flexibility to challenge rather than removing it): Moderation In All Things, House Rules, Bypass, Undo Redo, Helping Hand, Training Ground, Play Alongside, Slow It Down, Total Recall, Save Early, Save Often.

Use the names as a cross-check after the demand inventory: for each barrier, ask which pattern addresses it, and read that pattern's own page before proposing a solution from it. Only the pattern names and the group descriptions were reviewed for this note.

## Sources (paraphrased, not quoted)

- W3C, "Understanding Success Criterion 2.3.1: Three Flashes or Below Threshold", WCAG 2.2 ([page](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html)): rule, thresholds, the 10° field example, its basis in broadcast specifications.
- ITU-R, Recommendation BT.1702-3, "Guidance for the reduction of photosensitive epileptic seizures caused by television", November 2023 ([pdf](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1702-3-202311-I!!PDF-E.pdf)): flash, red-flash, area and pattern limits for broadcast. Full text reviewed. It does not address games.
- US Federal Communications Commission, "Accessibility of Communications in Video Games", consumer guide, last reviewed April 22, 2025 ([pdf](https://www.fcc.gov/sites/default/files/Accessibility-of-Communications-in-Video-Games.pdf)); Alissa McAloon, "CVAA accessibility rules come into effect for games as FCC waiver expires", *Game Developer*, January 3, 2019 ([article](https://www.gamedeveloper.com/disciplines/cvaa-accessibility-rules-come-into-effect-for-games-as-fcc-waiver-expires)).
- AbleGamers, Accessible Player Experiences ([site](https://accessible.games/apx)): pattern names, groups and structure.
