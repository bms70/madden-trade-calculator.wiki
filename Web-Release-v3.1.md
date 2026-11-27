# Web Release v3.1

**Ruleset:** v4.4 (unchanged)  
**Status:** Previous release (released November 27, 2026). Current: [[Web Release v4.0]]  
**Release theme:** Simpler draft-pick entry  
**Ruleset impact:** None. Every value and verdict is calculated exactly as in [[Web Release v3.0]].

Web Release v3.1 makes adding a Draft Pick follow the way Madden shows picks.

---

## What's New

### Draft picks in three steps

A Draft Pick now asks, in order:

1. **Timing:** Current draft, Next year, or Two years away.
2. **Round:** 1 to 7.
3. Then one of:
   - **Current draft: Pick number** (1–32), the actual pick, as Madden shows it.
   - **Next year or Two years away: Projected**, which is Early, Mid or Late. The 1st round also has **Unknown**. Rounds 4–7 need only the round.

This replaces the long Pick list (1.01–1.32, Early/Mid/Late 2nd and 3rd, the Future 1sts) and its separate Timing rules.

### How the pick is valued

| Pick | Value |
|---|---|
| Current-draft 1st | That exact slot (pick 7 = 1.07), as before |
| Current-draft 2nd or 3rd | Picks 1–10 count as **Early**, 11–21 **Mid**, 22–32 **Late** |
| Current-draft 4th–7th | One value per round |
| Future 1st | Future Early, Mid, Late or Unknown 1st |
| Future 2nd or 3rd | Early, Mid or Late |
| Future 4th–7th | One value per round |

These are the same Ruleset v4.4 values as before. Only the way you enter them has changed.

### Pick 2.14

A current pick is shown by its number, for example **Pick 2.14** (round 2, pick 14), in the calculator and in Trade History. **Whose pick** in League mode works as in v3.0.

---

## What Stayed the Same

- **Valuation:** Ruleset v4.4, byte-for-byte unchanged.
- League mode, draft-pick ownership, Trade History, and the Commissioner area.

---

## Validation

- Automated suites **all PASS**, including the Ruleset v4.4 regression (64 / 64) and 19 new pick-entry checks.
- Live launch check: **COMPLETE** (release-owner sign-off).

Records: `docs/releases/RELEASE_NOTES_v3.1.md`, `docs/validation/VALIDATION_v3.1.md`.

---

## Related Wiki Pages

- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v3.0]]
