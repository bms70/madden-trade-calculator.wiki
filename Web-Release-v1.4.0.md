# Web Release v1.4.0

**Release Theme:** Trade History, Administration & UX  
**Web Release:** v1.4.0  
**Ruleset:** v4.2  
**Ruleset impact:** None  
**Status:** Released — current production baseline (frozen)

Web Release v1.4.0 expands the Madden League Trade Calculator with clearer trade-side terminology, accepted-trade logging, persistent Trade History, protected administrative maintenance, and Light/Dark appearance modes.

Ruleset v4.2 is unchanged.

For step-by-step use, see [[Using the Calculator]].

---

## Release Goal

v1.4.0 begins turning the calculator into a persistent trade-record system without changing how trades are valued.

The release delivered:

- Clearer User Team / CPU Team terminology
- Explicit accepted-trade logging
- Persistent Trade History
- Frozen historical evaluations
- Password-protected administrative maintenance
- Accountable logical trade deletion
- Audit records
- Light and Dark mode
- Regression and release validation

---

## Ruleset Boundary

Web Release v1.4.0 does **not** change:

- Player valuation
- Draft Pick valuation
- Package-quality compression
- Player acquisition protection
- Draft-only protection
- FAIR windows
- Verdict thresholds
- Suggested Correction logic
- Trade Intelligence calculation logic
- Full-precision calculation requirements

These behaviors remain governed by Ruleset v4.2.

---

# User Experience

## User Team / CPU Team

User-facing trade terminology changed from:

- Team A Receives
- Team B Receives

to:

- **User Team Receives**
- **CPU Team Receives**

This terminology is used throughout trade entry, package totals, results, Trade Intelligence, Suggested Correction, Trade History, and historical trade detail.

Internal Side A / Side B identifiers remain in the code (A = User Team, B = CPU Team) so the presentation change did not alter calculation logic.

## Application Tabs

- Calculator
- How to Use
- Rules
- Trade History
- Admin

The header contains the **Dark mode / Light mode** toggle and **Clear trade**.

---

# Accepted Trade Logging

## Accept & Log Trade

After a complete trade evaluation, the calculator provides **Accept & Log Trade**.

Calculating a hypothetical trade alone does not create a historical record.

The workflow is:

1. Build the trade.
2. Review the verdict, Adjusted Values, Trade Analysis, and Suggested Correction.
3. Select **Accept & Log Trade** once the trade has actually been accepted.
4. Confirm **"Log this trade as accepted?"** with **Accept & Log** (or **Cancel**).
5. The frozen snapshot is saved, and the status line confirms the new Trade Number (for example, *"Trade #12 accepted and logged."*).

> **Maintenance note:** the original v1.4.0 build saved immediately without the planned confirmation prompt. A post-release maintenance change added the inline Cancel / Accept & Log confirmation. Editing the trade while it is open closes it. Ruleset impact: none.

The button is disabled when:

- The trade is incomplete (verdict is ADD ASSETS)
- Trade storage is unavailable
- A save is already in progress
- The current calculator state is unchanged since the last successful log (duplicate-state protection)

Any completed verdict may be logged, including FAIR, QUESTIONABLE, UNFAIR, and LEAGUE-BREAKING.

Logging a trade indicates that the transaction was accepted. It does not override or modify the calculator verdict.

If saving fails, no historical record is created and the status line says so.

---

# Historical Trade Snapshot

Every accepted trade receives:

- A unique **Trade UUID** (internal identifier)
- A stable, sequential **Trade Number** (shown as *Trade #N*)

The stored snapshot preserves:

## Record Metadata

- Trade UUID and Trade Number
- Acceptance date/time
- Web Release version
- Ruleset version

## User Team Receives / CPU Team Receives

For each asset:

- Asset type
- Original inputs (name, pick, timing, OVR, age, position, dev trait, cap hit, years left, years in league, current and projected role)
- Individual calculated value

## Evaluation

- Raw package values
- Adjusted package values
- Adjusted gap
- Verdict
- Evaluation path (`DIRECTIONAL`, `POSITIVE_PLAYER_TIE`, `NO_ELIGIBLE_PLAYER`, or `DRAFT_ONLY`)
- Protection tier (`STANDARD`, `CORNERSTONE`, or `ELITE_QB`) for directional trades
- Required Target and FAIR Maximum for directional trades
- All seven Trade Intelligence reads
- Suggested Correction

---

## Frozen Evaluation

Historical trade records are snapshots.

An old trade preserves the evaluation produced when the trade was accepted.

A future Web Release or Ruleset must not silently rewrite that original historical result.

Historical Trade History data is descriptive and does not automatically alter current valuation logic.

---

# Trade History

The public **Trade History** tab lists active accepted trades, newest first.

## History Summary

Each record shows:

- Trade Number
- Acceptance date/time
- Verdict
- User Team package summary
- CPU Team package summary
- Web Release and Ruleset
- **View Trade**

## Full Trade Detail

**View Trade** opens the complete frozen snapshot. It does not recalculate the trade from the current calculator.

Public users may view historical records.

Public users may not edit a logged trade, change its values, verdict, or timestamp, delete it, or modify its audit history.

---

# Persistent Storage

v1.4.0 stores Trade Records and Audit Events in a **Supabase** (PostgreSQL) backend.

Historical records survive page refresh, browser restart, and later visits.

- Trade Records and Audit Events are separate tables.
- Trade Numbers come from a database identity sequence, so a deleted Trade Number is never reused.
- Public access is limited to reading active (not deleted) Trade Records.
- Writes go through protected backend (Edge) functions.

Schema and functions are version-controlled under `supabase/` in the repository.

---

# Administration

## Admin Area

Administrative maintenance is contained within the password-protected **Admin** tab.

The public calculator does not require an account.

Public users may calculate trades, accept and log trades, view Trade History, and view historical trade details.

Administrative authorization is required for Active Trades, Delete Trade, and the Audit Log.

## Authentication Model

v1.4.0 intentionally does not introduce individual user or administrator accounts.

- Administrative access uses a shared administrator password, verified by a protected backend function.
- Successful verification returns a temporary signed session that expires after **30 minutes**. The expiration time is shown in the Admin header.
- The session is held in browser memory only. **Lock Admin** or a page reload returns Admin to the locked state.
- Possession of the shared password does not verify a particular person's identity.

---

# Trade Deletion

Only an authorized administrative session may delete an accepted trade.

Workflow:

1. Unlock Admin.
2. Find the trade in **Active Trades** and select **Delete Trade**.
3. Review the confirmation panel (*"Delete Trade #N?"*).
4. Enter **Administrator Name** (required, up to 200 characters, cannot be blank).
5. Optionally enter **Deletion Reason** (up to 1,000 characters), for example *"Duplicate trade"* or *"Logged in error"*.
6. Select **Confirm Delete**, or **Cancel**.

## Deletion Behavior

Deletion is **logical**, not physical. After a successful deletion:

- The trade disappears from public Trade History.
- The original accepted Trade Record, UUID, Trade Number, and frozen evaluation are preserved.
- The Trade Number is never reused.
- Exactly one `TRADE_DELETED` Audit Event is created.

Deletion and Audit creation run as one atomic database operation. If the Audit Event cannot be created, the trade stays active.

---

# Audit Log

Every successful deletion creates a retained Audit Event containing:

- Audit Event UUID
- Original Trade UUID
- Original Trade Number
- Action: `TRADE_DELETED`
- Date/time
- Administrator Name (self-reported)
- Deletion Reason when supplied

Audit Events are read-only through the application, visible only in the unlocked Admin area, and retained after the trade is removed from public history.

---

# Light and Dark Mode

The header toggle switches between Light and Dark mode. The preference is stored locally in the browser where supported and restored on later visits.

Theme switching does not change calculator inputs, valuation results, verdicts, Trade Intelligence, Trade Records, Admin authorization, or Audit Events.

---

# Testing and Release Validation

v1.4.0 passed its release gate against Ruleset v4.2:

- Automated Ruleset v4.2 scenario regression: **24 / 24 PASS**
- Excel/Web scenario parity: **17 / 17 PASS**
- Desktop Excel recalculation: **COMPLETE** (release-owner sign-off)
- v1.4.0 integration validation: **PASS**
- Security/source review: **PASS**
- Desktop/mobile browser smoke: **COMPLETE** (release-owner sign-off)
- Final technical gate: **PASS**

Release-candidate validation also corrected stale visible metadata in the Ruleset v4.2 Excel reference workbook. No valuation formulas changed.

Records:

- `docs/releases/RELEASE_NOTES_v1.4.0.md`
- `docs/validation/REGRESSION_REPORT_v1.4.0_RULESET_v4.2.md`
- `docs/validation/FINAL_CROSS_FILE_AUDIT_v1.4.0.md`

---

# Post-release Maintenance

A later structural refactor split the browser source into `styles.css`, `theme.js`, `valuation.js`, `calculator-ui.js`, `trade-history.js`, and `admin.js`. It has been merged to `main`.

It does not create a new Web Release or Ruleset and does not intentionally change behavior.

Record: `docs/validation/REFACTOR_AUDIT_v1.4.0.md`

---

# GitHub Work Items

v1.4.0 work was tracked through:

- **#3:** User Team / CPU Team terminology
- **#4:** Accept & Log Trade
- **#5:** Public Trade History and frozen detail view
- **#6:** Persistent Trade History and Audit storage
- **#7:** Password-protected Admin
- **#8:** Admin Trade Deletion and Audit Log
- **#9:** Ruleset v4.2 Regression and Release Validation
- **#10:** Documentation and Release Records

---

# Explicitly Out of Scope

v1.4.0 does not include:

- Individual user or administrator accounts
- Account registration
- Owner/Admin account hierarchy
- Verified administrator identity
- League imports
- Roster synchronization
- Actual league-team selection
- Automated transaction imports
- Comparable-trade recommendations
- Historical market calibration
- Automatic historical influence on valuation
- Ruleset v5.0
- Any new valuation rule

---

# Future Compatibility

The Trade History data model is designed so it can later contribute to a broader League Transaction Ledger.

v1.4.0 provides only the initial Trade History foundation. It is **not** the completed League Transaction Ledger.

---

# Release Identification

**Web Release v1.4.0 | Ruleset v4.2**

The Web Release number describes the application.

The Ruleset number describes the governing trade-valuation framework.

---

# Related Wiki Pages

- [[Home]]
- [[Using the Calculator]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Development]]
- [[Architecture]]
- [[Ruleset v5.0 Roadmap]]
