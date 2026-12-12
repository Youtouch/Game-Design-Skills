# Measurement choices: sample size, iteration, questionnaires

Use this reference when a playtest plan has to choose how many sessions to run, whether to change the build between sessions, or which rating scale to use, and when a report is tempted to read "nobody hit it" or a score change as a finding. Sources and what was reviewed are listed at the end. Worked numbers are original and reproducible.

## 1. What a small sample can and cannot show

The common problem-discovery model (Nielsen and Landauer; restated by Faulkner, 2003) says that if each participant independently has probability `p` of running into a given problem, the chance that `n` participants show it at least once is `1 − (1 − p)^n`. It is a model of *seeing a problem at least once*, not of measuring how common it is.

| Problem affects… | 3 sessions | 5 sessions | 8 sessions | 10 sessions |
|---|---|---|---|---|
| 1 player in 10 (`p` = 0.1) | 27% | 41% | 57% | 65% |
| 3 players in 10 (`p` = 0.3) | 66% | 83% | 94% | 97% |

So a problem that one player in ten meets goes unseen in five sessions more often than not (0.9⁵ ≈ 0.59). Seeing it with 90% probability needs about 22 sessions (ln 0.1 / ln 0.9 ≈ 21.9).

Consequences for planning and reporting:

- **Absence is weak evidence.** "Nobody hit it in six sessions" is compatible with a problem that one player in ten meets (unseen with probability 0.9⁶ ≈ 0.53). Report it as "not observed in N sessions", never "not a problem".
- **`p` is unknown and differs per problem and per participant profile.** Rare-but-severe problems (a participation blocker for one input method, a soft-lock on an unusual route) have small `p` in a general sample; recruit for them or check them by rule trace instead of waiting for them to appear.
- **"Five testers find 85% of problems" is not a law.** Faulkner tested 60 users on one task and drew random subsets: some five-person groups found 99% of the problems, others 55%; the worst ten-person group still found 80%, the worst twenty-person group 95%. The spread, not the average, is the planning risk.
- **Counts from small samples rank poorly.** With six testers, 2/6 versus 1/6 does not establish which problem is more common. Prioritize by consequence and mechanism; use frequency with its denominator.

## 2. Iterating between sessions (RITE)

RITE (Rapid Iterative Testing and Evaluation) was described by Microsoft Games User Research staff using the *Age of Empires II* tutorial: the team changed the build as soon as a problem and a clear fix were identified, sometimes after a single participant, and used the following participants to check that the fix worked. Medlock et al. (2002) sort each issue into four kinds: obvious cause with a quick fix (fix now); obvious cause but a slow fix (start now); no obvious cause (gather more data); possibly caused by the test setup (gather more data).

Their single case reports six iterations across sixteen participants new to real-time strategy games, fixes for 30 of 31 identified problems, and 6 of 36 fixes that needed a second fix. That is a developer-reported case, not a comparison against fixed-batch testing.

Use RITE when all of these hold (the authors' preconditions, paraphrased): the team agrees in advance on the tasks every participant must complete; changes can be made within hours or by the next session; decision makers watch sessions and review each one; there are enough later participants to verify fixes; and an experienced researcher judges which issues are obvious.

Cautions, several of which the authors raise themselves:

- Changing the build between participants trades away comparability. Do not pool before-and-after sessions into one frequency, and do not use RITE when the question is "how common is this?" or "which version is better?".
- A fix that is not observed failing in the next few sessions is not proven: the table above applies to verification too.
- Several changes at once cannot be separated afterwards; see [outcome interpretation](outcome-interpretation.md).
- Acting on one observation suits obvious usability faults (a mislabelled control). It does not suit experience hypotheses (pacing, tension), which need comparable sessions.

## 3. Rating scales and questionnaires

A rating can add a standardized participant report to observation. It does not diagnose a cause, and a handful of ratings does not measure enjoyment. Decide first whether a rating can change the decision; often a neutral interview question does more.

When a scale is used:

1. **Name the construct** you need (control, challenge, competence, immersion, overall satisfaction) and pick an instrument with published validation evidence for it. A homemade item measures whatever its wording suggests to each player.
2. **Use the instrument as validated.** Report its name, version, the items or subscales used, wording changes, translation, and when it was given (immediately after play or later). Cherry-picked items or reworded scales lose the validation evidence.
3. **Check the evidence for the structure you plan to report.** Subscale scores rely on the subscales being distinct.
4. **Keep small-sample scores descriptive.** With a few participants, report the individual responses or the range beside the median; a change from 3.1 to 3.4 across two builds of six testers each is not evidence of a better build without an appropriate comparison and uncertainty estimate.
5. **Do not compare scores across instruments, versions, or administration timing** as if they were one scale.

Instruments with published validation work (check current versions before use):

| Instrument | What it covers | Evidence reviewed and caveats |
|---|---|---|
| PENS (Player Experience of Need Satisfaction; Ryan, Rigby & Przybylski, 2006) | competence, autonomy, relatedness, intuitive controls, presence/immersion; 21 items | Johnson, Gardner & Perry (2018), N = 573 students: a four-factor solution fitted better than five, with competence and intuitive controls loading together; three items removed. The authors judge PENS reasonable but recommend treating those two as one construct. |
| GEQ (Game Experience Questionnaire), core module | seven proposed components, 33 items | Johnson, Gardner & Perry (2018), N = 552: the seven-factor structure was not supported; a five-factor revision with eight items removed fitted acceptably only after added error covariances. Negative affect, tension, and challenge overlapped. Treat published GEQ subscale scores with caution. Law, Brühlmann & Mekler (2018) is, by its title, a systematic review and validation study of the GEQ; it was located but not read for this pass, so its findings are not summarised here. |
| PXI (Player Experience Inventory; Vanden Abeele et al., 2020) | five functional consequences (ease of control, challenge, progress feedback, goals and rules, audiovisual appeal) and five psychosocial consequences (meaning, immersion, mastery, curiosity, autonomy); 30 items, 3 per construct | Seven studies: expert card sorts (64 games-user-research experts in total) and factor analyses on 529 survey responses, plus a 40-player experiment for criterion validity. The authors report mostly young adult male samples, a measurement difference between delayed-recall and immediate post-play data, and no test against player behaviour. Relatedness and narrative are not covered. |
| GUESS (Game User Experience Satisfaction Scale; Phan, Keebler & Chaparro, 2016) and GUESS-18 (Keebler et al., 2020) | nine satisfaction constructs: usability/playability, narratives, play engrossment, enjoyment, creative freedom, audio aesthetics, personal gratification, social connectivity, visual aesthetics | Full form 55 items, about 10–15 minutes; GUESS-18 uses two items per construct, about 3–5 minutes, for repeated administration. The short-form authors call for checks across more games and player types. |

These instruments ask about experience in general terms. None of them shows which design element produced a score; pair them with observation and the rival explanations already in the plan.

## Exercise and explained answer

Synthetic scenario: a team ran five sessions; nobody got stuck at the bridge, and the mean "challenge" rating on four homemade items rose from 3.2 to 3.6 after a tuning change (two different groups of five). The team concludes the bridge is fine and the change made the game more challenging.

Five sessions without a sighting leave a 10%-of-players problem unseen with probability 0.9⁵ ≈ 0.59, so "fine" is too strong; say "not observed in five sessions" and, if the bridge is critical, check it by rule trace or a targeted session. The rating change comes from unvalidated items, two small different groups, and no uncertainty estimate; it cannot separate the tuning change from group differences. Report both groups' individual ratings and what players did at the tuned section, and if challenge matters to the decision, use a validated challenge scale with a comparison designed for it.

## Sources (paraphrased, not quoted)

- Laura Faulkner, "Beyond the five-user assumption: Benefits of increased sample sizes in usability testing", *Behavior Research Methods, Instruments, & Computers* 35, 379–383, 2003 ([doi](https://doi.org/10.3758/BF03195514)). Abstract reviewed: 60 users, random subsets; the ranges quoted above. The discovery formula is the Nielsen–Landauer model as restated in practitioner summaries of the paper.
- Michael C. Medlock, Dennis Wixon, Mark Terrano, Ramon Romero & Bill Fulton, "Using the RITE method to improve products: a definition and a case study", Usability Professionals Association conference, Orlando, 2002 ([pdf](https://jpattonassociates.com/wp-content/uploads/2015/04/rite_method.pdf)). Full paper reviewed: definition, issue categories, preconditions, case figures, and the authors' discussion of criticisms.
- Daniel Johnson, M. John Gardner & Ryan Perry, "Validation of two game experience scales: The Player Experience of Need Satisfaction (PENS) and Game Experience Questionnaire (GEQ)", *International Journal of Human-Computer Studies* 118, 38–46, 2018 ([doi](https://doi.org/10.1016/j.ijhcs.2018.05.003)). Accepted manuscript reviewed: samples, factor analyses, recommendations, limits (students; players rating games they enjoy).
- Vero Vanden Abeele, Katta Spiel, Lennart Nacke, Daniel Johnson & Kathrin Gerling, "Development and validation of the player experience inventory: A scale to measure player experiences at the level of functional and psychosocial consequences", *International Journal of Human-Computer Studies* 135, 2020 ([repository record](https://lirias.kuleuven.be/2947937)). Author version reviewed: constructs, studies, limitations.
- Mikki H. Phan, Joseph R. Keebler & Barbara S. Chaparro, "The development and validation of the Game User Experience Satisfaction Scale (GUESS)", *Human Factors* 58(8), 1217–1247, 2016. Abstract record reviewed. Joseph R. Keebler, William J. Shelstad, Dustin C. Smith, Barbara S. Chaparro & Mikki H. Phan, "Validation of the GUESS-18", *Journal of Usability Studies* 16(1), 49–62, 2020 ([pdf](https://core.ac.uk/download/387913711.pdf)). Paper reviewed for constructs, item counts, completion times, and future work.
- Effie L.-C. Law, Florian Brühlmann & Elisa D. Mekler, "Systematic Review and Validation of the Game Experience Questionnaire (GEQ): Implications for Citation and Reporting Practice", CHI PLAY 2018, 257–270 ([doi](https://doi.org/10.1145/3242671.3242683)). Bibliographic record only; not read in this pass.
