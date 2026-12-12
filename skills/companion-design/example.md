# Worked example: *Burr* in *Bramblewick*

Synthetic. *Bramblewick* is the 2D side-view platformer used across this library: the hero runs at 6 m/s and plants seeds that grow temporary leaf platforms. Pillars: *Plan, then move*; *Growth is temporary*; *Kind failure*. No numbers here were measured.

**Proposal.** Burr, a hedgehog who belonged to the hero's grandmother, follows the hero through the garden. Burr walks at 4 m/s on the ground and cannot stand on leaves. Exit gates open only when Burr sniffs them. When the hero stands still for 3 s near moss, Burr plants a seed there. In about one room in four, Burr gets snagged on thorns and the hero must cut it free.

## 1–2. Job and power

- **Play:** opens gates; plants seeds. **Story:** the grandmother's garden and the hero's memories of her.
- **Could the hero do it alone?** Gates: yes, without the rule that only Burr opens them, so that job exists only to make Burr needed. Planting: yes, it is the hero's core verb.
- **Power and vulnerability:** weaker than the hero; can be snagged.

## 3. Burden

A typical room: the hero's route is 36 m, including a 9 m leaf crossing Burr cannot use. Burr's ground route under the crossing is 54 m.

| Burden | When | Cost to the player | Decision | Lever |
|---|---|---|---|---|
| Waiting at the gate | every room with a leaf crossing | hero 36 / 6 = 6 s, Burr 54 / 4 = 13.5 s, so about 7.5 s of waiting per room; over 40 such rooms, about 5 minutes | remove | Burr rides in the hero's satchel on leaves, or burrows and comes up at the gate |
| Thorn snags | about 1 room in 4 | a rescue chore with no decision in it, against *Kind failure* | limit | Burr curls up and rolls free after 2 s, with a squeak |

**Finding 1 (calculation).** The gate rule turns Burr's slower route into waiting on every crossing. The satchel keeps Burr present; burrowing is a rule bend (step 5).

## 4. Never take from the player

**Finding 2 (rule trace).** Auto-planting takes the game's central decision, where and when growth happens, away from the player, against *Plan, then move*. Replace it with a complement: Burr turns and sniffs toward moss within throw range. That gives information, not an action, and matches the camera cue in the [game-feel example](../game-feel/example.md).

## 5. Rule bends

| Bend | Burden removed | Where it shows | Accepted? |
|---|---|---|---|
| Burr burrows and comes up at the gate | waiting | a hedgehog digging through the stone floor of a greenhouse room | no in stone rooms; use the satchel there |
| Burr cannot be hurt | rescue | nowhere, if thorns only make Burr curl up | yes |

## 6–8. Presence, voice, consistency

- **Presence:** Burr trots a little ahead of the hero in the direction of travel, so it is on screen when the player plans. It noses at flowers on a cooldown so it does not repeat every few seconds.
- **Voice:** squeaks and sniffs, no words. An animal that does not speak sets modest expectations of its understanding, which suits a companion whose job is now information and company.
- **Consistency:** the original Burr chose where to plant, which suggests an understanding of the puzzles that a squeaking hedgehog shows nowhere else. The revised Burr only notices things, which fits an animal.

**Finding 3 (judgement, to test).** With the gate rule gone, Burr's play value is the moss sniffing alone. Whether players value that, or see Burr as decoration, is a playtest question. If decoration, consider a second complement, such as Burr finding the seeds hidden in a room.

## 9. Tests

In a 10-room build, record seconds spent waiting for Burr, times the player planted where Burr sniffed versus elsewhere, and what players say about Burr unprompted. Compare a build without Burr for completion time and for how players describe the garden.
