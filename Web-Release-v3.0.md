# Web Release v3.0

**Ruleset:** v4.4 (unchanged)  
**Status:** Previous release (released November 27, 2026). Current: [[Web Release v3.1]]  
**Release theme:** Draft-pick ownership and snapshot review  
**Ruleset impact:** None. Every value and verdict is calculated exactly as in [[Web Release v2.1]].

Web Release v3.0 makes draft picks follow trades. The league knows who owns every pick, and submitted trades move picks to their new teams automatically.

---

## What's New for Members

### Whose pick

When you add a **Draft Pick** in League mode, there's a new field: **Whose pick**.

- It lists the picks the **giving team** owns for that round and year, for example **2029 2nd · own** or **2029 2nd · via KC** (a pick that team got from Kansas City).
- If only one pick fits, it's chosen for you.
- If the team owns none, the field says so, for example *"OMH has no 2029 2nd pick"*.
- **Submit to league** waits until every pick is chosen, and the reason is shown next to the button.

The pick, timing and value work exactly as before. **Whose pick** only records which actual pick changes hands.

### Picks move with the trade

- When a trade is submitted, its picks **move to the new teams right away**.
- If the commissioner **reverses** the trade, the picks move back.
- A commissioner **correction** moves the old picks back and applies the corrected ones.

Practice mode is unchanged.

---

## What's New for Commissioners

### Draft picks panel

A collapsible **Draft picks** panel, for example *"current draft 2028 · 4 picks moved"*:

- Choose a **draft year** and **round** to see who owns each pick. Picks that have changed hands are underlined.
- **Move a pick by hand** for a trade made outside the calculator: choose the new owner and it saves (your name is required). It's recorded in the audit log as **Pick moved**.
- **Draft complete:** after the draft, the used picks are retired, next year becomes the current draft, and a new year is added. It asks you to confirm first. A hint appears when the newest export shows a new season.
- A reversal or correction is refused if one of its picks has been traded again since. Undo the later trade first.

### Exports panel

A collapsible **Exports** panel lists the newest Snallabot exports: season and week, when it arrived, rosters received, players, free agents, and **Healthy** or what's wrong. **Mark current** records which export the league is on (audited).

---

## At Launch

Every team started owning its own picks for the 2028, 2029 and 2030 drafts. Picks in trades logged before v3.0 (trades #12 and #15) were applied automatically. Trades made only in Madden, outside the calculator, need the commissioner to move their picks by hand.

---

## What Stayed the Same

- **Valuation:** Ruleset v4.4, byte-for-byte unchanged.
- League mode, Trade History, review, correction and reversal, and the Teams panel.

---

## Validation

- 13 automated suites, **all PASS**, including the Ruleset v4.4 regression (64 / 64) and 64 new draft-pick and export database checks.
- Live launch check: **COMPLETE** (release-owner sign-off).

Records: `docs/releases/RELEASE_NOTES_v3.0.md`, `docs/validation/VALIDATION_v3.0.md`.

---

## Related Wiki Pages

- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v2.1]]
- [[Ruleset v5.0 Roadmap]]
