# Development

Development of the Madden League Trade Calculator is managed through GitHub using Issues, Projects, Milestones, branches, testing, and release records.

The goal is to keep application development traceable while preserving the distinction between Web Release changes and Ruleset changes.

---

## Current Baseline

**Web Release:** v1.5.0  
**Ruleset:** v4.4

Web Release v1.5.0 is released. It introduced Ruleset v4.4 (see [[Web Release v1.5.0]]). The production baseline should remain stable while new development is underway.

---

## Current Development Target

No next Web Release is formally scoped yet.

Open v1.5.0 follow-up: desktop Excel recalculation sign-off for the v4.4 reference workbook (LibreOffice parity is 16 / 16 PASS).

Longer-term planning is in [[Ruleset v5.0 Roadmap]]. Ruleset v4.4 remains the governing valuation framework until a future Ruleset completes its validation and release gates.

## Future Web Release Ideas

Not scheduled. Each will be scoped when it becomes the next target.

| Idea | Target | Notes |
|---|---|---|
| Simple login system | Folded into [[Ruleset v5.0 Roadmap]] Phase 1 | Keep it simple. Only the Commissioner imports league data. Still to decide in Phase 1: member login / team claiming, and how it relates to the current shared Admin password. |

Versioning: Web Releases use two-part numbers from now on (v5.0, not v5.0.0). Web Release v5.0 ships with Ruleset v5.0. Numbering in between is not decided.

---

## Development Workflow

The project board uses five stages:

1. **Backlog**
2. **Ready**
3. **In Progress**
4. **Testing**
5. **Done**

### Backlog

Approved and defined work that is waiting for dependencies or implementation readiness.

### Ready

Fully defined work that can begin.

### In Progress

Active implementation work.

### Testing

Implementation is complete and undergoing functional testing, regression validation, or release verification.

### Done

The work has satisfied its acceptance criteria and required testing.

---

## Issue Management

GitHub Issues are used to define individual units of work.

Issues should include, where applicable:

- Summary
- Scope
- Requirements
- Acceptance Criteria
- Ruleset impact
- Testing expectations
- Definition of Done
- Dependencies and relationships

Dependencies are tracked using GitHub issue relationships such as:

- **Blocked by**
- **Blocks**

This helps keep foundational work ahead of features that depend on it.

---

## Completed v1.5.0 Workstreams

Web Release v1.5.0 delivered Ruleset v4.4:

- Draft Pick revaluation and pick/timing pairing
- Draft-only protection keyed to the pick itself
- OT position, CB/WR at 1.20x
- Continuous OVR, aging, contract-control, and draft-timing curves
- 5% FAIR window and window-based verdict severity
- Fairness Score and favored team
- `accept-trade` support for v1.5.0 / v4.4
- Automated v4.4 regression (`tests/ruleset-v4.4.test.js`)

## Completed v1.4.0 Workstreams

Web Release v1.4.0 delivered:

- User Team / CPU Team terminology
- Accept & Log Trade
- Public Trade History
- Persistent Trade and Audit storage
- Password-protected Admin controls
- Admin-only trade deletion
- Protected, read-only deletion Audit Log
- Ruleset v4.2 regression and release validation
- Documentation and release records
- Light and Dark appearance modes

Detailed v1.4.0 behavior is maintained separately on the **Web Release v1.4.0** Wiki page and in the corresponding GitHub Issues.

---

## Baseline Maintenance

A new feature release should begin from a trustworthy production baseline.

Discrepancies discovered in the existing implementation should be handled as dedicated maintenance work rather than silently included in unrelated feature development.

### Completed Maintenance

- **Exact cross-package Player-value ties:** the web implementation uses **strict equality**, as Ruleset v4.2 requires. This did not introduce a new valuation rule or Ruleset version.
- **Post-release structural refactor:** the browser source was split into separate modules for maintainability. Record: `docs/validation/REFACTOR_AUDIT_v1.4.0.md`.

---

## Web Releases vs. Rulesets

Application releases and valuation Rulesets are versioned separately.

### Web Release

A Web Release may change:

- User experience
- Application functionality
- Trade History
- Administrative tools
- Documentation
- Testing and validation support

A Web Release does not automatically require a new Ruleset.

### Ruleset

A Ruleset governs trade valuation and evaluation behavior.

Changes to governed valuation behavior require controlled specification, implementation alignment, regression coverage, documentation, and validation.

---

## Testing and Validation

Issues must satisfy their defined acceptance criteria before moving to Done.

Ruleset-sensitive work should be regression tested against the governed production Ruleset.

Run the automated Ruleset regression from the repository root:

```
node tests/ruleset-v4.4.test.js
```

It loads `valuation.js` unchanged and must report every check as PASS.

Release-level validation should confirm that unchanged Ruleset behavior remains unchanged.

A release should not be considered complete until its release-validation work is finished.

---

## Repository Organization

The working repository separates current artifacts by purpose:

- `docs/rules/` — canonical and member-facing Ruleset documentation
- `docs/releases/` — release notes and release records
- `docs/validation/` — regression reports and cross-file audits
- `docs/roadmap/` — future development planning
- `reference/` — reference implementations
- `archive/` — preserved historical artifacts
- `supabase/` — database migrations and protected backend (Edge) functions
- `README.md` — repository overview

### Web application (repository root)

- `index.html` — page structure and script/stylesheet loading
- `styles.css` — styling, responsive layout, Light/Dark palettes
- `theme.js` — Light/Dark preference
- `valuation.js` — governed Ruleset v4.4 valuation engine
- `calculator-ui.js` — calculator state, rendering, Trade Intelligence, accepted-trade snapshot
- `trade-history.js` — public read-only Trade History
- `admin.js` — Admin session, Active Trades, deletion, Audit Log
- `storage.js` — browser-to-backend integration
- `supabase-config.js` — public Supabase browser configuration

`valuation.js` is governed code. Changing any constant, multiplier, threshold, or comparison in it changes verdicts and requires a Ruleset revision.

The accepted-trade snapshot fields in `calculator-ui.js` are a contract with `storage.js` and the database. Changing them requires a coordinated backend and migration change.

The archive remains separate from active development.

---

## Documentation Model

### Repository

The repository is the source for version-controlled project artifacts, including:

- Application source
- Canonical Ruleset specifications
- Validation records
- Release records
- Reference implementations
- Historical archives

### Wiki

The Wiki is the human-readable project handbook.

The Wiki explains the project, current Ruleset, releases, development plans, architecture, and usage.

The Wiki does not replace canonical specifications, validation records, or governed release artifacts stored in the repository.

---

## Release Discipline

Before a Web Release is considered complete:

1. Planned implementation work is complete.
2. Acceptance criteria are satisfied.
3. Required regression and functional testing passes.
4. Documentation reflects what actually shipped.
5. Release records identify the correct Web Release and Ruleset.
6. The validated release can be promoted from development to the production baseline.

---

## Related Wiki Pages

- [[Home]]
- [[Using the Calculator]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Architecture]]