# Web Release v2.0

**Ruleset:** v4.4 (unchanged)  
**Status:** Previous release (released November 22, 2026; followed by [[Web Release v2.1]] on November 24, 2026)  
**Release theme:** League mode  
**Ruleset impact:** None. Every value and verdict is calculated exactly as in [[Web Release v1.5.0]].

Web Release v2.0 turns the calculator into a league tool. Members submit agreed trades to their league, and each league's commissioner reviews them. The practice calculator stays for trying trades.

---

## What's New for Members

### Practice or League

A **Practice / League** switch sits above the calculator.

- **Practice** (the default) is for trying trades. **It no longer logs anything.**
- **League:** type your league's name and select **Enter**. Your commissioner gives you the name. Then choose **Your team** and the **Other team**. Human-run teams are marked.

With both teams chosen, the headings, the verdict line and Trade Analysis show the team names instead of "User Team" and "CPU Team".

### Submit to League

Once a trade is agreed, select **Submit to league**, enter your name and an optional note, and select **Submit**.

- The trade is logged right away as **Unreviewed**.
- A trade that isn't FAIR can still be submitted. You'll see a warning, and it's flagged for the commissioner.

### Trade History

Trade History now shows **only your league's trades**, each with a badge:

| Badge | Meaning |
|---|---|
| **Unreviewed** | Waiting for the commissioner |
| **Reviewed** | Checked by the commissioner |
| **Corrected** | The commissioner fixed the values; **Show original submission** shows what was first submitted, and why it changed |
| **Pre-league** | Logged before league mode |

Reversed trades are no longer listed. Trade History can only be opened by entering a league.

---

## What's New for Commissioners

The **Commissioner** tab replaces Admin.

- **Sign-in:** each league has its **own password** instead of one shared Admin password. A session lasts 30 minutes and works only for that league. After 5 wrong passwords, sign-in is blocked for 15 minutes.
- **Review queue:** Unreviewed trades, oldest first. They're flagged when the verdict isn't FAIR, when both teams are human, or when a trade looks like a duplicate.
- **Mark reviewed**, with an optional comment.
- **Correct:**
  - Opens the trade in the calculator. Edit the assets and v4.4 re-runs.
  - **Save correction** needs a reason.
  - Both the original and the corrected version are kept.
- **Reverse**, with a reason. The trade leaves Trade History but stays in the audit log.
- **All trades** and the league's **Audit log**.

Leagues, teams, and commissioner passwords are managed by the site owner.

---

## What Stayed the Same

- **Valuation:** the Ruleset v4.4 engine is byte-for-byte unchanged, and every parity scenario gives the same result as v1.5.0.
- The Rules tab's valuation content, the Excel reference and the member guide.
- Light and Dark mode.

---

## Validation

- 7 automated suites, **421 checks, all PASS**, including the Ruleset v4.4 regression (64 / 64).
- Live launch and smoke test: **COMPLETE** (release-owner sign-off).

Records: `docs/releases/RELEASE_NOTES_v2.0.md`, `docs/validation/VALIDATION_v2.0.md`.

---

## Related Wiki Pages

- [[Using the Calculator]]
- [[Releases]]
- [[Ruleset v5.0 Roadmap]]
- [[Web Release v1.5.0]]
