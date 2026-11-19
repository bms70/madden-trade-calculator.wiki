# Release History

The Madden League Trade Calculator versions its web application and valuation Ruleset independently.

A Web Release can change the application, interface, documentation, or supporting functionality without requiring a new valuation Ruleset.

A Ruleset version changes the governed trade-evaluation framework.

---

## Current Production Baseline

### Web Release v1.3.0 | Ruleset v4.2

**Status:** Current production baseline

Ruleset v4.2 is a maintenance Ruleset that preserves the established valuation framework while correcting mixed Player/Draft Pick FAIR evaluation semantics.

### Web Release v1.3.0 Highlights

- Corrected directional mixed Player/Draft Pick FAIR evaluation
- Added highest eligible positive-value Player selection
- Added exact same-package Player tie handling
- Established strict full-precision equality as the governed behavior for exact cross-package selected Player-value ties
- Preserved six assets per side
- Preserved package-quality compression
- Preserved draft-only protection
- Preserved fallback verdict bands
- Preserved the seven Trade Intelligence reads
- Improved collapsible Player/Draft Pick cards
- Expanded How to Use guidance

---

## Ruleset v4.2

Ruleset v4.2 preserves the existing:

- Player valuation framework
- Draft Pick valuation framework
- Six-asset package structure
- Package-quality credits
- Player acquisition protections
- Draft-only protections
- Verdict framework
- Suggested Correction behavior
- Seven Trade Intelligence reads
- Full-precision calculation requirement

The primary maintenance correction concerns directional Player/mixed-trade FAIR semantics.

---

## Previous Production Baseline

### Web Release v1.2.0 | Ruleset v4.1

The previous Web Release v1.2.0 / Ruleset v4.1 materials are preserved historically under the repository archive.

Historical artifacts should remain archived rather than being reused as current release files.

---

## Upcoming Web Release

### Web Release v1.4.0 | Ruleset v4.2

**Status:** Planned / Development preparation

Web Release v1.4.0 is planned as a product and user-experience release.

The planned release does **not** change the governing Ruleset.

Current planned areas include:

- User Team / CPU Team terminology
- Accepted-trade logging
- Persistent Trade History
- Frozen historical trade snapshots
- Password-protected administrative controls
- Admin-only trade deletion
- Deletion audit records
- Release regression and validation
- Updated documentation and release records

Ruleset v4.2 remains the valuation authority throughout this work.

---

## Pre-v1.4.0 Maintenance

Before v1.4.0 development begins from the production baseline, a maintenance issue is tracking alignment between the current web implementation and the canonical Ruleset requirement for exact cross-package selected Player-value ties.

The governed Ruleset v4.2 behavior requires **strict equality** for that comparison.

This maintenance correction does not introduce a new valuation rule or a new Ruleset version.

---

## Future Ruleset Development

### Ruleset v5.0

Ruleset v5.0 is future development and is separate from Web Release v1.4.0.

The future roadmap includes broader league integration, transaction history, league context, historical analysis, calibration, validation, and eventual promotion of an evidence-backed future Ruleset.

Ruleset v5.0 should not be considered the current production Ruleset until its future development, validation, and release gates are complete.

---

## Versioning Principle

Use the version numbers to answer two different questions:

### Web Release

**What version of the application is this?**

Examples:

- v1.2.0
- v1.3.0
- v1.4.0

### Ruleset

**What valuation framework governs the calculator?**

Examples:

- v4.1
- v4.2
- future v5.0

This allows application functionality to improve without falsely implying that the league's valuation rules changed.

---

## Repository Records

Current release and validation records are maintained in the repository under:

- `docs/releases/`
- `docs/validation/`
- `docs/rules/`
- `archive/`

The Wiki provides the human-readable project history.

The repository remains the source for governed release, validation, Ruleset, and historical artifacts.