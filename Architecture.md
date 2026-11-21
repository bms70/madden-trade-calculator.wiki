# Architecture

The Madden League Trade Calculator architecture separates trade valuation, user-facing application behavior, historical records, administrative maintenance, and future league integration.

The primary design principle is:

> Application features may evolve without silently changing the governed valuation Ruleset.

---

## Current Production Architecture

The current production baseline is:

**Web Release:** v1.5.0  
**Ruleset:** v4.4

The web application is a responsive single-page application hosted on GitHub Pages, backed by Supabase for persistence and protected operations.

The production application provides:

- Calculator, How to Use, Rules, Trade History, and Admin tabs
- Player and Draft Pick entry
- Up to six assets per side
- Trade evaluation, Fairness Score, Trade Intelligence, and Suggested Correction
- Accept & Log Trade
- Persistent, frozen Trade History
- Protected Admin with logical deletion and Audit Log
- Light and Dark mode

Ruleset v4.4 is the authority for trade valuation and verdict behavior.

## Source Layout

| File | Responsibility |
|---|---|
| `index.html` | Page structure; loads stylesheets and scripts in order |
| `styles.css` | Styling, responsive layout, Light/Dark palettes |
| `theme.js` | Light/Dark preference restore and apply |
| `valuation.js` | Governed Ruleset v4.4 valuation engine |
| `calculator-ui.js` | Calculator state, rendering, Trade Intelligence, accepted-trade snapshot, duplicate-state protection |
| `trade-history.js` | Public read-only Trade History and frozen detail |
| `admin.js` | Admin session UI, Active Trades, deletion confirmation, Audit Log |
| `storage.js` | Browser-to-backend integration (`MaddenStorage`) |
| `supabase-config.js` | Public Supabase browser configuration |
| `supabase/` | Database migrations and protected Edge Functions |

Script load order: Supabase client, `supabase-config.js`, `storage.js`, `theme.js`, `valuation.js`, `calculator-ui.js`, `trade-history.js`, `admin.js`.

---

# Architectural Layers

The project can be understood as several separate layers.

## 1. Valuation Engine

The valuation layer determines:

- Player Individual Asset Value
- Draft Pick Individual Asset Value
- Raw Package Value
- Package-quality compression
- Adjusted Package Value
- Player/mixed acquisition protection
- Draft-only protection
- FAIR evaluation
- Fallback verdict
- Suggested Correction
- Trade Intelligence

This layer is governed by the active Ruleset.

Application features such as Trade History or administrative tools should not silently modify this layer.

---

## 2. Calculator Interface

The calculator interface collects the trade inputs required by the valuation engine and presents the resulting evaluation.

Current responsibilities include:

- Asset entry
- Player fields
- Draft Pick fields
- Package presentation
- Adjusted Values
- Verdict
- Trade Analysis
- Editing and removal of assets
- Calculator reset

Web Release v1.4.0 changed the presentation terminology from Team A / Team B to:

- **User Team Receives**
- **CPU Team Receives**

Internal Side A / Side B identifiers remain separate from the user-facing terminology (A = User Team, B = CPU Team).

---

## 3. Accepted Trade Workflow

Web Release v1.4.0 introduced an explicit transition from a calculated trade to an accepted historical transaction.

The flow is:

**Build Trade → Calculate → Review → Accept & Log → Historical Record**

Simply calculating a trade does not create league history.

A historical record is created only after **Accept & Log Trade** is selected and the inline confirmation (**Cancel** / **Accept & Log**) is confirmed. Editing the trade while the confirmation is open closes it.

Duplicate-state protection disables the button while the calculator state is unchanged since the last successful log.

---

# Trade Record

An accepted trade becomes a persistent Trade Record.

Each Trade Record has a unique Trade UUID and a stable, sequential Trade Number.

## Trade Record Metadata

Metadata includes:

- Trade UUID and Trade Number
- Acceptance timestamp
- Web Release version
- Ruleset version

## Trade Packages

The record preserves:

### User Team Receives

- Assets
- Applicable original inputs
- Individual calculated values

### CPU Team Receives

- Assets
- Applicable original inputs
- Individual calculated values

## Stored Evaluation

The Trade Record also preserves the evaluation produced at acceptance:

- Raw Package Values
- Adjusted Package Values
- Adjusted Gap
- Verdict
- Evaluation path and protection tier
- Required Target and FAIR Maximum (directional trades)
- Trade Intelligence
- Suggested Correction

The snapshot is built by `buildTradeSnapshot()` in `calculator-ui.js`. Its field names are a contract with `storage.js` and the database.

---

# Frozen Evaluation Snapshot

A historical Trade Record is a snapshot, not a live recalculation.

The principle is:

> Historical results preserve what the calculator determined when the trade was accepted.

A future Web Release or Ruleset must not silently overwrite the original stored evaluation.

This means an older trade may continue to identify:

- its original Web Release
- its original Ruleset
- its original values
- its original verdict

even after the current calculator has changed.

---

# Trade History

Trade History is the public view over active accepted Trade Records.

Responsibilities:

- Display active accepted trades
- Order trades newest first
- Show Trade Number
- Show acceptance date/time
- Show verdict
- Summarize User Team and CPU Team packages
- Open the complete frozen Trade Record

Public Trade History is read-only.

Public users cannot:

- Edit historical assets
- Change historical values
- Change verdicts
- Change timestamps
- Delete records

---

# Persistence Layer

Web Release v1.4.0 stores Trade Records and Audit Records in **Supabase** (PostgreSQL).

The persistence layer provides:

- Trade UUIDs and identity-generated Trade Numbers
- Audit Event UUIDs
- Cross-session history
- Safe storage of free-form text
- Consistent timestamps
- Separate `trades` and audit tables
- Logical deletion through a `deleted_at` timestamp, so deleted Trade Numbers are preserved and never reused

Access model:

- The public browser client can read only active (not deleted) Trade Records.
- Accepting a trade goes through the `accept-trade` Edge Function.
- Admin login, session checks, deletion, and Audit Log retrieval go through the `admin-login`, `admin-session-check`, `delete-trade`, and `admin-audit-log` Edge Functions.
- Deletion calls the `delete_trade_with_audit` database function so the logical delete and Audit Event succeed or fail together.

Migrations and functions are version-controlled under `supabase/`.

---

# Administrative Layer

Administrative functionality is intentionally separated from normal calculator use.

The public application does not require an account.

Web Release v1.4.0 provides a password-protected **Admin** area for protected maintenance.

Administrative capabilities include:

- Viewing active historical records
- Initiating Trade deletion
- Viewing the Audit Log
- Ending or locking the administrative session

v1.4.0 does not use individual user or administrator accounts.

---

# Administrative Authorization

Administrative access uses a shared administrator password, verified by the `admin-login` Edge Function.

A successful login returns a signed session token that expires after **30 minutes**. The token is held in browser memory only (never in localStorage or sessionStorage). Lock Admin or a page reload discards it. Protected Edge Functions re-verify the signed token on every request.

The password protects administrative capabilities rather than identifying a specific person.

Therefore:

- Administrative authorization and Administrator Name are separate concepts.
- Possession of the administrator password authorizes administrative access.
- Administrator Name is self-reported during deletion.
- The system should not represent Administrator Name as verified identity.

The administrator password is not present in publicly delivered application source.

Protected operations do not rely on hiding user-interface controls; the backend enforces authorization.

---

# Trade Deletion

Deleting a trade removes it from active public Trade History.

Deletion does not erase the fact that an administrative deletion occurred.

The workflow is:

**Admin → Select Trade → Delete Trade → Enter Administrator Name → Optional Reason → Confirm**

## Administrator Name

Administrator Name is:

- Required
- Free-form
- Stored with the Audit event
- Self-reported
- Not a verified user identity

## Deletion Reason

Deletion Reason is optional.

---

# Audit Record

Every successful Trade deletion creates a retained Audit Record.

Fields:

- Audit Event UUID
- Original Trade UUID
- Original Trade Number
- Action
- Timestamp
- Administrator Name
- Optional Deletion Reason

For Trade deletion, the action is:

`TRADE_DELETED`

Audit Records are separate from active Trade Records.

---

# Atomic Deletion

Trade deletion and Audit creation run as one protected database operation.

The integrity rule is:

> A Trade Record should not disappear unless its required Audit Record is successfully retained.

If Audit creation fails, the Trade Record remains active.

This protects the historical record from silent administrative deletion.

---

# Identifier Integrity

Trade UUIDs, Trade Numbers, and Audit Event UUIDs are stable identifiers.

A deleted Trade Number is never reused.

For example:

- Trade #104 is accepted.
- Trade #104 is later deleted administratively.
- An Audit Record retains the reference to Trade #104.
- A future accepted trade receives a different Trade Number.

This preserves unambiguous historical references.

---

# Data Flow

The application flow is:

**Trade Inputs**  
↓  
**Ruleset v4.4 Valuation Engine**  
↓  
**Calculated Evaluation**  
↓  
**User Review**  
↓  
**Accept & Log Trade**  
↓  
**Frozen Trade Record**  
↓  
**Trade History**

Administrative maintenance follows a separate path:

**Admin Authorization**  
↓  
**Select Active Trade**  
↓  
**Delete Confirmation**  
↓  
**Administrator Name + Optional Reason**  
↓  
**Atomic Trade Removal + Audit Record**

---

# Historical Data Boundary

Trade History is initially descriptive.

Historical Trade Records must not automatically:

- Modify Player values
- Modify Draft Pick values
- Change acquisition multipliers
- Change FAIR windows
- Change verdict thresholds
- Retune Trade Intelligence
- Create new valuation rules

Historical evidence may support future research, but changing the governed valuation engine requires a separately approved Ruleset change.

---

# Current vs. Future Architecture

## Earlier Production

Web v1.3.0 / Ruleset v4.2 provided the calculator and trade-evaluation experience without persistence.

## Previous Production: Web Release v1.4.0

v1.4.0 added:

- Clearer User Team / CPU Team presentation
- Accepted Trade workflow
- Persistent Trade Records
- Frozen Evaluation Snapshots
- Trade History
- Protected Admin area
- Trade deletion
- Audit Records

## Current Production: Web Release v1.5.0

v1.5.0 changed valuation, not architecture. It introduced Ruleset v4.4 (revalued Draft Picks, continuous value curves, window-based verdicts, and the Fairness Score). Accepted-trade snapshots record `v1.5.0` / `v4.4`; the `accept-trade` function accepts both `v1.4.0` / `v4.2` and `v1.5.0` / `v4.4`. The database schema is unchanged; the Fairness Score is stored as a Trade Intelligence read.

## Future Development

Future league integration may expand these foundations with richer league-specific entities and transaction context.

The v1.4.0 Trade History system is intended to provide an initial historical-record foundation rather than represent the final league-integrated architecture.

---

# Architectural Authority

This Wiki page documents the application architecture and design boundaries.

It does not replace:

- Canonical Ruleset specifications
- Application source
- Validation records
- Release records
- Reference implementations

Those artifacts remain version-controlled in the repository.

---

# Related Wiki Pages

- [[Home]]
- [[Using the Calculator]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Development]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Ruleset v5.0 Roadmap]]