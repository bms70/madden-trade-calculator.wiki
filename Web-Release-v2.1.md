# Web Release v2.1

**Ruleset:** v4.4 (unchanged)  
**Status:** Previous release (released November 24, 2026). Current: [[Web Release v3.0]]  
**Release theme:** Commissioner team editing  
**Ruleset impact:** None. Every value and verdict is calculated exactly as in [[Web Release v2.0]].

Web Release v2.1 lets each league's commissioner manage its teams on screen.

---

## What's New for Commissioners

### Teams panel

The **Commissioner** tab has a **Teams** panel above the Review queue.

- It starts **collapsed** to one line, for example *"Teams · 32 teams, 6 human"*. Click it to open.
- Teams are grouped in **division cards**, one line per team: abbreviation, **Human / CPU**, and an **owner label**. Hover over the abbreviation for the full name.
- **Changes save automatically.** Human / CPU saves when you change it. The owner label saves when you leave the box or press Enter. Your name at the top of the Commissioner area is required.
- **After a change:**
  - The team pickers update right away.
  - The review queue's **Human to human** flag follows the new setting.
  - The audit log records **Team updated**, with what changed (for example *"NYG: CPU → Human, owner label changed"*).
- **Owner labels** are only visible in the Commissioner area.

The site owner can still reload teams from Snallabot. That replaces these settings with Snallabot's.

### Audit log

The audit log has clearer labels for team and site-owner events: Team updated, Commissioner password set, League renamed, Import secret changed.

---

## What's New for Members

Nothing changes on screen. Human-run teams are now kept up to date by the commissioner, so the team pickers mark them correctly.

---

## Other Changes

- Trades can no longer be logged from the old v1.5.0 page. Pages from v2.0 and v2.1 work.
- Scripts and styles now carry a version tag, so after an update your browser loads the new files instead of mixing old and new.

---

## What Stayed the Same

- **Valuation:** Ruleset v4.4, byte-for-byte unchanged.
- League mode, Trade History, and review, correction and reversal.

---

## Validation

- 8 automated suites, **all PASS**, including the Ruleset v4.4 regression (64 / 64).
- Live launch check: **COMPLETE** (release-owner sign-off).

Records: `docs/releases/RELEASE_NOTES_v2.1.md`, `docs/validation/VALIDATION_v2.1.md`.

---

## Related Wiki Pages

- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v2.0]]
- [[Ruleset v5.0 Roadmap]]
