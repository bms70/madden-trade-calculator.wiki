# V5 GitHub Project Setup

How to set up the GitHub Project for Ruleset v5.0 / Web v5.0, and every issue to create in it. Drafted 2026-11-21, after Phase 0.

- **Part 1** sets up labels, milestones, the project, its fields, views and automation, about 20 minutes in total.
- **Part 2** lists 36 issues, ready to paste:
  - Phase 0: 5 issues, closed on creation as the record.
  - Phase 1: 7 issues.
  - Web v2.0: 10 issues.
  - Web v3.0: 7 issues.
  - Phases 3–9: one tracking issue each, broken down when you get there.

Issue IDs such as `[P1-3]` go in the titles so the "Blocked by" lines can name issues before GitHub gives them numbers.

---

# Part 1 — Setup walkthrough

## Step 1. Create one label

Repo → **Issues** → **Labels** → **New label**.

| Name | Color | Description |
|---|---|---|
| `baseline-file` | `#B60205` (red) | Touches a file in the v4.4 baseline manifest: re-run the regression and explain it in the PR |

Phase and type go in project fields (Step 4), not labels, so there's nothing else to create. Keep GitHub's default labels.

## Step 2. Create milestones

Repo → **Issues** → **Milestones** → **New milestone**. Leave due dates blank. Copy the descriptions as shown.

| Title | Description |
|---|---|
| `Phase 0 – Baseline freeze` | Freeze Ruleset v4.4 / Web v1.5.0 as the v5 baseline. No release |
| `Phase 1 – League data foundation` | Sample schema, capture spike, Gate A. No release |
| `Web v2.0 – League mode` | League mode, review queue, per-league commissioner password |
| `Web v3.0 – Imports` | Snallabot imports, snapshots, pick-ownership screen |
| `Web v3.1 – League-aware calculator` | Pickers that pre-fill fields, audit view, suggestions |
| `Web v4.0 – Ledger` | Transaction ledger of approved league trades |
| `Web v4.x – Context, calibration, shadow` | League context, posture FYI, calibration lab, shadow mode |
| `Phase 7 – v5.0 proposal` | Model proposal and league approval packet. No release |
| `Web v5.0 + Ruleset v5.0` | The v5.0 release |

After you create the Phase 0 issues (Part 2), close the `Phase 0 – Baseline freeze` milestone.

## Step 3. Create the project

1. Click your profile picture (top right) → **Your projects** → **New project**.
2. Choose the **Board** template.
3. Name it `Ruleset v5.0 / Web v5.0` and click **Create project**.
4. In the project, open **⋯** (top right) → **Settings**:
   - **Short description:** `Plan and track Ruleset v5.0 / Web v5.0. Docs: docs/roadmap/v5/`
   - **README:** paste the text below.
   - **Visibility:** Public or Private. Public matches the repo; Private keeps planning to yourself.
5. Link the repo: go to the repo → **Projects** tab → **Link a project** → choose the new project.

README text:

```
Tracks Ruleset v5.0 / Web v5.0.

- Plan and decisions: docs/roadmap/v5/ (charter, phase plan, assumptions and risks, open questions)
- Baseline: Ruleset v4.4 / Web v1.5.0, tag ruleset-v4.4-baseline, manifest docs/roadmap/v5/V5_BASELINE_MANIFEST_v4.4.md
- Branches: v5/phase-<n>-<topic>, release/web-v<x.y>, feature/web-v<x.y>-<topic>, fix/<topic>, v5/ruleset-v5.0
- Every PR says "Closes #<issue>" so its card moves to Done on merge.
```

## Step 4. Set up the fields

In the project, click **⋯** (top right) → **Settings** → **Fields**.

**Status** is already there. Edit its options to these five, in order:

| Option | Meaning |
|---|---|
| Backlog | Defined, waiting on something |
| Ready | Can start now; nothing blocking it |
| In Progress | Being worked on, on a branch |
| Testing | PR open; regression, parity or smoke test running |
| Done | Merged or closed as complete |

Rename "Todo" to Backlog, add Ready, keep In Progress, add Testing, keep Done. Drag them into this order.

**Add a field** → **Single select** → `Phase`. Options: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`.

**Add a field** → **Single select** → `Type`. Options:

| Option | Use for |
|---|---|
| Docs | Specs, plans, records, wiki |
| Spike | Investigation or capture; produces findings, not product |
| Feature | Site or backend behavior |
| Migration | Database or snapshot-contract change |
| Release | The release-close issue for a milestone |
| Maintenance | Fixes and checks on the live release |
| Valuation | Ruleset work (Phases 6–9 only) |
| Tracking | A phase placeholder, broken down later |

Milestone and Labels are built-in fields, so you don't need to create them.

## Step 5. Set up views

**View 1: Board** (already exists). Rename it `Board`. In its **⋯** menu:
- Column by: **Status**.
- Fields shown on cards: Milestone, Phase, Type, Labels.
- Filter: `-type:Tracking`. This keeps the Phase 3–9 placeholders off the working board.

**View 2: Roadmap table.** **+ New view** → **Table**. Name it `By phase`.
- Group by **Phase**, sort by **Title**.
- Columns: Title, Status, Milestone, Type, Assignees.

**View 3: Releases.** **+ New view** → **Board**. Name it `By release`.
- Column by **Milestone**.
- Filter: `is:open`.

## Step 6. Turn on automation

In the project, click **⋯** → **Workflows**. Turn on the workflows below and click **Save and turn on workflow** for each:

| Workflow | Setting |
|---|---|
| **Auto-add to project** | Repository `madden-trade-calculator`, filter `is:issue,pr is:open` |
| **Item added to project** | Set Status: **Backlog** |
| **Item closed** | Set Status: **Done** |
| **Pull request merged** | Set Status: **Done** |
| **Item reopened** | Set Status: **In Progress** |
| **Pull request linked to issue** | Set Status: **Testing** (if your plan shows it) |

With auto-add on, every issue you create in Part 2 lands on the board in Backlog by itself.

## Step 7. Create the issues

For each issue in Part 2:

1. Repo → **Issues** → **New issue** (choose **Blank issue** if asked).
2. Paste the **title** and the **body** (the text inside the grey box).
3. In the right sidebar, set **Milestone**, plus **Labels** where one is listed.
4. Click **Create**.
5. On the issue page, in the **Projects** box on the right, set **Phase**, **Type** and **Status** as listed.

Then add the dependencies. On each issue with a "Blocked by" line:

1. In the right sidebar, find **Relationships** → **Mark as blocked by**.
2. Pick the issue or issues listed.

Create issues in the order below, so the blocking issue always exists first.

**Phase 0:** after creating each issue, close it: **Close issue** → **Close as completed**. Then close the Phase 0 milestone.

## Step 8. The working loop

1. Pick a **Ready** card and move it to **In Progress**.
2. Branch by the approved model, for example `v5/phase-1-schema` or `feature/web-v2.0-league-switch`.
3. Open the PR with `Closes #<issue number>` in the description. Add `baseline-file` if it touches a manifest file. The card moves to Testing.
4. Merge with a **merge commit**, then delete the branch. The card moves to Done.
5. When an issue's blockers are all Done, move it from Backlog to Ready.

Claude includes `Closes #N` in every PR description from now on.

---

# Part 2 — Issues

Every body ends with **Ruleset impact**, matching the issue format on the Development wiki page. "None" means `valuation.js` and the v4.4 verdicts don't change.

## Phase 0 — Baseline freeze (create, then close as completed)

All five: Milestone `Phase 0 – Baseline freeze`, Phase `0`, Status `Done`.

### [P0-1] V5 project charter
Type: Docs

```
Write docs/roadmap/v5/V5_PROJECT_CHARTER.md: scope, goals, non-goals, decisions, phase/release map, roles, authority order, change control, releases and branching.

Acceptance criteria
- [x] Charter merged to main
- [x] Project copy saved (claude/v5-project-charter.md)

Done in PR #26 (merge c88c7d7).

Ruleset impact: None.
```

### [P0-2] V5 assumptions and risks register
Type: Docs

```
Write docs/roadmap/v5/V5_ASSUMPTIONS_AND_RISKS.md: every open assumption and known risk, each with an owner and the phase where it gets resolved.

Acceptance criteria
- [x] 17 assumptions (A1–A17) and 20 risks (R1–R20) recorded
- [x] Merged to main; project copy saved

Done in PR #26.

Ruleset impact: None.
```

### [P0-3] v4.4 baseline manifest and regression run
Type: Docs

```
Write docs/roadmap/v5/V5_BASELINE_MANIFEST_v4.4.md listing every file that makes up Ruleset v4.4 / Web v1.5.0, with SHA-256, git blob ID, size and the commit it was taken from.

Acceptance criteria
- [x] 12 baseline files hashed from main a0703dd
- [x] node tests/ruleset-v4.4.test.js: 64 / 64 PASS
- [x] Web parity replay of the 16 parity scenarios: 16 / 16 PASS
- [x] Desktop Excel sign-off noted as pending (tracked in P1-6)

Done in PR #26.

Ruleset impact: None. Baseline frozen.
```

### [P0-4] v5 branching model and baseline tag
Type: Docs

```
Propose and approve the v5 branching model, and tag the baseline.

Acceptance criteria
- [x] Branching model approved 2026-11-21 (Q21): v5/phase-*, release/web-v*, feature/web-v*-*, fix/*, v5/ruleset-v5.0
- [x] Tag ruleset-v4.4-baseline on a0703dd pushed
- [x] v5/phase-0-baseline branch deleted after merge

Done in PR #26 plus the tag.

Ruleset impact: None.
```

### [P0-5] Wiki update for Phase 0
Type: Docs

```
Update the wiki for Phase 0.

Acceptance criteria
- [x] Ruleset v5.0 Roadmap page: Phase 0 status, new v5 docs listed, baseline tag noted
- [x] Development page: Phase 0 summary and "Branching for v5 work" section
- [x] Pushed and published

Ruleset impact: None.
```

## Phase 1 — League data foundation

All: Milestone `Phase 1 – League data foundation`, Phase `1`.

### [P1-1] Sample normalized schema (SQL)
Type: Docs · Status: Ready

```
Draft the sample normalized schema for league mode and imports as a SQL file in docs/roadmap/v5/ (a design draft, not a migration).

Acceptance criteria
- [ ] Tables: leagues, teams (32 per league), league_trades with review status (unreviewed / reviewed / reversed), trade audit records, import_snapshots with raw payloads, players, draft_pick_ownership
- [ ] Every league-owned table carries league_id (A17)
- [ ] Commissioner password stored per league as a hash; only the site owner creates leagues
- [ ] Shows how existing trade history maps into the first league as pre-league (A13)
- [ ] Doesn't modify supabase/migrations/ or any existing table
- [ ] V5_LEAGUE_DATA_SPEC.md links to it

Ruleset impact: None.
```

### [P1-2] Temporary capture receiver
Type: Spike · Status: Ready

```
Set up a temporary receiver for the main-league Snallabot capture.

Options: webhook.site (as in the solo-league test, no code) or a temporary Supabase Edge Function that logs request paths and bodies. Decide and document which.

Acceptance criteria
- [ ] Receiver URL ready, with a secret path segment
- [ ] Records the request path, headers and body of each export request
- [ ] Easy to shut down after the capture
- [ ] If an Edge Function: on a v5/phase-1-capture branch, never merged into the live site's functions

Ruleset impact: None.
```

### [P1-3] Capture spike on the main league
Type: Spike · Status: Backlog
Blocked by: [P1-2]

```
The commissioner points the main league's Snallabot export at the temporary receiver and runs one full export.

Record
- [ ] Platform label used in the path (cross-play league)
- [ ] Every route path received (roster, team, standings, weekly, free agents)
- [ ] The free-agent payload
- [ ] Whether any payload carries the week or the offseason stage (A3 / Q18)
- [ ] Payload sizes per route (A14 / R19)
- [ ] Whether the path shape /<secret>/<platform>/<leagueId>/<route> holds, with no auth header (A8)

Then shut the receiver down. Store anonymized samples only; don't commit the secret URL.

Ruleset impact: None.
```

### [P1-4] Update field mapping and league data spec from the capture (Gate A)
Type: Docs · Status: Backlog
Blocked by: [P1-3]

```
Fold the capture findings into the Phase 1 docs and confirm Gate A.

Acceptance criteria
- [ ] V5_FIELD_MAPPING.md "Still unknown" section resolved
- [ ] V5_LEAGUE_DATA_SPEC.md "Still to confirm" section resolved
- [ ] V5_ASSUMPTIONS_AND_RISKS.md: A3, A8, A9, A10, R8 updated
- [ ] Sample schema (P1-1) adjusted if the capture changes it
- [ ] Gate A recorded as confirmed (or not) in RULESET_V5.0_ROADMAP.md
- [ ] Project copies and wiki Roadmap page updated

Ruleset impact: None.
```

### [P1-5] Map cap-hit units and role options to the export
Type: Docs · Status: Backlog
Blocked by: [P1-3]

```
Check that imported values can fill the calculator's existing inputs without changing v4.4 (A11).

Acceptance criteria
- [ ] Calculator cap-hit unit confirmed from valuation.js / calculator-ui.js, plus the conversion from raw export dollars
- [ ] Current / projected role options listed, plus what the export can suggest (depth chart)
- [ ] Years remaining and years in the league mapped, including the rule that 0 can't be entered for years remaining
- [ ] Recorded in V5_FIELD_MAPPING.md; A11 closed

Ruleset impact: None. Read-only check of governed files.
```

### [P1-6] Desktop Excel recalculation sign-off for the v4.4 workbook
Type: Maintenance · Status: Ready
Label: baseline-file (record only, no file change expected)

```
Open reference/Madden League Trade Calculator v4.4.xlsx in desktop Excel, recalculate, and confirm the 16 parity scenarios match the web results (R13).

Acceptance criteria
- [ ] Recalculated in desktop Excel with no formula errors (MINIFS, hidden helper columns AK–AZ)
- [ ] 16 / 16 scenarios match docs/validation/PARITY_REPORT_v1.5.0_RULESET_v4.4.md
- [ ] Parity report updated from "pending" to signed off, with date
- [ ] Workbook unchanged (hash still matches the baseline manifest), or any change explained as a manifest addendum
- [ ] R13 closed

Ruleset impact: None.
```

### [P1-7] Confirm the deployed accept-trade matches the repo
Type: Maintenance · Status: Ready

```
Make sure the live accept-trade function is the version recorded in the baseline manifest (A15).

Steps: npx.cmd supabase functions download accept-trade into a scratch folder, then compare index.ts with the repo copy (git blob 0a2999f, accepts v1.4.0/v4.2 and v1.5.0/v4.4).

Acceptance criteria
- [ ] Deployed code matches the repo, or it's redeployed from the repo
- [ ] A15 closed

Ruleset impact: None.
```

## Phase 2a — Web v2.0 League mode

All: Milestone `Web v2.0 – League mode`, Phase `2`, Status `Backlog`. Branch: `release/web-v2.0`, with one `feature/web-v2.0-<topic>` branch per issue.

### [V2-1] Web v2.0 design spec
Type: Docs
Blocked by: [P1-1]

```
Write docs/roadmap/v5/V5_WEB_V2.0_SPEC.md: screens, flows, the v2 snapshot contract, and the migration and rollback plan.

Acceptance criteria
- [ ] League / Practice switch; league-name entry; my team / other team pickers
- [ ] Submit flow: logged immediately as Unreviewed; unfair verdicts allowed and flagged
- [ ] Commissioner area per league: review queue, mark Reviewed, correct, reverse with reason
- [ ] Snapshot v2 fields: league_id, team IDs, review status, submitter name, reviewer, original and corrected snapshots
- [ ] Migration plan: backup, pre-league history, rollback (R4)
- [ ] accept-trade version pairs for v2.0 / v4.4
- [ ] Practice mode unchanged

Ruleset impact: None. Stays v4.4.
```

### [V2-2] Database migration: leagues, teams, league trades, audit
Type: Migration
Blocked by: [V2-1]

```
Add the league tables as new Supabase migrations.

Acceptance criteria
- [ ] leagues (name, commissioner password hash), teams (32 seeded per league), league trade fields (league_id, team IDs, review status, reviewer, timestamps), review and correction audit records
- [ ] Row-level security: public can read a league's trades by league; writes only through Edge Functions
- [ ] Applied to a test project or branch database first
- [ ] Existing tables and functions keep working for v1.5.0

Ruleset impact: None.
```

### [V2-3] Per-league commissioner password and session
Type: Feature
Blocked by: [V2-2]

```
Replace the shared Admin password with a commissioner password per league.

Acceptance criteria
- [ ] Commissioner login scoped to one league; session can't act on another league
- [ ] Existing admin-login / admin-session-check / delete-trade / admin-audit-log functions updated or replaced
- [ ] Old shared password retired at v2.0 launch
- [ ] Passwords stored hashed; never in the browser bundle

Ruleset impact: None.
```

### [V2-4] accept-trade and snapshot contract v2
Type: Migration
Label: baseline-file
Blocked by: [V2-2]

```
Update buildTradeSnapshot() and accept-trade for league trades.

Acceptance criteria
- [ ] Snapshot adds the v2 fields from V2-1; practice snapshots unchanged
- [ ] accept-trade accepts v2.0 / v4.4 (and keeps v1.5.0 / v4.4 during the switchover)
- [ ] Function deployed BEFORE the release PR merges
- [ ] node tests/ruleset-v4.4.test.js: 64 / 64 PASS
- [ ] New hashes for calculator-ui.js and accept-trade recorded as a manifest addendum; valuation.js hash unchanged

Ruleset impact: None. Contract change only.
```

### [V2-5] League / Practice switch and team pickers
Type: Feature
Blocked by: [V2-2]

```
Add league mode to the calculator page.

Acceptance criteria
- [ ] League / Practice switch; Practice is the default and behaves exactly as v1.5.0
- [ ] League mode: enter the league name, then pick my team and the other team (CPU or human)
- [ ] Unknown league name shows a clear message; no league is created
- [ ] Every calculator field stays editable
- [ ] Works in light and dark mode, desktop and mobile

Ruleset impact: None.
```

### [V2-6] League trade history
Type: Feature
Blocked by: [V2-4]

```
Show each league's trades, including review status.

Acceptance criteria
- [ ] History filtered to the entered league
- [ ] Unreviewed / Reviewed / Reversed shown on each trade; reversed trades hidden or marked
- [ ] Corrected trades show the corrected snapshot, with the original available
- [ ] Practice-mode history view unchanged (pre-league trades shown as pre-league)

Ruleset impact: None.
```

### [V2-7] Commissioner review queue
Type: Feature
Blocked by: [V2-3], [V2-4]

```
Give each commissioner a review queue of Unreviewed trades.

Acceptance criteria
- [ ] Queue lists Unreviewed trades, with unfair verdicts flagged
- [ ] Mark Reviewed
- [ ] Correct values: re-runs v4.4, keeps both snapshots, writes an audit record
- [ ] Reverse with a reason: logical removal plus an audit record, like today's Delete Trade
- [ ] Human-to-human trades reviewed by the commissioner alone

Ruleset impact: None.
```

### [V2-8] Migrate existing trade history into the first league
Type: Migration
Blocked by: [V2-2]

```
One-time migration of current trade history into the main league, marked pre-league (A13, R4).

Acceptance criteria
- [ ] Backup taken before migration and saved in backups/
- [ ] All existing trades assigned to the main league, marked pre-league, review status Reviewed
- [ ] Audit log preserved
- [ ] Counts before and after match; rollback tested on the test database

Ruleset impact: None. Frozen evaluations unchanged.
```

### [V2-9] Site-owner league creation
Type: Feature
Blocked by: [V2-2]

```
Let only the site owner create leagues and set their commissioner passwords.

Acceptance criteria
- [ ] Owner-only path (protected function or documented SQL script) to create a league, seed 32 teams and set the commissioner password
- [ ] Members can't create leagues
- [ ] Main league created through this path

Ruleset impact: None.
```

### [V2-10] Web v2.0 release
Type: Release
Label: baseline-file
Blocked by: [V2-3], [V2-4], [V2-5], [V2-6], [V2-7], [V2-8], [V2-9]

```
Release Web v2.0 (Ruleset v4.4).

Checklist
- [ ] accept-trade and migrations deployed before merge
- [ ] Regression 64 / 64 PASS; baseline re-hashed against the manifest, differences explained
- [ ] Smoke test: practice mode unchanged; league submit, review, correct, reverse
- [ ] docs/releases/RELEASE_NOTES_v2.0.md and docs/validation/ record
- [ ] README, wiki (Releases, Web Release v2.0, Using the Calculator) and in-app How to Use / Rules tabs updated
- [ ] In-app label shows Web v2.0 / Ruleset v4.4 (R18)
- [ ] release/web-v2.0 merged to main with a merge commit; tag v2.0 and GitHub Release created

Ruleset impact: None. Ruleset stays v4.4.
```

## Phase 2b — Web v3.0 Imports

All: Milestone `Web v3.0 – Imports`, Phase `2`, Status `Backlog`. Branch: `release/web-v3.0`.

### [V3-1] Snallabot import receiver
Type: Feature
Blocked by: [P1-4], [V2-10]

```
Supabase Edge Function that receives Snallabot exports at a secret URL per league.

Acceptance criteria
- [ ] Route shape from the capture (P1-4); secret per league, rotatable by the commissioner
- [ ] Rejects unknown secrets; no data becomes current on receipt
- [ ] Handles every route seen in the capture

Ruleset impact: None.
```

### [V3-2] Import snapshots and raw payload storage
Type: Migration
Blocked by: [V3-1]

```
Store each export burst as one import snapshot, keeping the raw payloads.

Acceptance criteria
- [ ] Snapshot table with league_id, received time, season (calendarYear), week / stage if sent
- [ ] Raw payloads kept per snapshot, with a retention rule sized from the capture (R19)
- [ ] Storage use checked against the Supabase plan (A14)

Ruleset impact: None.
```

### [V3-3] Normalize teams and players
Type: Feature
Blocked by: [V3-2]

```
Turn raw payloads into league teams and players using V5_FIELD_MAPPING.md.

Acceptance criteria
- [ ] Position mapping, including OT and LS (LS has no v4.4 value; stored but hidden from pickers)
- [ ] OVR, age, dev trait, cap hit (converted units from P1-5), years remaining, years in league
- [ ] Unmapped fields kept in the raw payload, not dropped

Ruleset impact: None.
```

### [V3-4] Validation diagnostics and marking a snapshot current
Type: Feature
Blocked by: [V3-3]

```
Commissioner reviews each snapshot before it becomes current.

Acceptance criteria
- [ ] Diagnostics: missing teams, unmapped positions, odd values, counts per team
- [ ] Commissioner marks a snapshot current; auto update can deliver data but never makes it current
- [ ] Previous current snapshot kept

Ruleset impact: None.
```

### [V3-5] Draft-pick ownership screen
Type: Feature
Blocked by: [V2-10]

```
Picks aren't exported (A12), so the commissioner maintains them.

Acceptance criteria
- [ ] Commissioner screen to set which team owns each pick (current draft slots, future rounds)
- [ ] Changes audited
- [ ] Feeds the owned-pick selector planned for Web v3.1

Ruleset impact: None.
```

### [V3-6] Companion App backup import
Type: Feature
Blocked by: [V3-3]

```
Accept Companion App exports as a backup source into the same snapshot pipeline (R9).

Acceptance criteria
- [ ] Companion payloads land as import snapshots like Snallabot ones
- [ ] Rosters marked unavailable while the Companion Rosters export is broken
- [ ] Can be deferred to v3.1 if Companion is still broken at release

Ruleset impact: None.
```

### [V3-7] Web v3.0 release
Type: Release
Label: baseline-file
Blocked by: [V3-1], [V3-2], [V3-3], [V3-4], [V3-5]

```
Release Web v3.0 (Ruleset v4.4).

Checklist
- [ ] Exit check: one real league snapshot loads without changing v4.4 valuation
- [ ] accept-trade and migrations deployed before merge (if the contract changes)
- [ ] Regression 64 / 64 PASS; baseline re-hashed against the manifest
- [ ] Release notes, validation record, README, wiki and in-app tabs updated
- [ ] release/web-v3.0 merged with a merge commit; tag v3.0 and GitHub Release created

Ruleset impact: None. Ruleset stays v4.4.
```

## Phases 3–9 — Tracking issues

One placeholder per phase, broken into real issues when the previous release ships. All: Type `Tracking` (except P9, which is `Valuation`), Status `Backlog`.

### [P3] Phase 3 — League-aware calculator
Milestone `Web v3.1 – League-aware calculator` · Phase `3` · Blocked by: [V3-7]

```
Break down when Web v3.0 ships.

Scope (V5_PHASE_PLAN.md)
- Team selector from imported teams; player picker pre-fills every field, all fields editable
- Owned-pick selector fed by the pick-ownership screen
- Audit view: imported vs submitted values side by side, edits highlighted (R12)
- Suggestions only: role from depth chart, future first tier from standings
- LS hidden from pickers; still enterable by hand

Exit: a normal trade can be built mostly by picking real league assets.

Ruleset impact: None.
```

### [P4] Phase 4 — Transaction ledger
Milestone `Web v4.0 – Ledger` · Phase `4` · Blocked by: [P3]

```
Break down when Phase 3 ships.

Scope
- Normalized store of approved league trades (teams, players, picks, season, week or stage) with frozen v4.4 values
- Duplicate detection; roster-diff detection between snapshots as evidence only
- Snapshot-contract change: major release, accept-trade deployed before merge

Exit: completed trades can be queried consistently.

Ruleset impact: None.
```

### [P5] Phase 5 — League context
Milestone `Web v4.x – Context, calibration, shadow` · Phase `5` · Blocked by: [P4]

```
Break down when Web v4.0 ships.

Scope
- League context panel beside the verdict, separate from official values
- Trade posture FYI for both teams (Win-now / Bubble / Rebuilding, strength and weight); warning for a human owner whose trade cuts against their situation
- Scheme fit, cap room, positional need, injuries / durability
- Posture inputs (week, stage, record) are manual fields pre-filled from imports (A3)

Exit: members can tell official v4.4 valuation from descriptive context.

Ruleset impact: None. FYI only.
```

### [P6] Phase 6 — Historical calibration lab
Milestone `Web v4.x – Context, calibration, shadow` · Phase `6` · Blocked by: [P4], [P1-6]

```
Break down when Phase 5 ships.

Scope
- Commissioner-only replay of logged and imported history under frozen v4.4
- Gap analysis by asset class, position, premium status, draft timing, quantity-for-quality and posture
- Measure actual trades per season (A1); document sample-size limits (R10)
- Starting values for posture effect sizes (Q20 / A7)

Exit (Gate B): repeatable evidence for what to keep, retune, add or reject.

Ruleset impact: None. Analysis only.
```

### [P7] Phase 7 — v5.0 model proposal
Milestone `Phase 7 – v5.0 proposal` · Phase `7` · Blocked by: [P6]

```
Break down when Phase 6 reports.

Scope: classify each candidate Keep / Retune / Add / Reject with evidence
- Trade posture (CPU raise-only A2, human small effect, squared ramp weeks 4–9, offseason fade Q19 / A6, strength by record A5)
- Long snapper position value (0.50 assumed, A4)
- Durability, position-specific aging, development trajectory, cap efficiency
- Guardrails: every input enterable by hand; premium-asset protection never loosened (R11); combined formulas kept out of member docs

Exit (Gate C): league approval packet with exact rule spec, impact vs v4.4, regression spec.

Ruleset impact: Proposal only.
```

### [P8] Phase 8 — Shadow mode
Milestone `Web v4.x – Context, calibration, shadow` · Phase `8` · Blocked by: [P7]

```
Break down when the Phase 7 proposal is approved.

Scope
- v5 candidate as a separate engine file running alongside v4.4 (A16); valuation.js unchanged
- Differences logged and shown to the commissioner in Admin
- Expanded regression including posture and premium-asset edge cases

Exit (Gate D): stable results, documented disagreements, league approval.

Ruleset impact: None official. Candidate runs in shadow.
```

### [P9] Phase 9 — Ruleset v5.0 + Web v5.0
Milestone `Web v5.0 + Ruleset v5.0` · Phase `9` · Type `Valuation` · Blocked by: [P8]

```
Break down when Gate D passes. Branch: v5/ruleset-v5.0.

Scope
- CANONICAL_RULESET_v5.0.md, web engine and reference workbook implementations, member guide
- Regression report, Excel/Web parity, cross-file audit, release and archive records
- accept-trade updated for v5.0 / v5.0 and deployed before merge
- v4.4 archived under archive/ruleset-v4.4/

Ruleset impact: Yes. New Ruleset v5.0.
```
