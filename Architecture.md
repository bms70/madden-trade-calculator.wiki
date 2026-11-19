# Architecture

The Madden League Trade Calculator architecture separates trade valuation, user-facing application behavior, historical records, administrative maintenance, and future league integration.

The primary design principle is:

> Application features may evolve without silently changing the governed valuation Ruleset.

---

## Current Production Architecture

The current production baseline is:

**Web Release:** v1.3.0  
**Ruleset:** v4.2

The current web application is implemented as a responsive single-page calculator.

The production application provides:

- Calculator
- How to Use
- Rules
- Player and Draft Pick entry
- Up to six assets per side
- Trade evaluation
- Trade Intelligence
- Suggested Correction

Ruleset v4.2 remains the authority for trade valuation and verdict behavior.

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

Web Release v1.4.0 plans to improve the presentation terminology from Team A / Team B to:

- **User Team Receives**
- **CPU Team Receives**

Internal Side A / Side B identifiers may remain separate from the user-facing terminology.

---

## 3. Accepted Trade Workflow

Web Release v1.4.0 plans to introduce an explicit transition from a calculated trade to an accepted historical transaction.

The intended flow is:

**Build Trade → Calculate → Review → Accept & Log → Historical Record**

Simply calculating a trade does not create league history.

A historical record is created only after explicit acceptance.

---

# Trade Record

An accepted trade becomes a persistent Trade Record.

Each Trade Record should have a stable, unique Trade ID.

## Trade Record Metadata

Planned metadata includes:

- Trade ID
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
- Evaluation/protection path
- Applicable target/window information
- Trade Intelligence
- Suggested Correction where applicable

---

# Frozen Evaluation Snapshot

A historical Trade Record is a snapshot, not a live recalculation.

The intended principle is:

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

Planned responsibilities include:

- Display accepted trades
- Order trades newest first by default
- Show Trade ID
- Show acceptance date/time
- Show verdict
- Summarize User Team and CPU Team packages
- Open the complete frozen Trade Record

Public Trade History is read-only.

Public users should not be able to:

- Edit historical assets
- Change historical values
- Change verdicts
- Change timestamps
- Delete records

---

# Persistence Layer

Web Release v1.4.0 requires persistent storage for historical Trade Records and Audit Records.

The persistence layer should provide:

- Stable Trade IDs
- Stable Audit Event IDs
- Cross-session history
- Safe storage of free-form text
- Consistent timestamps
- Separation between Trade Records and Audit Records
- Preservation of deleted Trade IDs

The specific storage technology is an implementation decision and is not defined by this Architecture page.

---

# Administrative Layer

Administrative functionality is intentionally separated from normal calculator use.

The public application does not require an account.

Web Release v1.4.0 plans a password-protected **Admin** area for protected maintenance.

Administrative capabilities include:

- Viewing active historical records
- Initiating Trade deletion
- Viewing the Audit Log
- Ending or locking the administrative session

The initial v1.4.0 design does not require individual user or administrator accounts.

---

# Administrative Authorization

Administrative access uses a shared administrator password in the initial v1.4.0 design.

The password protects administrative capabilities rather than identifying a specific person.

Therefore:

- Administrative authorization and Administrator Name are separate concepts.
- Possession of the administrator password authorizes administrative access.
- Administrator Name is self-reported during deletion.
- The system should not represent Administrator Name as verified identity.

The administrator password should not be exposed as readable plaintext in publicly delivered application source.

Protected operations should not rely solely on hiding user-interface controls.

---

# Trade Deletion

Deleting a trade removes it from active public Trade History.

Deletion does not erase the fact that an administrative deletion occurred.

The intended workflow is:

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

Planned fields include:

- Audit Event ID
- Original Trade ID
- Action
- Timestamp
- Administrator Name
- Optional Deletion Reason

For Trade deletion, the action is:

`TRADE_DELETED`

Audit Records are separate from active Trade Records.

---

# Atomic Deletion

Trade deletion and Audit creation should behave as one protected operation.

The intended integrity rule is:

> A Trade Record should not disappear unless its required Audit Record is successfully retained.

If Audit creation fails, the Trade Record should remain active.

This protects the historical record from silent administrative deletion.

---

# Identifier Integrity

Trade IDs and Audit Event IDs are stable identifiers.

A deleted Trade ID must not be reused.

For example:

- Trade #104 is accepted.
- Trade #104 is later deleted administratively.
- An Audit Record retains the reference to Trade #104.
- A future accepted trade must receive a different Trade ID.

This preserves unambiguous historical references.

---

# Data Flow

The planned v1.4.0 application flow is:

**Trade Inputs**  
↓  
**Ruleset v4.2 Valuation Engine**  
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

## Current Production

Web v1.3.0 / Ruleset v4.2 provides the calculator and existing trade-evaluation experience.

## Web Release v1.4.0

The planned architecture adds:

- Clearer User Team / CPU Team presentation
- Accepted Trade workflow
- Persistent Trade Records
- Frozen Evaluation Snapshots
- Trade History
- Protected Admin area
- Trade deletion
- Audit Records

## Future Development

Future league integration may expand these foundations with richer league-specific entities and transaction context.

The v1.4.0 Trade History system is intended to provide an initial historical-record foundation rather than represent the final league-integrated architecture.

---

# Architectural Authority

This Wiki page documents the intended application architecture and design boundaries.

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
- [[Web Release v1.4.0]]
- [[Ruleset v5.0 Roadmap]]