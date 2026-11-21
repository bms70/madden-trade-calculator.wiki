# Releases

The Madden League Trade Calculator versions its web application and valuation Ruleset independently.

A Web Release can change the application, interface, documentation, or supporting functionality without requiring a new valuation Ruleset.

A Ruleset version changes the governed trade-evaluation framework.

---

## Current Production Baseline

### Web Release v1.4.0 | Ruleset v4.2

**Status:** Current production baseline (released and frozen)  
**Release theme:** Trade History, Administration & UX  
**Ruleset impact:** None

Web Release v1.4.0 turns the calculator into a persistent trade-record application while keeping Ruleset v4.2 as the valuation authority.

### Web Release v1.4.0 Highlights

- **User Team / CPU Team** terminology replaces Team A / Team B
- **Accept & Log Trade** for trades that have actually been accepted
- Persistent public **Trade History**, newest first
- Read-only frozen historical trade detail
- Stable Trade Numbers and duplicate-state logging protection
- Password-protected **Admin** area with 30-minute signed sessions and **Lock Admin**
- Admin **Active Trades** and logical **Delete Trade**
- Required self-reported Administrator Name and optional Deletion Reason
- Atomic `TRADE_DELETED` Audit Event creation
- Protected, read-only **Audit Log**
- **Light** and **Dark** appearance modes, remembered in the browser
- Ruleset v4.2 valuation behavior preserved

### Validation

- Automated Ruleset v4.2 scenario regression: **24 / 24 PASS**
- Excel/Web scenario parity: **17 / 17 PASS**
- Desktop Excel recalculation: **COMPLETE** (release-owner sign-off)
- v1.4.0 integration validation: **PASS**
- Security/source review: **PASS**
- Desktop/mobile browser smoke: **COMPLETE** (release-owner sign-off)
- Final technical gate: **PASS**

Full details: [[Web Release v1.4.0]] and `docs/releases/RELEASE_NOTES_v1.4.0.md`.

### Post-release Maintenance

After release, a structural refactor split the browser application into separate files (`styles.css`, `theme.js`, `valuation.js`, `calculator-ui.js`, `trade-history.js`, `admin.js`) for maintainability. The refactor has been merged to `main`.

It does not create a new Web Release or Ruleset and does not intentionally change valuation, snapshot fields, persistence, Admin, deletion, Audit, Trade History, or theme behavior.

Validation record: `docs/validation/REFACTOR_AUDIT_v1.4.0.md`

A later maintenance change added the inline **Accept & Log** confirmation step (Cancel / Accept & Log) and cleaned up encoding artifacts in two v1.4.0 records. Ruleset impact: none.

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

The exact cross-package selected Player-value tie uses **strict equality**, as required by the canonical Ruleset.

---

## Previous Releases

### Web Release v1.3.0 | Ruleset v4.2

- Corrected directional mixed Player/Draft Pick FAIR evaluation
- Added highest eligible positive-value Player selection
- Added exact same-package Player tie handling
- Established strict full-precision equality for exact cross-package selected Player-value ties
- Improved collapsible Player/Draft Pick cards
- Expanded How to Use guidance

Historical records: `archive/v1.3.0/`

### Web Release v1.2.0 | Ruleset v4.1

Historical records: `archive/ruleset-v4.1/`

### Web Release v1.0.0 | Ruleset v4.0

Historical records: `archive/ruleset-v4.0/`

Historical artifacts remain archived rather than being reused as current release files.

---

## Future Ruleset Development

### Ruleset v5.0

Ruleset v5.0 is future development and is separate from Web Release v1.4.0.

The future roadmap includes broader league integration, transaction history, league context, historical analysis, calibration, validation, and eventual promotion of an evidence-backed future Ruleset.

Ruleset v5.0 should not be considered the current production Ruleset until its future development, validation, and release gates are complete.

See [[Ruleset v5.0 Roadmap]].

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

Every logged trade stores the Web Release and Ruleset that evaluated it.

---

## Repository Records

Current release and validation records are maintained in the repository under:

- `docs/releases/`
- `docs/validation/`
- `docs/rules/`
- `archive/`

The Wiki provides the human-readable project history.

The repository remains the source for governed release, validation, Ruleset, and historical artifacts.
