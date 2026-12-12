# Third-person and 3D cameras

A checklist for specifying and reviewing a camera that follows a character in 3D. Side-scroller cameras are covered in [the game-feel procedure](SKILL.md) (step 5, from Keren). Most of this page comes from one practitioner's talk and one engine write-up, so treat each item as a common problem worth checking, not a proven rule.

## Procedure

1. **Use the simplest camera the game allows.** A fixed, rail or first-person camera avoids most problems below; use a dynamic third-person camera only when the game needs one (Nesky). Design levels with the camera in mind, and check it in the tightest and the most open spaces the game has.
2. **Describe the camera relative to the character**: yaw, pitch, distance, offsets. Players think in turning left and looking up; so should the inputs. Compute the final position in one place, so rules can be debugged (Pruehs).
3. **Give every rule a priority per degree of freedom** (yaw, pitch, distance, field of view). The player's input comes first. Automatic rules wait after the player moves the camera, and never take control away for long; if they must, make sure the player already sees what they need (Nesky; Pruehs's cooldown after input).
4. **Handle obstacles.** In rough order of preference (Nesky; Pruehs):
   - keep the camera close enough that the view is rarely blocked;
   - detect obstacles early with a fan of rays to each side and orbit slowly around them;
   - when the player steers into a wall, move the camera closer rather than away;
   - give the camera a collision sphere so it never enters geometry or clips the character with its near plane;
   - mark thin obstacles (pillars, posts) as not blocking, and tell slopes from walls by their surface normal, so the camera rises over hills;
   - let each obstacle trigger one response (pull in or orbit), not both;
   - cut only as a last resort, at a safe moment, and show a landmark afterwards so players reorient.
5. **Couple pitch, distance and field of view.** Tie distance and field of view to pitch with curves, so looking up or down does not make sizes jump; other systems apply changes relative to that (Nesky; Pruehs's pitch curves).
6. **Frame what the player needs next.** Follow the character's actual movement rather than the stick, so the camera does not face walls. Show the ground ahead, landmarks and other players. At ledges and slopes, look ahead and tilt to show where the player will land; in the air, show the landing spot. Smooth or delay vertical motion on jumps. For targets: shift sideways for near ones, rotate for far ones, and keep the character from covering them (Nesky). In combat, pulling back to show attackers is one option (Pruehs).
7. **Add hints where procedure fails.** Rays see geometry, not what matters. Hint volumes placed by designers can reveal a view or guide a lost player; keep them subtle and retire them once they have done their job (Nesky; Pruehs's volumes).
8. **Input.** Offer inverted axes. Use a response curve, not a linear one, so small stick movements make fine adjustments. Gyro aiming needs continuous recentring and an off switch (Nesky).
9. **Comfort.** Limit how far the character drifts from centre. Ease rotation near angle limits rather than stopping hard. Avoid fast sweeps; when the camera must move far on its own, a cut can be gentler than a sweep. Avoid sudden field-of-view changes. Offer a field-of-view setting, a shake intensity setting and a way to turn off walking sway (Nesky). Motion sickness is common, not rare: in a lab study, 42–56% of 40 students became sick within 50 minutes of a commercial console game, and sitting versus standing and screen distance made no difference (Stoffregen and colleagues, abstract read). That is one game and one group; it supports offering settings and asking testers, not a rate for your game. Link comfort settings to `accessibility-review`.
10. **Test.** Ask testers directly about nausea; many do not mention it (Nesky). Test with people outside the team, and in every kind of space step 1 found.

## Output

Camera spec: `situation | rule | degree of freedom | priority | yields to player input for | values | what must stay visible`, plus comfort settings and the test plan.

## Worked example: *Tidewalk* gap jump

Synthetic. *Tidewalk* is a third-person island walking game. The camera orbits a pivot 1.6 m above the character's feet at 4.0 m, pitched 10° down, with a 50° vertical field of view. A level asks for a 4.5 m running jump from a cliff top to a 1.2 m wide post 3 m lower.

Working (side view, a vertical cliff face, its edge at the character's feet): at 10° the camera sits 3.94 m back and 2.29 m above the ledge. The line from the camera over the ledge reaches 3 m down at 3 × 3.94 / 2.29 ≈ 5.15 m. Anything nearer is hidden by the cliff.

**Finding 1 (calculation).** The post spans 4.5–5.7 m, so its near 0.65 m, more than half its width, is hidden at the moment the player has to decide. The default framing hides the landing (step 6).

**Finding 2 (calculation).** Tilting to 25° when a downward ray ahead of the character finds a drop (same pivot and distance) puts the camera 3.63 m back and 3.29 m up. The hidden region now ends at 3 × 3.63 / 3.29 ≈ 3.31 m, so the whole post is visible, and its near edge sits 37.7° below the camera's horizontal, inside the frame's lower edge at 50°.

**Finding 3 (rule trace).** The tilt is an automatic rule on pitch. Under step 3, it must yield if the player has just moved the camera, and it should blend in as the character nears the edge, not snap. The level brief should still say the landing must be visible from the take-off point (`level-metrics-sheet`).

## Sources (paraphrased, not quoted)

- John Nesky, "50 Game Camera Mistakes", GDC 2014 talk, drawing on Nesky's work on *Journey*. Read through a Russian written version in two parts by Stanislav Komarovsky, Habr, December 4 and 10, 2015 ([part 1](https://habr.com/en/post/272401), [part 2](https://habr.com/en/articles/272825)), not the video. A practitioner's list of problems and fixes.
- Nick Pruehs, "Six ingredients for a dynamic third person camera", Unreal Engine tech blog, April 27, 2018 ([post](https://www.unrealengine.com/tech-blog/six-ingredients-for-a-dynamic-third-person-camera)). Read in full: a studio's implementation of priority rules, pitch curves, volumes and obstacle handling; it gives few values.
- Thomas A. Stoffregen, Elise Faugloire, Ken Yoshida, Moira B. Flanagan & Omar Merhi, "Motion sickness and postural sway in console video games", *Human Factors* 50(2), 322–331, 2008 ([PubMed](https://www.pubmed.gov/18516842/)). Abstract read, not the full paper.

Evidence standards: [demands and observation](../design-critique/demands-and-observation.md), [source boundaries](../design-critique/sources.md).
