# Web Release v1.4.0

**Release Theme:** Trade History & UX Clarity  
**Target Web Release:** v1.4.0  
**Ruleset:** v4.2  
**Status:** Planned / Development Preparation

Web Release v1.4.0 expands the Madden League Trade Calculator with clearer trade-side terminology, accepted-trade logging, persistent Trade History, and protected administrative maintenance.

Ruleset v4.2 remains unchanged.

---

## Release Goal

v1.4.0 begins turning the calculator into a persistent trade-record system without changing how trades are valued.

The release focuses on:

- Clearer User Team / CPU Team terminology
- Explicit accepted-trade logging
- Persistent Trade History
- Frozen historical evaluations
- Password-protected administrative maintenance
- Accountable trade deletion
- Audit records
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

User-facing trade terminology will change from:

- Team A Receives
- Team B Receives

to:

- **User Team Receives**
- **CPU Team Receives**

This terminology will be used consistently throughout:

- Trade entry
- Package totals
- Results
- Verdict explanations
- Trade Intelligence
- Suggested Correction
- Trade History
- Historical trade details

Existing Side A / Side B identifiers may remain internally so the presentation change does not unnecessarily alter calculation logic.

---

# Accepted Trade Logging

## Accept & Log Trade

After a complete trade evaluation, the calculator will provide:

**Accept & Log Trade**

Calculating a hypothetical trade alone will not create a historical record.

The intended workflow is:

1. Build the trade.
2. Calculate the trade.
3. Review the verdict and Trade Intelligence.
4. Select **Accept & Log Trade**.
5. Confirm the action.
6. Store a frozen historical snapshot.

Incomplete trades cannot be logged.

Any completed verdict may be logged, including:

- FAIR
- QUESTIONABLE
- UNFAIR
- LEAGUE-BREAKING

Logging a trade indicates that the transaction was accepted. It does not override or modify the calculator verdict.

---

## Acceptance Confirmation

Before a trade is stored, the application will ask for explicit confirmation.

Example:

> **Log this trade as accepted?**
>
> The current trade details, calculator result, and Ruleset v4.2 evaluation will be saved to Trade History.

Controls:

- Cancel
- Accept & Log

---

# Historical Trade Snapshot

Every accepted trade will receive a unique Trade ID.

The historical record will preserve:

## Record Metadata

- Trade ID
- Acceptance date/time
- Web Release version
- Ruleset version

## User Team Receives

- Assets
- Original applicable inputs
- Individual calculated values

## CPU Team Receives

- Assets
- Original applicable inputs
- Individual calculated values

## Evaluation

- Raw package values
- Adjusted package values
- Adjusted gap
- Original verdict
- Evaluation/protection path
- Applicable target/window information
- Trade Intelligence
- Suggested Correction where applicable

---

## Frozen Evaluation

Historical trade records are snapshots.

An old trade will preserve the evaluation produced when the trade was accepted.

A future Web Release or Ruleset must not silently rewrite that original historical result.

Historical Trade History data is descriptive and must not automatically alter current valuation logic.

---

# Trade History

The application will add a public **Trade History** view.

## History Summary

Each active record should show:

- Trade ID
- Acceptance date/time
- Verdict
- User Team package summary
- CPU Team package summary
- View Trade control

Newest trades display first by default.

---

## Full Trade Detail

Opening a historical record should display its complete frozen snapshot.

Public users may view historical records.

Public users may not:

- Edit a logged trade
- Change its values
- Change its verdict
- Change its timestamp
- Delete it
- Modify its audit history

---

# Persistent Storage

v1.4.0 introduces persistent storage for Trade History and administrative audit records.

Historical records must survive:

- Page refresh
- Browser restart
- Later visits to the application

Trade records and Audit records should remain separate data types.

Trade IDs and Audit Event IDs should remain stable after creation.

Deleted Trade IDs must never be reused.

---

# Administration

## Admin Area

Administrative maintenance will be contained within a password-protected **Admin** area.

The public calculator does not require an account.

Public users may:

- Calculate trades
- Accept and log trades
- View Trade History
- View historical trade details

Administrative authorization is required for:

- Delete Trade
- Audit Log
- Protected Trade History maintenance

---

## Authentication Model

v1.4.0 intentionally does not introduce individual user or administrator accounts.

Administrative access uses a shared administrator password.

Successful password entry unlocks an administrative session.

The system should not claim that possession of the shared password verifies a particular person's identity.

The administrative session must provide a way to end or lock the session.

---

# Trade Deletion

Only an authorized administrative session may delete an accepted trade.

Deletion requires a separate confirmation step.

The confirmation requires:

## Administrator Name

- Required
- Free-form
- Cannot be blank or whitespace-only
- Stored with the Audit event
- Treated as self-reported rather than verified identity

## Deletion Reason

Optional free-form field.

Suggested reasons may include:

- Duplicate trade
- Logged in error
- Trade was not accepted
- Other

---

## Deletion Behavior

After a successful deletion:

- The trade disappears from public Trade History.
- Its Trade ID remains reserved.
- The Trade ID is never reused.
- An Audit event remains.

Deletion and Audit creation should behave atomically.

If the required Audit record cannot be created, the trade should remain active.

---

# Audit Log

Every successful deletion creates a retained Audit record.

The record includes:

- Unique Audit Event ID
- Original Trade ID
- Action: `TRADE_DELETED`
- Date/time
- Administrator Name
- Deletion Reason when supplied

Audit records are:

- Read-only through the application
- Visible only in the protected Admin area
- Retained after the active trade is removed

Because v1.4.0 uses a shared administrator password, Administrator Name is self-reported and should not be represented as authenticated identity.

---

# Testing and Release Validation

v1.4.0 requires regression testing against Ruleset v4.2.

Testing should confirm preservation of existing:

- Player valuation
- Draft Pick valuation
- Raw package values
- Package compression
- Adjusted package values
- Player/mixed protection
- Draft-only protection
- Exact-tie behavior
- Verdict boundaries
- Suggested Correction
- Seven Trade Intelligence reads
- Full-precision behavior

New functionality must also be tested for:

- User Team / CPU Team mapping
- Accept & Log Trade
- Save confirmation and cancellation
- Duplicate-save protection
- Persistence
- Frozen historical snapshots
- Trade History
- Admin protection
- Administrative session lock
- Required Administrator Name
- Trade deletion
- Audit creation
- Atomic delete/audit behavior
- Safe handling of free-form inputs

Release validation is a required release gate.

---

# GitHub Work Items

The planned v1.4.0 work is tracked through:

- **#3:** User Team / CPU Team terminology
- **#4:** Accept & Log Trade
- **#5:** Public Trade History and frozen detail view
- **#6:** Persistent Trade History and Audit storage
- **#7:** Password-protected Admin
- **#8:** Admin Trade Deletion and Audit Log
- **#9:** Ruleset v4.2 Regression and Release Validation
- **#10:** Documentation and Release Records

A separate pre-v1.4.0 maintenance issue tracks production-baseline Ruleset parity.

---

# Dependency Structure

## Starting Work

- #3 User Team / CPU Team
- #6 Persistent Storage

## Trade History Path

#6 → #4 → #5

## Administration Path

#6 → #7 → #8

## Release Gate

#3 through #8 → #9

## Release Closeout

#9 → #10

---

# Explicitly Out of Scope

v1.4.0 does not include:

- Individual user accounts
- Individual administrator accounts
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

The Trade History data model should be designed so that it can later contribute to a broader League Transaction Ledger.

Future league integration may add richer transaction context and historical analysis.

v1.4.0 provides only the initial Trade History foundation.

---

# Release Identification

When complete, the application and release documentation should identify:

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