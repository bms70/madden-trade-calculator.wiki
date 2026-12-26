# Web Release v4.5

**Ruleset:** v4.4 (official, unchanged) · Ruleset v5.0 candidate in shadow testing  
**Status:** Previous release (released November 29, 2026); followed by [[Web Release v5.0]]  
**Release theme:** Player picker and Ruleset v5.0 shadow testing  
**Ruleset impact:** None for members. Every value and verdict members see is calculated exactly as in [[Web Release v4.0]].

Web Release v4.5 lets members fill a player straight from the league's latest export, and lets the commissioner see how the proposed Ruleset v5.0 would have judged each trade before the league adopts it.

---

## What's New

### Pick a player (League mode)

Once both teams are chosen, each player row has **Pick a player**. Start typing a name and choose him from the list.

- The list shows the team **giving** the player, from the league's latest export: active roster, **IR** and practice squad (**PS**).
- It fills every field except the two roles: name, position, OVR, age, dev trait, cap hit, years left, years in league and injury rating.
- **Every field stays editable.** A changed field is marked **edited**, and the commissioner's queue shows which fields were changed.
- A picked player is matched to his Madden player at once, so the commissioner doesn't have to link him later.
- Long snappers aren't listed until Ruleset v5.0 values them.

### Injury rating (League mode, optional)

Filled by the picker, or typed. It **doesn't change today's verdict**; it's one of the things being tested for Ruleset v5.0.

### Commissioner: Shadow

The proposed Ruleset v5.0 runs alongside every League trade, for the commissioner only.

- The **Shadow** panel lists trades where it and the current ruleset disagree, with what drove the difference and each asset's value under both.
- The commissioner calls each one (**v4.4 right**, **v5.0 right** or **Neither**). Those calls decide whether Ruleset v5.0 is ready: it has to be right at least as often as v4.4 over at least 15 human-vs-CPU trades (or a full season).
- The review queue flags **v5 differs** and **Hand-edited**.

---

## What Stayed the Same

- **Valuation:** Ruleset v4.4, byte-for-byte unchanged. Members see the same values and verdicts as before.
- League mode, draft picks, League context, Trade History and the rest of the Commissioner area.

---

## Validation

- Automated suites **all PASS**: Ruleset regression 64 / 64, Ruleset v5.0 candidate 87 / 87, browser 233 / 233, Edge Functions 179 / 179, and 74 new database checks.
- Live launch check: **COMPLETE** (live since November 29, 2026).

Records: `docs/releases/RELEASE_NOTES_v4.5.md`, `docs/validation/VALIDATION_v4.5.md`.

---

## Related Wiki Pages

- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v4.0]]
- [[Ruleset v5.0 Roadmap]]
