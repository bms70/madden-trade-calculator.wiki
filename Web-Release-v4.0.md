# Web Release v4.0

**Ruleset:** v4.4 (unchanged)  
**Status:** Previous release (released November 27, 2026; followed by [[Web Release v4.5]])  
**Release theme:** League activity and trade posture FYI  
**Ruleset impact:** None. Every value and verdict is calculated exactly as in [[Web Release v3.1]].

Web Release v4.0 shows each team's situation beside the trade, and gives commissioners a view of roster moves that no submitted trade explains.

---

## What's New

### League context (FYI)

In League mode, once both teams are chosen, a **League context (FYI)** box appears below the trade.

- **Each team's label**, from its win percentage (a tie counts as half a win):
  - **Win-now:** .600 or better
  - **Bubble:** in between, and every 0-0 team
  - **Rebuilding:** .400 or worse
- **How strong it is:** *too early*, *slight*, *moderate* or *strong*. A record far from .500 counts more, and it counts more as the season goes on: nothing in weeks 1–3, building to full strength by week 9.
- **Warnings for human teams:**
  - *Win-now but giving up players for draft picks* (selling while winning)
  - *Rebuilding but taking on veterans* (buying while rebuilding): players 29 or older make up at least half of what it receives, while it gives up picks or players 25 and under.
- **Records** come from the league's current export. If the export is behind, type the right W-L-T or week into the box.

**It's information only.** It never changes a value or the verdict. When you submit, the box as shown is saved with the trade, shown in Trade History under *League context at submission*, and the commissioner's review queue flags any warning.

### Commissioner: League activity

A **League activity** panel (for example *"2 to check"*) compares the newest exports:

- **Needs a look:** players who changed teams with no submitted trade, involving a human team. Add an optional note and select **Mark handled**; **Undo** puts it back.
- **Trades to check:** a traded player that couldn't be matched to a Madden player, or that never showed up on the new team. **Choose player** lists both teams' players at the time of the trade; select the right one and **Link**.
- **Other moves:** logged trades, CPU trades, signings, releases and practice-squad moves, for reference.

Every action is recorded in the audit log.

---

## What Stayed the Same

- **Valuation:** Ruleset v4.4, byte-for-byte unchanged.
- League mode, draft-pick ownership and entry, Trade History, and the rest of the Commissioner area.

---

## Validation

- Automated suites **all PASS**: Ruleset regression 64 / 64, browser 182 / 182, Edge Functions 147 / 147, and 37 new database checks.
- Live launch check: **COMPLETE** (release-owner sign-off).

Records: `docs/releases/RELEASE_NOTES_v4.0.md`, `docs/validation/VALIDATION_v4.0.md`.

---

## Related Wiki Pages

- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v3.1]]
- [[Ruleset v5.0 Roadmap]]
