# Architecture

The Madden League Trade Calculator architecture separates trade valuation, the calculator interface, league trade records, commissioner review, site-owner management, and league data imports.

The primary design principle is:

> Application features may evolve without silently changing the governed valuation Ruleset.

---

## Current Production Architecture

The current production baseline is:

**Web Release:** v5.2  
**Ruleset:** v5.1 (Ruleset v4.4 runs in shadow)

The web application is a responsive single-page application hosted on GitHub Pages. It is backed by Supabase (PostgreSQL and Edge Functions) for league data, trade records and protected operations.

The production application provides:

- **A Practice / League switch.** Practice evaluates trades without saving anything. League mode is entered by typing the league's name.
- **Tabs:** Calculator, How to Use, Rules, Trade History, Commissioner, and Owner (site owner only, after GitHub sign-in).
- **Trade building:** Player and Draft Pick entry, up to six assets per side, between two league teams in League mode.
- **Results:** trade evaluation, Fairness Score, Trade Intelligence and Suggested Correction.
- **Submit to league,** logging the trade as Unreviewed.
- **League Trade History,** with review-status badges and frozen evaluations.
- **Draft-pick ownership (v3.0):** each Draft Pick in League mode names the pick being traded ("Whose pick"), and submitted trades move picks to their new teams.
- **League context (v4.0):** each team's Win-now / Bubble / Rebuilding posture from the current export, with warnings, saved with each submission. Under Ruleset v5.0 it counts in trades between a human team and a CPU team.
- **Player picker (v4.5):** fills a player from the league's latest export; edits are flagged.
- **Two rulesets (v5.0):** each league has an official ruleset (v5.1 by default), and the other runs in shadow on every trade. Each box shows what a team gives.
- **Draft and exports (v5.1):** stale-export warnings for commissioners and the site owner; members see the two teams' picks, and Trade History names whose pick it was.
- **Feedback (v5.0, on from v5.1):** to the site owner, or to the league's commissioner.
- **A Commissioner area per league,** with a review queue, Mark reviewed / Correct / Reverse, team editing (v2.1), draft picks and export review (v3.0), league activity (v4.0), and an audit log.
- **Light and Dark mode.**

Ruleset v5.1 is the authority for trade valuation and verdict behavior, with Ruleset v4.4 in shadow (and official in any league the owner switches back).

## Source Layout

| File | Responsibility |
|---|---|
| `index.html` | Page structure; loads stylesheets and scripts in order |
| `styles.css` | Styling, responsive layout, Light/Dark palettes, league bar, badges, Commissioner area |
| `theme.js` | Light/Dark preference restore and apply |
| `valuation.js` | Ruleset v4.4 valuation engine (frozen at the `ruleset-v4.4-baseline` tag; runs in shadow) |
| `valuation-v5.js` | Ruleset v5.1 valuation engine (official); also gives v5.0 for corrections of v5.0 trades |
| `ruleset.js` | Chooses the official engine for the entered league; the other runs in shadow |
| `fair-trades.js` | The Fair Trades lessons: made-up trades loaded in Practice mode |
| `owner.js` | Owner mode: GitHub sign-in, leagues and their ruleset, Commissioner access, setup, curve, repairs, audit log, feedback inbox |
| `feedback.js` | The Feedback button and form: to the site, or to the league's commissioner (v5.1) |
| `league-mode.js` | Practice / League switch, league bar, team pickers, display-only team names, league submission, pick choices ("Whose pick") |
| `calculator-ui.js` | Calculator state, rendering, Trade Intelligence, the trade snapshot, duplicate protection, Submit to league |
| `trade-history.js` | The entered league's read-only Trade History, badges, original submissions |
| `commissioner.js` | Commissioner sign-in (or owner access), review queue, review actions, correction mode, Teams, Draft picks, Feedback, Exports, League activity and Shadow panels, the stale-export alert, audit log |
| `storage.js` | Browser-to-backend integration (`MaddenStorage`) |
| `supabase-config.js` | Public Supabase browser configuration |
| `supabase/` | Database migrations and Edge Functions |

Local scripts and `styles.css` load with a version tag (`?v=…`) that is bumped with every Web Release, so browsers don't mix cached old scripts with a new page.

Script load order: Supabase client, `supabase-config.js`, `storage.js`, `theme.js`, `valuation.js`, `valuation-v5.js`, `league-mode.js`, `ruleset.js`, `calculator-ui.js`, `fair-trades.js`, `trade-history.js`, `commissioner.js`, `owner.js`, `feedback.js`.

---

# Architectural Layers

## 1. Valuation Engine

The valuation layer determines:

- Player and Draft Pick Individual Asset Values
- Raw Package Value, package-quality compression and Adjusted Package Value
- Player/mixed acquisition protection and Draft-only protection
- FAIR evaluation, the verdict and the Fairness Score
- Suggested Correction and Trade Intelligence

This layer is governed by the active Ruleset. League mode, Trade History, review and imports must not silently modify it. `valuation.js` stays byte-for-byte the v4.4 baseline; Ruleset v5.1 lives in `valuation-v5.js`, with its contract curve as league data (refit after each draft).

---

## 2. Calculator Interface

The calculator collects the inputs the valuation engine needs and presents the result:

- Asset entry, editing, removal and reset
- Package presentation and Adjusted Values
- The verdict and Trade Analysis

Internally the two sides are **A** and **B**, and each side is what that team **receives**. From Web v5.0 the page shows each box as what a team **gives**, so the left box (headed **USER TEAM GIVES**, or team A's name in League mode) holds side B's assets, and the right box (**CPU TEAM GIVES**, or team B's name) holds side A's. The number over each box is the value of what that team gives. In League mode team A is the submitting team. This is display only: the engine, the snapshot and stored trades still use sides A and B.

**Display only.** The engine writes "User Team" / "CPU Team" into its text. League mode swaps in team names when displaying it, but the stored snapshot keeps the engine's text, so every record is exactly what the Ruleset produced.

---

## 3. League Trade Workflow

The flow is:

**Enter League → Choose Teams → Build Trade → Calculate → Submit (name, note) → Unreviewed → Commissioner Review**

- Calculating a trade never creates a record. Practice mode can't submit.
- Submitting opens a short form: your name (required), a note (optional), and a warning when the verdict isn't FAIR.
- Duplicate protection disables Submit while the same trade between the same two teams is unchanged since the last successful submission.

---

# Leagues and Access

- A **league** is identified by its **name**. Members type it to enter; there are no member accounts, so knowing the name is the access.
- Matching ignores case and extra spaces. Unknown names reveal nothing.
- A league is **ACTIVE** or **ARCHIVED**. Archived leagues are hidden from members.
- Each league has **32 teams**, loaded from the league's Snallabot export.
  - Each team has an abbreviation, city, nickname and division, and is either **USER** (human) or **CPU**.
  - Teams are matched by Madden's team ID, so relocations and new owners update in place.
- Each league has its own **commissioner password**, stored only as a bcrypt hash.

---

# Trade Record

A submitted trade becomes a persistent Trade Record with a unique Trade UUID and a stable, sequential Trade Number.

## Trade Record Metadata

- Trade UUID and Trade Number
- Submission timestamp
- Web Release and Ruleset version
- League, submitting team and other team
- Submitter name and note
- Review status (**UNREVIEWED**, **REVIEWED** or **REVERSED**), the pre-league flag and the current revision

## Trade Packages and Stored Evaluation

The record preserves both teams' assets with their original inputs and individual values, plus:

- Raw and Adjusted Package Values, and the Adjusted Gap
- The verdict, evaluation path and protection tier
- Required Target and FAIR Maximum (directional trades)
- Trade Intelligence and the Suggested Correction

The snapshot is built by `buildTradeSnapshot()` in `calculator-ui.js`. Its field names are a contract with `storage.js`, `accept-trade` and the database. In v2.0 it equals the v1.5.0 snapshot apart from `web_release: "v2.0"`. The league fields travel alongside it and are stored in their own columns.

## Revisions

Every evaluation of a trade is kept as a **revision**:

- **Revision 0** is the member's submission.
- Each commissioner **correction** adds the next revision, with a required reason.

The trade row shows the current revision; earlier ones are never overwritten. Assets are also stored per revision in a normalized table for auditing.

---

# Frozen Evaluation Snapshot

A historical Trade Record is a snapshot, not a live recalculation.

> Historical results preserve what the calculator determined when the trade was submitted, and when it was corrected.

A future Web Release or Ruleset must not silently overwrite a stored evaluation. An older trade keeps its original Web Release, Ruleset, values and verdict even after the calculator changes.

---

# Trade History

Trade History is the read-only view of **one league's** active trades, newest first. It's available only after entering a league; Practice mode shows none.

Each entry shows:

- The Trade Number, the date and the submitter
- The verdict and Fairness score
- Both teams' packages
- A **status badge**: Unreviewed, Reviewed, Corrected or Pre-league

Opening a trade shows the full frozen record. For a corrected trade, it can also load the original submission (revision 0) and the correction reason. Reversed trades aren't listed.

---

# Commissioner Layer

Each league's **Commissioner** area is separate from normal calculator use and requires that league's password.

- **Review queue:** unreviewed trades, oldest first. They're flagged when the verdict isn't FAIR, when both teams are human, or when a trade looks like a duplicate (same teams and assets within 24 hours, in either direction).
- **Mark reviewed:** sets REVIEWED, with an optional comment.
- **Correct:**
  - Loads the trade and its teams into the calculator.
  - The commissioner edits it, and the Ruleset re-runs as usual.
  - Saving (with a required reason) adds a revision and sets REVIEWED.
- **Reverse:** a required reason sets REVERSED and logically removes the trade. Nothing is erased.
- **All trades:** every active trade, so reviewed trades can still be corrected or reversed.
- **Teams (v2.1):** set each team to USER (human) or CPU and give it an owner label. Changes save automatically and are audited as `TEAM_UPDATED`, with before and after values. The team pickers and human-to-human flags follow at once. Owner labels never reach the public team list.
- **Draft picks (v3.0):** who owns each pick (7 rounds, current draft and the next two). Move a pick by hand (audited `PICK_OWNERSHIP_CHANGED`), and **Draft complete** to roll the years forward (`DRAFT_COMPLETED`).
- **Exports (v3.0):** the newest Snallabot exports with their health; **Mark current** (`SNAPSHOT_MARKED_CURRENT`).
- **League activity (v4.0):** moves between exports that no submitted trade explains, involving a human team; **Mark handled** with a note (`ROSTER_MOVE_HANDLED`). Traded players not linked to a Madden player, or not seen in game; **Link** (`TRADE_PLAYER_LINKED`). A posture warning is also a queue flag.
- **Audit log:** every action in the league.

The commissioner's name is self-reported audit metadata, not verified identity.

---

# Commissioner Authorization

The `commissioner-login` Edge Function checks the password in the database.

- **Lockout:** after **5 wrong passwords within 15 minutes**, sign-in for that league is refused for 15 minutes, even with the right password. A successful sign-in resets the count.
- **Session token:** a successful sign-in returns a signed token, `{version 2, role COMMISSIONER, leagueId, issuedAt, expiresAt}`, valid for **30 minutes**.
  - It's held in browser memory only (never in localStorage or sessionStorage). Sign out, a page reload or changing the league discards it.
  - Every protected function re-verifies the signature and uses the **league in the token**, so a commissioner can only act on their own league.
  - The old v1 Admin tokens aren't accepted.

Protected operations never rely on hiding interface controls; the backend enforces authorization.

---

# Site-Owner Layer

Only the site owner manages leagues. From Web v5.0 this is **Owner mode** on the website. The owner signs in with GitHub, and only the GitHub user ID in the owner entry is accepted. The `owner` function checks the sign-in and starts an owner session: the browser keeps a token, and the database keeps only its hash. The session ends after 30 days without use, on sign out, or on sign out everywhere. The database checks it on every action. Owner mode reuses the SQL functions below, so the dashboard still works as a fallback:

- Overview of leagues and teams
- Load or refresh teams from the latest Snallabot export, and fix a single team
- Set or reset a commissioner password (which also clears a lockout)
- Create, rename or archive a league
- Rotate the Snallabot import secret
- Move trades without a league into a league as **Pre-league**
- Set up draft-pick tracking, apply picks from trades logged before it, and set a pick's owner

Owner mode also switches a league's official ruleset, and opens any league's Commissioner area without the password (as **Site owner**). It covers the contract curve (compare, refit, fit the shape too), an audit log across leagues, and the feedback inbox. The SQL functions themselves can only be run from the dashboard; the website reaches them only through an owner session. Every owner change is recorded in the league's audit log as **site owner**.

---

# Persistence Layer

Trade Records, revisions, assets, league teams, Snallabot imports and Audit Records are stored in **Supabase** (PostgreSQL).

The persistence layer provides:

- Trade UUIDs and identity-generated Trade Numbers
- Revisions per trade, and normalized assets per revision
- League and team tables, and commissioner login attempts
- Raw Snallabot export snapshots, with the full bodies of the newest five kept, plus player, free-agent and standings history from every export
- Draft picks and every pick move (trade, reversal, correction, commissioner, site owner)
- Logical removal through `deleted_at`, so Trade Numbers are never reused

## Access Model

- The browser can't read the trade tables directly. It reads through functions that need the **league name**: league lookup, the team list, league trade history and trade revisions.
- **Submitting** goes through the `accept-trade` Edge Function. It validates the snapshot and league fields, then logs the trade, revision 0 and its assets in one database operation.
- **Commissioner sign-in, session checks, review actions, team editing, draft picks, exports and the audit log** go through `commissioner-login`, `commissioner-session-check`, `review-trade`, `commissioner-teams` (v2.1), `commissioner-picks` and `commissioner-snapshots` (v3.0), `commissioner-activity` (v4.0), and `commissioner-audit-log`.
- **Pick choices** for the trade form come from a league-name read function, like the team list.
- **Snallabot** sends exports to the `snallabot-import` function, authorized by a secret in its URL.
- **Multi-row writes** (submit, review, correct, reverse) each run inside a single database function, so they succeed or fail together. From v3.0 that includes checking and moving the trade's draft picks: a refused pick leaves no trade behind.

Migrations and functions are version-controlled under `supabase/`.

---

# Audit Record

Every review action, every owner change and every pre-league move creates a retained Audit Record. Each record holds:

- The action
- The timestamp
- The league
- The trade (where there is one)
- The actor's role and self-reported name
- The reason
- Details, such as the verdict before and after a correction

**Actions:**
- **Review:** `TRADE_REVIEWED`, `TRADE_CORRECTED`, `TRADE_REVERSED`.
- **Commissioner league data:** `PICK_OWNERSHIP_CHANGED`, `DRAFT_COMPLETED`, `SNAPSHOT_MARKED_CURRENT` (v3.0); `ROSTER_MOVE_HANDLED`, `TRADE_PLAYER_LINKED` (v4.0).
- **Owner changes:** `LEAGUE_CREATED`, `LEAGUE_RENAMED`, `LEAGUE_STATUS_CHANGED`, `COMMISSIONER_PASSWORD_SET`, `IMPORT_SECRET_ROTATED`, `TEAM_UPDATED`.
- **History move:** `PRE_LEAGUE_MIGRATION`.
- **Kept from v1.x:** `TRADE_DELETED`, for deletions made with the old Admin.

The integrity rule is unchanged:

> A trade should not disappear unless its Audit Record is successfully retained.

---

# Identifier Integrity

Trade UUIDs, Trade Numbers and Audit Event UUIDs are stable identifiers. A reversed or deleted Trade Number is never reused, so historical references stay unambiguous.

---

# Data Flow

**Member path**

**Enter League**  
↓  
**Trade Inputs → Official Ruleset Engine (v5.1; v4.4 in shadow) → Evaluation**  
↓  
**Submit to league**  
↓  
**Trade Record (Unreviewed, revision 0)**  
↓  
**League Trade History**

**Commissioner path**

**Commissioner sign-in (league password)**  
↓  
**Review queue**  
↓  
**Mark reviewed / Correct (new revision) / Reverse**  
↓  
**Audit Record**

**League data path**

**Madden franchise → Snallabot export → `snallabot-import` → stored snapshot**  
↓  
**Site owner loads teams**

---

# Historical Data Boundary

League history is descriptive. Trade Records and imported league data must not automatically:

- Modify Player or Draft Pick values
- Change acquisition multipliers, FAIR windows or verdict thresholds
- Retune Trade Intelligence
- Create new valuation rules

Historical evidence may support future research, but changing the valuation engine requires a separately approved Ruleset change (as Ruleset v5.0 was).

---

# Current vs. Earlier Architecture

## Web Release v1.3.0 and earlier

The calculator and trade evaluation, without persistence.

## Web Release v1.4.0

Added User Team / CPU Team presentation, Accept & Log, persistent Trade Records with frozen snapshots, public Trade History, and a protected Admin area with a shared password, logical deletion and an Audit Log.

## Web Release v1.5.0

Changed valuation, not architecture: it introduced Ruleset v4.4.

## Web Release v2.0

Added League mode:

- Leagues, teams, revisions and review status.
- Per-league commissioner passwords, with league-bound sessions and a lockout.
- The Commissioner area, replacing Admin and its shared password.
- League-scoped history, which closed the public read of all trades.
- The site-owner toolkit.

Practice mode stopped logging. Existing trades moved into the main league as Pre-league.

## Web Release v2.1

Added commissioner team editing: the Commissioner Teams panel, the `commissioner-teams` function, and two service-role database functions. `accept-trade` stopped accepting v1.5.0, and version tags were added to scripts and styles.

## Web Release v3.0

Added draft-pick ownership and snapshot review: `draft_picks` and `pick_moves`, pick checks and moves inside submit and review, the "Whose pick" field, the `commissioner-picks` and `commissioner-snapshots` functions, and the Draft picks and Exports panels. The trade snapshot (`web_release` v3.0) adds `pick_id` to each asset.

## Web Release v3.1

Draft picks are entered by Timing, Round and the actual Pick number (current draft) or Early / Mid / Late (future). The calculator builds the same Ruleset v4.4 pick label from those answers, so valuation is unchanged; the trade snapshot (`web_release` v3.1) adds `pick_number`.

## Web Release v4.0

Added the League context FYI and League activity: `trades.posture` (the posture shown, saved outside the frozen evaluation), `roster_move_reviews`, the `league_posture_inputs` read, the commissioner activity functions, and the `commissioner-activity` Edge Function. The trade snapshot (`web_release` v4.0) is otherwise unchanged; the submission adds `posture`.

## Web Release v4.5

Added the League-mode player picker (fills a player from the latest export; hand edits are flagged), the optional injury rating, the contract curve as league data, and shadow mode: the Ruleset v5.0 candidate valued every trade beside v4.4 without changing official results (`trades.shadow`, the `commissioner-shadow` function and the Shadow panel).

## Web Release v5.0

Ruleset v5.0 became official, with v4.4 in shadow permanently. Each league has an official ruleset (`leagues.official_ruleset`), and `ruleset.js` loads both engines and picks the official one; corrections keep the trade's own ruleset. Also added: the "gives" layout, a bigger desktop page, Owner mode (GitHub sign-in, the `owner` function and owner sessions) and the Feedback button (switched off).

## Web Release v5.1

No ruleset change. Import history keeps each player's rookie year and draft round; `maybe_draft_rollover` runs Draft complete (audited as SYSTEM) once a complete export shows 100+ rostered players from the current draft class, and refits the contract curve from that export. It runs lazily from the members' curve read, the Commissioner Draft picks list and the Owner league list. `league_export_status` (with `leagues.export_stale_hours`) drives the stale-export warning; `league_shadow_tally` the Owner tally; `trade_pick_origins` the pick labels in Trade History. League feedback adds `feedback.audience` and the `commissioner-feedback` function. The automatic rollover has been switched off since December 26, 2026 (`leagues.auto_draft_rollover`).

## Current Production: Web Release v5.2

Ruleset v5.1 became official: cornerstone ages by position, with a two-year fade. `valuation-v5.js` holds v5.1, and its switches also give v5.0, so a correction to a v5.0 trade is still judged by v5.0. Leagues on v5.0 were moved to v5.1, and Owner mode switches between v5.1 and v4.4. Import history also keeps each player's draft pick number. `accept-trade` accepts only Web Release v5.2, with the league's official ruleset.

## Future Development

- **Next ruleset:** Phase 6, part 2 (league-wide calibration from a full season of history), with the current ruleset in shadow.

See [[Ruleset v5.0 Roadmap]].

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
- [[Web Release v5.2]]
- [[Web Release v4.0]]
- [[Web Release v3.1]]
- [[Web Release v3.0]]
- [[Web Release v2.1]]
- [[Web Release v2.0]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Ruleset v5.0 Roadmap]]
