# Development

Development of the Madden League Trade Calculator is managed through GitHub using Issues, Projects, Milestones, branches, testing, and release records.

The goal is to keep application development traceable while preserving the distinction between Web Release changes and Ruleset changes.

---

## Current Baseline

**Web Release:** v1.3.0  
**Ruleset:** v4.2

The current production baseline should remain stable while new development is underway.

---

## Current Development Target

**Web Release:** v1.4.0  
**Ruleset:** v4.2

Web Release v1.4.0 is planned as an application and user-experience release.

Ruleset v4.2 remains the governing valuation framework.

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

## Current v1.4.0 Workstreams

Planned Web Release v1.4.0 development includes:

- User Team / CPU Team terminology
- Accept & Log Trade
- Public Trade History
- Persistent Trade and Audit storage
- Password-protected Admin controls
- Admin-only trade deletion
- Immutable deletion Audit Log
- Ruleset v4.2 regression and release validation
- Documentation and release records

Detailed v1.4.0 requirements are maintained separately on the **Web Release v1.4.0** Wiki page and in the corresponding GitHub Issues.

---

## Baseline Maintenance

A new feature release should begin from a trustworthy production baseline.

Discrepancies discovered in the existing implementation should be handled as dedicated maintenance work rather than silently included in unrelated feature development.

### Current Maintenance Item

A pre-v1.4.0 issue is tracking alignment between the current web implementation and the Ruleset v4.2 requirement for exact cross-package selected Player-value ties.

The governed Ruleset requires **strict equality** for this comparison.

The maintenance correction does not introduce a new valuation rule or a new Ruleset version.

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
- `index.html` — current web application
- `README.md` — repository overview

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
- [[Web Release v1.4.0]]