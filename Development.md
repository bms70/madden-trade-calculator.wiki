# Development

Development of the Madden League Trade Calculator is managed through GitHub using Issues, Projects, Milestones, branches, testing, and release records.

The goal is to keep application development traceable while preserving the distinction between Web Release changes and Ruleset changes.

---

## Current Baseline

**Web Release:** v5.2  
**Ruleset:** v5.1 (Ruleset v4.4 runs in shadow)

Web Release v5.2 (released December 26, 2026; see [[Web Release v5.2]]) made Ruleset v5.1 official: cornerstones fade out by position. Web Release v5.1 added stale-export warnings, members' draft picks, pick origins in Trade History and league feedback, plus an automatic draft rollover that has since been switched off. Web Release v5.0 made Ruleset v5.0 official. `valuation-v5.js` is the v5.1 engine, and with its `cornerstone` switch off it gives v5.0, which still judges corrections of v5.0 trades. `valuation.js` stays the frozen v4.4 baseline: it runs in shadow on every trade and serves any league switched back to v4.4. `ruleset.js` picks the engine from each league's official ruleset.

---

## Current Development Target

**Web v2.0 shipped on November 22, 2026,** completing Phase 2's league mode. Phases 0 and 1 are done:
- The v4.4 baseline is frozen and tagged `ruleset-v4.4-baseline`.
- The data specs are complete, and Snallabot sends the league's exports to the calculator's backend.

**Web v2.1 shipped on November 24, 2026:** Commissioner team editing. It also stopped accepting trades from the old v1.5.0 page.

**Web v3.0 shipped on November 27, 2026:** draft-pick ownership (picks move with submitted trades, "Whose pick") and Commissioner Draft picks and Exports panels.

**Web v3.1 shipped on November 27, 2026:** draft picks entered by Timing, Round and Pick number (Early / Mid / Late for future picks), with values unchanged.

**Web v4.0 shipped on November 27, 2026:** the League context (FYI) box with trade posture, saved with each submission, and the Commissioner League activity panel.

**Behind the scenes:** every Snallabot export is saved as player, free-agent and standings history; league trades form a ledger linked to real players. Since v4.0 the commissioner sees unlogged moves and unlinked players on screen.

**v5.0 progress (Nov 2026):** the trade replay found no v4.4 errors in the logged trades, and the Ruleset v5.0 proposal is agreed (`docs/roadmap/v5/V5_PHASE7_PROPOSAL.md`).

**Web v4.5 shipped on November 29, 2026:** shadow mode for the v5.0 candidate and the League-mode player picker.

**Web v5.0 shipped on November 29, 2026:** Ruleset v5.0 official with v4.4 in shadow permanently (per-league switch back in Owner mode), the "gives" layout, a bigger desktop page, Owner mode (Sign in with GitHub) and a Feedback button (switched off). The Excel workbook is retired, so the v1.5.0 desktop Excel sign-off no longer applies.

**Web v5.1 shipped on November 29, 2026:** the draft rolls over by itself from the export's draft class, stale-export warnings, members' draft picks, whose pick it was in Trade History, league feedback for commissioners (Feedback switched on), and the Shadow tally in Owner mode.

**Web v5.2 shipped on December 26, 2026:** Ruleset v5.1 (cornerstone ages by position, with a two-year fade). The automatic draft rollover was switched off the same day, and import history now keeps draft pick numbers. The **Fair Trades** tab and required player roles followed the same day, without a new release number.

**Next:** check the first offseason exports, including whether ratings drop at the ages v5.1 assumes. After the draft, select Draft complete, send an export, and check that the contract curve refit. Phase 6, part 2 (league-wide calibration from a full season of history) informs the next ruleset.

The full plan is in [[Ruleset v5.0 Roadmap]], with detail in `docs/roadmap/v5/`.

## Planned Web Releases

| Release | Theme |
|---|---|
| **v2.0** | **Released.** League mode: enter the league name, submit trades for Commissioner review, protected Commissioner area for each league |
| **v2.1** | **Released.** Commissioner team editing on screen |
| **v3.0** | **Released.** Draft-pick ownership (picks follow trades) and Commissioner export review |
| **v3.1** | **Released.** Simpler draft-pick entry |
| **v4.0** | **Released.** League context (trade posture FYI) and Commissioner League activity |
| **v4.5** | **Released** (planned as v4.1). Shadow mode for the v5.0 candidate and the player picker |
| **v5.0** | **Released.** Ruleset v5.0 (v4.4 in shadow); the "gives" layout; Owner mode (site owner, Sign in with GitHub); a feedback button (*Coming soon* at first) |
| **v5.1** | **Released.** Automatic draft rollover, stale-export warning, members' draft picks, pick origins, league feedback, Owner Shadow tally |
| **v5.2** | **Released.** Ruleset v5.1: cornerstones fade out by position |

The earlier "simple login system" idea is settled. Members won't have logins: they reach a league by typing its name. Each league's Commissioner area is protected separately, and only the Commissioner imports league data.

Versioning: Web Releases use two-part numbers (v2.0, not v2.0.0). A **major** release (v2.0, v3.0, v4.0) changes how data is stored or the trade-snapshot contract, or adds a new mode. A **minor** release (such as v2.1) adds features on the existing structure. Fixes are recorded as maintenance. Web Release v5.0 ships with Ruleset v5.0.

---

## Branching for v5 work

`main` deploys straight to the live site, so nothing reaches it without a pull request. v5 work uses these branches (approved November 2026):

| Branch | Used for | Merges into |
|---|---|---|
| `v5/phase-<n>-<topic>` | Planning and docs for a phase | `main` |
| `release/web-v<x.y>` | Collecting the work for one release, such as `release/web-v2.0` | `main`, in one release PR |
| `feature/web-v<x.y>-<topic>` | One piece of a release | its `release/` branch |
| `fix/<topic>` | Maintenance on the live release | `main`, then into any open `release/` branch |
| `v5/ruleset-v5.0` | The Ruleset v5.0 release itself | `main` |

The v5 model was built as a separate engine (`valuation-v5.js`) that ran alongside v4.4 in shadow mode and became official in Web v5.0. `valuation.js` stays exactly as frozen: it's the v4.4 engine that now runs in shadow. Before any release merges, the baseline files are checked against the manifest.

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

## Completed v5.2 Workstreams

- Ruleset: the `cornerstone` change in `valuation-v5.js` (switches for v5.1, v5.0 and v4.4), `ruleset.js`
- Database: v5.1 allowed and the default, v5.0 leagues moved to v5.1, owner switch between v5.1 and v4.4; `leagues.auto_draft_rollover` (off) and draft pick numbers in import history
- Page: Franchise Cornerstones card on the Rules tab, "v5 right" Shadow call
- Snapshot `web_release` v5.2; after launch `accept-trade` accepts only v5.2 (cleanup #96)

## Completed v5.1 Workstreams

- Database: `player_history.rookie_year` / `draft_round`, `draft_rollover_signal`, `maybe_draft_rollover` (Draft complete audited as SYSTEM, curve refit), `leagues.export_stale_hours`, `league_export_status`, `league_shadow_tally`, `trade_pick_origins`, league feedback (`feedback.audience`, `commissioner_feedback`, `commissioner_feedback_mark`)
- Edge Functions: `commissioner-feedback` (new); Draft picks list adds the rollover notice and export status; Owner list adds the tally; `SET_STALE_HOURS`
- Page: rollover notice, stale-export alert, Commissioner Feedback panel, members' draft picks, pick origins in Trade History, feedback audience, Owner card tally and warning
- Snapshot `web_release` v5.1; after launch `accept-trade` accepts only v5.1

## Completed v5.0 Workstreams

- Rulesets: `valuation-v5.js` as v5.0, `ruleset.js` adapter, `leagues.official_ruleset`, shadow for whichever ruleset isn't official, corrections by the trade's own ruleset
- Layout: the "gives" boxes, the bigger desktop page, the starter definition, How to Use and the Rules tab for v5.0
- Owner mode: GitHub sign-in, owner sessions, the `owner` function, Commissioner access in any league, the ruleset switch, setup, Manage, contract curve, repairs, audit log, feedback inbox
- Feedback button and `submit_feedback` (switched off)
- Snapshot `web_release` v5.0; after launch `accept-trade` accepts only v5.0 (cleanup #82)

## Completed v4.5 Workstreams

- Player picker and injury rating; contract curve as league data
- Shadow mode: the v5.0 candidate stored in `trades.shadow`, `commissioner-shadow`, the Shadow panel with calls and Recompute
- Snapshot `web_release` v4.5

## Completed v4.0 Workstreams

- Database: `trades.posture`, `roster_move_reviews`, `league_posture_inputs`, `submit_league_trade` with the posture, commissioner roster-move, handled, ledger-issue, candidate and link functions
- Edge Function `commissioner-activity`; `accept-trade` validates and stores the posture
- League context (FYI) box, posture in Trade History, queue flag; Commissioner League activity panel
- Snapshot `web_release` v4.0; `accept-trade` accepts v3.1 and v4.0 (v3.1 to be removed after launch)

## Completed v3.1 Workstreams

- Pick entry: Timing → Round → Pick number (current) or Early / Mid / Late (future), built onto the v4.4 pick labels
- Snapshot `web_release` v3.1 with `pick_number`; "Pick 2.14" in the calculator and Trade History
- `accept-trade` and `review-trade` accept v3.1

## Completed v3.0 Workstreams

- Database: `draft_picks`, `pick_moves`, `trade_assets.pick_id`; pick checks and moves inside `submit_league_trade` and `review_league_trade`; `league_pick_choices`; commissioner and owner pick and export functions
- Edge Functions `commissioner-picks` and `commissioner-snapshots`
- "Whose pick" in League mode; Commissioner Draft picks and Exports panels
- Snapshot `web_release` v3.0 with `pick_id`; `accept-trade` accepts v2.0, v2.1 and v3.0 (v2.x to be removed after launch)

## Completed v2.1 Workstreams

- Database: `commissioner_league_teams` and `commissioner_update_team` (service role, audited `TEAM_UPDATED`)
- Edge Function `commissioner-teams` (LIST / UPDATE, league-bound session)
- Commissioner Teams panel: collapsible, division cards, auto-save
- `accept-trade` accepts v2.0 and v2.1 and refuses v1.5.0
- Version tags (`?v=`) on scripts and styles. **Bump the tag with every Web Release.**

## Completed v2.0 Workstreams

Web Release v2.0 delivered League mode in seven build steps (PRs #34–#40), released in #41, with #42 closing public reads after launch:

- League-mode database: teams, trade revisions and assets, review status, commissioner login lockout
- `accept-trade` v2.0 and four Commissioner functions with league-bound sessions
- Practice / League switch, team pickers, Submit to league
- League Trade History with review badges and original submissions
- Commissioner area and correction mode (replaces Admin)
- Site-owner toolkit (one-line SQL in the Supabase dashboard) and a launch runbook
- Release docs, validation record (421 checks) and a baseline manifest addendum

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
- **Post-release structural refactor:** the browser source was split into separate modules for maintainability. Record: `archive/v1.4.0/REFACTOR_AUDIT_v1.4.0.md`.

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
node tests/ruleset-v5.0-candidate.test.js
```

The first loads `valuation.js` unchanged and checks it against the baseline; the second covers the Ruleset v5 engine (v5.1, v5.0 and v4.4 through its switches). Both must report every check as PASS.

Web v2.0 adds:

- `node tests/web-league-mode.test.js`: the page scripts in a fake DOM, including the snapshot check against the baseline.
- `node --experimental-strip-types tests/web-functions.test.mjs`: Edge Function logic.
- Python database suites (`tests/web-v2.0-db.test.py`, `tests/web-v2.0-owner-toolkit.test.py`, `tests/web-v2.1-teams.test.py`, `tests/web-v3.0-picks-db.test.py`, `tests/snallabot-import-db.test.py`, `tests/web-v4.0-db.test.py`, `tests/web-v4.5-db.test.py`, `tests/web-v5.0-owner-db.test.py`, `tests/web-v5.0-owner2-db.test.py`, `tests/web-v5.1-db.test.py`, `tests/web-v5.2-db.test.py`, `tests/manual-draft-rollover-db.test.py`, plus the import history, ledger, team ID and free-agent suites). They run against a scratch Postgres, never the live project.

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
- `league-mode.js` — Practice / League switch, league bar, team pickers, league submission
- `trade-history.js` — the entered league's read-only Trade History
- `commissioner.js` — Commissioner area and correction mode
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
- [[Web Release v4.0]]
- [[Web Release v3.1]]
- [[Web Release v3.0]]
- [[Web Release v2.1]]
- [[Web Release v2.0]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Architecture]]