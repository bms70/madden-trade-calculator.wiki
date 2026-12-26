# Documentation Authority

The Madden League Trade Calculator uses different artifacts for different purposes.

The Wiki is the human-readable project handbook, but it does not replace governed repository artifacts.

---

# Core Principle

> The artifact responsible for a subject is authoritative for that subject.

Application behavior, valuation policy, validation evidence, release history, future planning, and explanatory documentation serve different purposes and should not be treated as interchangeable.

---

# Ruleset Authority

The canonical Ruleset specification is the authoritative source for governed trade-valuation and evaluation policy.

Current canonical specification:

`docs/rules/CANONICAL_RULESET_v5.1.md`

It changes cornerstones only. `docs/rules/CANONICAL_RULESET_v5.0.md` governs everything else, and trades logged under v5.0.

`docs/rules/CANONICAL_RULESET_v4.4.md` still governs any league switched back to v4.4, trades logged under v4.4, and the v4.4 results in shadow.

Ruleset authority includes:

- Player and Draft Pick valuation policy
- Package-quality treatment
- Player/mixed acquisition protection
- Draft-only protection
- FAIR evaluation
- Verdict thresholds
- Suggested Correction requirements
- Trade Intelligence requirements
- Calculation precision requirements

If explanatory documentation conflicts with the canonical Ruleset, the canonical Ruleset governs.

---

# Application Implementation

The web application source defines what the deployed calculator actually implements.

Current application entry point:

`index.html`

Application source (repository root):

- `valuation-v5.js` — governed Ruleset v5.1 valuation implementation
- `valuation.js` — Ruleset v4.4 valuation implementation (frozen baseline; shadow and switched-back leagues)
- `ruleset.js` — picks the league's official engine
- `league-mode.js` — Practice / League switch and league submission
- `calculator-ui.js` — calculator behavior and the trade snapshot
- `trade-history.js` — league Trade History
- `commissioner.js` — Commissioner area
- `owner.js` — Owner mode
- `feedback.js` — the Feedback button
- `theme.js` and `styles.css` — appearance
- `storage.js` and `supabase-config.js` — browser-to-backend integration
- `supabase/` — backend functions and database migrations, including the site-owner toolkit

The implementation is expected to conform to the active canonical Ruleset.

If the application conflicts with the canonical Ruleset, the conflict should be treated as an implementation-parity issue rather than an undocumented Ruleset change.

The canonical Ruleset should not be silently rewritten to match an implementation defect.

---

# Validation Authority

Validation artifacts document whether governed behavior and implementations have been tested and aligned.

Current validation records are maintained under:

`docs/validation/`

These include:

- Regression reports
- Cross-file audits
- Release-validation evidence

Validation records provide evidence of testing and alignment.

They do not independently create new valuation rules.

If validation evidence conflicts with the current source or canonical specification, the discrepancy should be investigated and reconciled.

---

# Release Authority

Release records document what was intended to ship and which Ruleset governed that release.

Current release records are maintained under:

`docs/releases/`

Release records may include:

- Release notes
- Ruleset update records
- Change logs
- Archive indexes

Web Releases and Rulesets are versioned independently.

A Web Release may change application functionality without changing the governing Ruleset.

---

# Reference Implementation

Reference implementations provide an independent implementation or comparison point for governed behavior.

Current reference implementations are maintained under:

`reference/`

The current Excel reference implementation supports parity and regression work.

A reference implementation does not override the canonical Ruleset.

When implementations disagree, the discrepancy should be resolved against the governed specification and required validation.

---

# Roadmap Authority

Future development planning is maintained under:

`docs/roadmap/`

Roadmaps describe intended future work.

Roadmap content is not automatically:

- Current application behavior
- Current valuation policy
- A released feature
- An approved Ruleset change

Future functionality becomes authoritative only through the appropriate implementation, testing, documentation, validation, and release process.

---

# Archive Authority

Historical artifacts are preserved under:

`archive/`

Archived material represents historical releases or Rulesets.

Historical artifacts should not be reused as though they are current production authority.

The archive should remain separate from active development.

---

# README

`README.md` provides the repository overview and navigation.

README should identify:

- Current Web Release
- Current Ruleset
- Repository structure
- Important current artifacts
- Links to project documentation

README is not the canonical valuation specification.

When README summarizes governed behavior, the canonical Ruleset remains authoritative.

---

# Wiki

The GitHub Wiki is the human-readable project handbook.

The Wiki is intended for:

- Calculator instructions
- Ruleset explanations
- Release summaries
- Development workflow
- Release planning
- Architecture explanations
- Future roadmap summaries
- Glossary definitions

The Wiki explains governed material but does not replace the repository artifacts responsible for that material.

---

# Authority by Subject

## Valuation Rules

**Authority:** Canonical Ruleset

`docs/rules/CANONICAL_RULESET_v5.1.md`, with `CANONICAL_RULESET_v5.0.md` for everything v5.1 doesn't change (and `CANONICAL_RULESET_v4.4.md` for v4.4 leagues and trades)

## Actual Web Implementation

**Authority:** Application source

`index.html` and the root JavaScript and CSS files, with `valuation-v5.js` (Ruleset v5.1) and `valuation.js` (Ruleset v4.4) as the governed valuation implementations. Backend behavior: `supabase/`.

The implementation must remain aligned with the canonical Ruleset.

## Validation Evidence

**Authority:** Validation records

`docs/validation/`

## Release History and Release Records

**Authority:** Release records

`docs/releases/`

## Reference Implementation

**Authority:** Reference artifacts

`reference/`

## Future Development Planning

**Authority:** Roadmap artifacts

`docs/roadmap/`

## Historical Releases

**Authority:** Preserved historical artifacts

`archive/`

## Project Explanation and Navigation

**Authority:** Wiki and README for explanatory purposes only

Neither overrides the governed artifact responsible for the underlying subject.

---

# Conflict Resolution

When two artifacts appear to disagree:

1. Identify the subject of the disagreement.
2. Identify which artifact is authoritative for that subject.
3. Do not silently modify governed behavior.
4. Record implementation or documentation discrepancies when necessary.
5. Correct the non-authoritative artifact.
6. Run required regression or validation when governed behavior may have been affected.
7. Update release records when the correction changes what is actually shipped.

---

# Example: Implementation-Parity Conflict

If:

- The canonical Ruleset requires one comparison behavior, and
- The application source implements a different comparison,

the canonical Ruleset remains the valuation authority.

The application discrepancy should be corrected and validated.

It should not silently become a new Ruleset rule simply because the application currently behaves that way.

---

# Versioning Principle

Two primary version numbers are tracked independently:

## Web Release

Identifies the application release.

## Ruleset

Identifies the governed valuation framework.

This allows application features, user experience, storage, administration, and documentation to evolve without falsely implying that valuation policy changed.

---

# Current Authority

Current production documentation identifies:

**Web Release:** v5.2  
**Ruleset:** v5.1 (Ruleset v4.4 runs in shadow)

The canonical Ruleset v5.1 specification, which builds on v5.0, is the current valuation authority. Ruleset v5.0 remains the authority for trades logged under it. Ruleset v4.4 remains the authority for any league switched back to it and for trades logged under it.

---

# Related Wiki Pages

- [[Home]]
- [[Using the Calculator]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Development]]
- [[Web Release v5.2]]
- [[Web Release v5.0]]
- [[Web Release v4.5]]
- [[Web Release v2.1]]
- [[Web Release v2.0]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Architecture]]
- [[Ruleset v5.0 Roadmap]]
- [[Glossary]]