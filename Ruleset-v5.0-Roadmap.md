# Ruleset v5.0 Roadmap

**Future Ruleset:** v5.0  
**Current Production Ruleset:** v4.4  
**Status:** Future Development

Ruleset v5.0 is the long-term development program for evolving the Madden League Trade Calculator from a standalone trade evaluator into a league-aware system supported by historical league data and evidence-based valuation research.

Ruleset v5.0 is **not** the current production Ruleset.

Ruleset v4.4 remains the governing valuation framework until a future v5 candidate completes development, validation, approval, and release requirements.

---

# Roadmap Principle

The v5 program follows this progression:

**League Integration → League Context → Historical Evidence → Model Research → Shadow Validation → Ruleset v5.0**

League-data capabilities alone do not automatically justify a new Ruleset.

A major Ruleset release should occur only when league evidence supports material changes to the governed valuation model.

---

# Versioning

Decided November 2026:

- **Ruleset v5.0 and Web Release v5.0 ship together** in Phase 9.
- **Web Releases use two-part numbers from now on** (v5.0, not v5.0.0). The current release keeps its name, v1.5.0.
- Web Release numbering between v1.5 and v5.0 is not decided yet. League-integration features may ship in those releases without any Ruleset change.

## Changes from the original roadmap

The original roadmap was written against Ruleset v4.1. Since then:

- **The baseline is Ruleset v4.4.** v4.1 and v4.2 are archived.
- **The pre-v5 blocker is resolved.** The mixed player/pick FAIR defect was fixed in Ruleset v4.2 (one-sided Protected Acquisition Side) and carried into v4.4. Regression and Excel/web parity pass, so Phase 1 is no longer blocked.
- **Trade Intelligence has eight reads**, not seven (Fairness Score was added in v4.4).
- **Phase 1 now includes identity and access** (see Phase 1).

When Phase 1 starts is the project owner's call.

---

# Relationship to Web Release v1.4.0

Web Release v1.4.0 is separate from Ruleset v5.0.

Web Release v1.4.0 introduced an early historical-data foundation through:

- Accepted Trade logging
- Persistent Trade Records
- Frozen evaluation snapshots
- Trade History
- Administrative deletion controls
- Audit Records

These capabilities may support future league-data work, but they do not themselves change the valuation Ruleset.

Ruleset v4.2 was the valuation authority for Web Release v1.4.0.

Web Release v1.5.0 (current production) introduced Ruleset v4.4, a hand-tuned interim revision: revalued Draft Picks, continuous value curves, and window-based verdicts. Ruleset v5.0's evidence-based calibration will measure against v4.4 as its baseline.

---

# Phase 0: Protect the Production Baseline

## Goal

Preserve a stable production calculator while future Ruleset research is underway.

## Direction

- Keep the current governed production Ruleset stable.
- Preserve validated production artifacts.
- Separate future development from production valuation behavior.
- Maintain clear assumptions, risks, decisions, and baseline references.

## Exit Principle

Future development can proceed without silently modifying the production Ruleset.

---

# Phase 1: League Data Foundation

## Goal

Define the league information required for meaningful integration.

## Planned Entities

Future league-aware data may include:

- League
- Team
- Player
- Draft Asset
- Transaction

## Player Data

Where reliable data is available, league Player information may map into existing valuation inputs such as:

- OVR
- Age
- Position
- Development Trait
- Cap Hit
- Contract Years
- Years in League
- Role information

## Foundation Requirements

The data model should define:

- Stable identifiers
- Ownership
- Timestamps
- Season/stage context
- Missing-field behavior
- Validation requirements

## Data Source Feasibility

The league-data source is not known yet, so this is the first Phase 1 task. Options to evaluate, in order:

1. Madden Companion App franchise export
2. Commissioner CSV upload
3. Manual maintenance as a fallback

Reliability and limits should be documented rather than assuming a supported API exists.

## Identity and Access

- **Only the Commissioner imports league data** (decided).
- To be decided in Phase 1: whether members log in and claim their own team, and whether individual logins replace or sit alongside the current shared Admin password.

This absorbs the earlier "simple login system" idea.

## Exit Principle

Required league data, a viable source, and access rules are understood well enough to support implementation.

---

# Phase 2: Source-Independent Import Layer

## Goal

Create an integration layer that does not permanently depend on a single league-data source.

## Direction

Imported data should be normalized into the project's league data model.

Future import validation should account for:

- Identifiers
- Players
- Teams
- Draft capital
- Transactions
- Missing records
- Duplicate records
- Invalid records

## Exit Principle

A real league snapshot can be loaded into the development system without changing production valuation logic.

---

# Phase 3: League-Aware Calculator UX

## Goal

Reduce repetitive manual trade entry by allowing people to construct trades using known league assets.

## Planned Experience

Future functionality may include:

- Team selection
- Roster-backed Player selection
- Draft-capital selection
- Automatic population of available Player inputs
- Visible distinction between imported and manually overridden information
- Manual fallback for unavailable data

## Relationship to v1.4.0

v1.4.0 introduced **User Team** and **CPU Team** terminology.

Future league-aware releases may eventually replace those generic labels with actual selected league-team names.

## Exit Principle

A normal league trade can be constructed primarily from known league assets rather than repetitive manual entry.

---

# Phase 4: League Transaction Ledger

## Goal

Create a normalized historical record of completed league trades.

## Planned Transaction Context

A future league transaction may include:

- Transaction identifier
- Sending and receiving teams
- Players
- Draft Picks
- Season/stage context
- Source/context information
- Validation status

## Ledger Capabilities

Future development may include:

- Historical transaction storage
- Duplicate detection
- Transaction validation
- Frozen historical valuation snapshots
- Consistent querying and analysis

## Relationship to v1.4.0

Web Release v1.4.0 begins this architectural direction with:

- Trade IDs
- Accepted Trade Records
- Frozen evaluations
- Trade History
- Audit Records

The v1.4.0 implementation is an **initial foundation**, not the completed League Transaction Ledger.

## Exit Principle

Completed league trades can be stored, queried, and analyzed consistently.

---

# Phase 5: League Context

## Goal

Add league-aware information around the official trade evaluation without silently changing official valuations.

## Potential Context

Where supported by reliable league data, future context may include:

- Roster and depth context
- Position scarcity context
- Draft-capital context
- Historical market context
- Comparable completed league trades

The existing Trade Intelligence framework remains the baseline explanatory layer until approved Ruleset changes say otherwise.

## Key Boundary

League context is descriptive.

It should remain separate from official Adjusted Value until evidence supports a governed valuation change.

---

# Phase 6: Historical Calibration Lab

## Goal

Use league history to identify systematic model gaps rather than reacting to isolated trades.

## Research Direction

Historical analysis may evaluate recurring differences involving:

- Asset class
- Position
- Premium Player status
- Draft timing
- Quantity-for-quality structure

The purpose is to identify repeatable patterns and research hypotheses.

## Research Safeguards

Analysis should account for:

- Sample size
- Data quality
- Missing information
- Unusual transactions
- Stability of observed patterns

One unusual trade should not automatically become a new valuation rule.

---

# Phase 7: Ruleset v5.0 Model Proposal

## Goal

Turn evidence-backed findings into a controlled candidate Ruleset.

Potential findings can be classified as:

- **Keep**
- **Retune**
- **Add**
- **Reject**

Any proposed valuation change should have:

- Explicit rationale
- Supporting evidence
- Measured impact
- Defined regression cases
- Defined acceptance criteria

## Key Principle

Complexity should not be added simply because it is possible.

A candidate change should create a defensible improvement over the production model.

---

# Phase 8: Shadow Mode

## Goal

Evaluate the candidate v5 model beside the official production Ruleset before allowing v5 to govern trades.

## Planned Comparison

The same trade can be evaluated through:

### Official Production Ruleset

The current governing result.

### Candidate Ruleset v5.0

The research candidate.

Differences may be logged for:

- Values
- Verdicts
- Explanations
- Meaningful disagreements

## Why Shadow Mode Matters

The candidate can be evaluated using real league activity without prematurely replacing the official Ruleset.

## Exit Principle

The candidate demonstrates sufficiently consistent behavior, regression performance, and reviewed outcomes to support formal release consideration.

---

# Phase 9: Ruleset v5.0 Release

## Goal

Promote an approved, league-informed model into the next governed Ruleset, released together with Web Release v5.0.

A future v5.0 release should include the same release discipline expected from the current governed system.

Expected release artifacts include:

- Canonical Ruleset specification
- Web implementation
- Reference implementation
- Member-facing Rules documentation
- Regression report
- Final cross-file audit
- Release notes
- Update records
- Archive records

## Release Principle

Ruleset v5.0 becomes the official valuation authority only after the required evidence, implementation, testing, validation, documentation, and approval are complete.

Until then, the production Ruleset remains authoritative.

---

# Decision Gates

The roadmap should answer four major questions before a future Ruleset is promoted.

## Data Viability

Is the available league data reliable enough to support the intended integration?

## Historical Evidence

Does league history reveal repeatable patterns that the current model does not adequately represent?

## Model Value

Does the candidate produce a defensible improvement over the production model?

## Shadow Validation

Does the candidate behave consistently enough in parallel operation to justify formal promotion?

Failure at a gate should lead to additional research, revision, or rejection rather than automatic progression.

---

# Architecture Progression

The long-term architecture can be understood as:

**Current Calculator**  
↓  
**Web v1.4.0 Trade History Foundation**  
↓  
**League Data Foundation**  
↓  
**Source-Independent Import Layer**  
↓  
**League-Aware Calculator**  
↓  
**League Transaction Ledger**  
↓  
**League Context**  
↓  
**Historical Calibration**  
↓  
**Candidate Ruleset v5.0**  
↓  
**Shadow Mode**  
↓  
**Governed Ruleset v5.0**

---

# Governance Boundary

League integration and Ruleset development are related but not identical.

The existence of:

- League imports
- Rosters
- Team selection
- Transaction history
- Dashboards
- Comparables
- Historical analysis

does not automatically justify a new Ruleset.

Ruleset v5.0 should represent an actual governed change to valuation or trade-evaluation behavior supported by evidence and validation.

---

# Roadmap Authority

This Wiki page is the human-readable overview of future development.

The detailed roadmap document remains stored in the repository under:

`docs/roadmap/Madden League Trade Calculator - Ruleset v5.0 Development Roadmap.docx`

The roadmap graphic is stored under:

`docs/roadmap/Madden_League_v5_Roadmap_Graphic.png`

Both were updated in November 2026 for the Ruleset v4.4 baseline. The original v4.1-era versions are archived under `archive/roadmap-v4.1/`.

The repository roadmap remains the detailed planning artifact.

The Wiki is intended to make that development direction easier to navigate and understand.

---

# Related Wiki Pages

- [[Home]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Development]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Architecture]]
- [[Glossary]]