# Releases

The Madden League Trade Calculator versions its web application and valuation Ruleset independently.

A Web Release can change the application, interface, documentation, or supporting functionality without requiring a new valuation Ruleset.

A Ruleset version changes the governed trade-evaluation framework.

---

## Current Production Baseline

### Web Release v5.2 | Ruleset v5.1

**Status:** Current production baseline (released December 26, 2026)  
**Release theme:** Cornerstones fade out by position instead of losing everything at 27  
**Ruleset impact:** **Yes,** for cornerstones only. New trades are judged by Ruleset v5.1, with v4.4 in shadow. Trades already logged keep their ruleset.

#### Highlights

- **Cornerstone ages by position:** full through 26 (HB), 27 (CB, WR, TE, S, EDGE), 28 (OT, DT, IOL, LB) or 29 (QB), then fading over two years. The extra return owed fades with it.
- **Elite HBs** rated above 90 keep more of it, up to the OT ages at 95.
- No player's value goes down.
- New **Franchise Cornerstones** card on the Rules tab.
- **Draft complete** is manual again: the automatic draft rollover is switched off.

#### Updates since release

- **Fair Trades tab** (December 26, 2026): how to build a fair trade, with four made-up trades to fix in Practice mode. See [[Build a Fair Trade]].
- **Both roles are required** for every player before there's a verdict, and commissioners get a **Check these roles** flag. Values and verdict rules don't change.
- **Pick a player** has its own list: search by name, position or OVR. The player card also stays open while the roster loads.
- **Last season's record** counts in the offseason and preseason.

#### Validation

- Automated suites all PASS: Ruleset v4.4 regression 64 / 64, Ruleset v5 engine 106 / 106, browser 308 / 308, Edge Functions 249 / 249, and 24 new database checks. `valuation.js` (v4.4) is unchanged.

Full details: [[Web Release v5.2]], `docs/releases/RELEASE_NOTES_v5.2.md` and `docs/validation/VALIDATION_v5.2.md`.

---

## Previous Releases

### Web Release v5.1 | Ruleset v5.0

**Status:** Previous release (released November 29, 2026)  
**Release theme:** The draft rolls over by itself, stale-export warnings, members' draft picks, whose pick it was, league feedback  
**Ruleset impact:** **None.** Ruleset v5.0 stays official, with v4.4 in shadow. Values, verdicts and stored trades are unchanged.

#### Highlights

- **The draft rolls over by itself** once a complete Snallabot export shows the new draft class on rosters (switched off December 26, 2026; use **Draft complete**).
- **Stale-export warning** for commissioners and the site owner after 72 hours without a complete export (changeable per league).
- **Draft picks these two teams own** under the trade in League mode.
- **Trade History** names whose pick each traded pick was.
- **League feedback:** members can send feedback to their league's commissioner. Feedback is switched on.
- The Owner league list shows each league's **Shadow tally** and current draft.

#### Validation

- Automated suites all PASS: Ruleset v4.4 regression 64 / 64, Ruleset v5.0 89 / 89, browser 306 / 306, Edge Functions 242 / 242, and 51 new database checks. `valuation.js` (v4.4) is unchanged.

Full details: [[Web Release v5.1]], `docs/releases/RELEASE_NOTES_v5.1.md` and `docs/validation/VALIDATION_v5.1.md`.

### Web Release v5.0 | Ruleset v5.0

**Status:** Previous release (released November 29, 2026)  
**Release theme:** Ruleset v5.0, the "gives" layout and a bigger desktop page, and Owner mode  
**Ruleset impact:** **Yes.** New trades are judged by Ruleset v5.0. Ruleset v4.4 runs beside it in shadow on every trade, and a league can be switched back to it. Trades already logged keep their ruleset.

#### Highlights

- **Ruleset v5.0:**
  - contract value against the league's usual pay (no cap tiers)
  - aging by position
  - durability from the injury rating
  - late 1sts closer to early 2nds, with 2nds and 3rds valued by pick
  - long snappers valued
  - posture in trades with a CPU team
  - like-for-like swaps and 1.5 points of give in the FAIR range
- Each box shows what that team **gives**. A bigger desktop page. **Who counts as a starter?** on every player card.
- **Owner mode** for the site owner (sign in with GitHub):
  - every league and its ruleset switch
  - Commissioner access in any league
  - new league setup and management, the contract curve and repairs
  - an audit log across leagues and the feedback inbox
- **Feedback** button, *Coming soon* until the owner turns it on.
- The **Excel workbook is retired**.

#### Validation

- Automated suites all PASS: Ruleset v4.4 regression 64 / 64, Ruleset v5.0 89 / 89, browser 281 / 281, Edge Functions 219 / 219, and 105 new database checks. `valuation.js` (v4.4) is unchanged.
- Launched November 29, 2026.

Full details: [[Web Release v5.0]], `docs/releases/RELEASE_NOTES_v5.0.md` and `docs/validation/VALIDATION_v5.0.md`.

### Web Release v4.5 | Ruleset v4.4

**Status:** Previous release (released November 29, 2026)  
**Release theme:** Player picker and Ruleset v5.0 shadow testing  
**Ruleset impact:** None for members. Ruleset v4.4 stays official; the Ruleset v5.0 candidate runs alongside it for the commissioner only.

#### Highlights

- **Pick a player** in League mode: choose a player from the team giving him, from the league's latest export (roster, IR, practice squad). Every field but the roles is filled; every field stays editable, and changed fields are marked **edited** for the commissioner.
- **Injury rating** (optional, League mode): filled by the picker; it doesn't change today's verdict.
- Commissioner **Shadow** panel: where the Ruleset v5.0 candidate and v4.4 disagree, what drove it, and a call on each trade (v4.4 right / v5.0 right / neither), counting toward the approval check.

#### Validation

- Automated suites all PASS (Ruleset regression 64 / 64, v5.0 candidate 87 / 87, 74 new database checks). `valuation.js` unchanged.
- Live launch check: **COMPLETE** (live since November 29, 2026).

Full details: [[Web Release v4.5]], `docs/releases/RELEASE_NOTES_v4.5.md` and `docs/validation/VALIDATION_v4.5.md`.

---

### Web Release v4.0 | Ruleset v4.4

**Status:** Previous release (released November 27, 2026)  
**Release theme:** League activity and trade posture FYI  
**Ruleset impact:** None.

#### Highlights

- **League context (FYI)** in League mode: each team is **Win-now** (.600+), **Bubble** or **Rebuilding** (.400 or worse) from the current export's record, with a strength that builds from week 4 to full at week 9. Records and the week can be corrected.
- Warnings when a human team **sells while winning** or **buys veterans while rebuilding**. Information only; saved with each submission, shown in Trade History, and flagged in the review queue.
- Commissioner **League activity**: unlogged moves to check (Mark handled, with a note), traded players to link, and other moves.

#### Validation

- Automated suites all PASS (Ruleset regression 64 / 64, 37 new database checks). `valuation.js` unchanged.
- Live launch check: **COMPLETE** (release-owner sign-off).

Full details: [[Web Release v4.0]], `docs/releases/RELEASE_NOTES_v4.0.md` and `docs/validation/VALIDATION_v4.0.md`.

---

### Web Release v3.1 | Ruleset v4.4

**Status:** Previous release (released November 27, 2026)  
**Release theme:** Simpler draft-pick entry  
**Ruleset impact:** None.

#### Highlights

- A Draft Pick asks **Timing**, then **Round (1–7)**, then the actual **Pick number (1–32)** for the current draft, or **Projected** Early / Mid / Late for future picks (1st round also Unknown; rounds 4–7 round only).
- Current-draft 2nd and 3rd-round picks count as Early (1–10), Mid (11–21) or Late (22–32). Values are unchanged.
- Current picks show as **Pick 2.14** in the calculator and Trade History.

#### Validation

- Automated suites all PASS (Ruleset regression 64 / 64). `valuation.js` unchanged.
- Live launch check: **COMPLETE** (release-owner sign-off).

Full details: [[Web Release v3.1]], `docs/releases/RELEASE_NOTES_v3.1.md` and `docs/validation/VALIDATION_v3.1.md`.

---

### Web Release v3.0 | Ruleset v4.4

**Status:** Previous release (released November 27, 2026)  
**Release theme:** Draft-pick ownership and snapshot review  
**Ruleset impact:** None.

#### Highlights

- Every league tracks **who owns each pick**: all 7 rounds for the current draft and the next two.
- In League mode, each Draft Pick has **Whose pick** (the giving team's picks for that round and year). If only one fits, it's chosen for you.
- Submitted trades **move picks automatically**. A reversal moves them back; a correction re-applies them.
- Commissioner **Draft picks** panel: see and move picks by hand, and **Draft complete** after the draft.
- Commissioner **Exports** panel: each Snallabot export's health, and **Mark current**.

#### Validation

- 13 automated suites, all PASS (Ruleset regression 64 / 64). `valuation.js` unchanged.
- Live launch check: **COMPLETE** (release-owner sign-off).

Full details: [[Web Release v3.0]], `docs/releases/RELEASE_NOTES_v3.0.md` and `docs/validation/VALIDATION_v3.0.md`.

### Web Release v2.1 | Ruleset v4.4

**Status:** Previous release (released November 24, 2026)  
**Release theme:** Commissioner team editing  
**Ruleset impact:** None.

#### Highlights

- A **Teams** panel in the Commissioner tab. It starts collapsed ("32 teams, 6 human") and opens to division cards with one line per team.
- Set each team to **Human or CPU** and give it an **owner label**, which only commissioners see. Changes save automatically.
- Changes reach the team pickers and the review queue's human-to-human flag right away, and are recorded in the audit log as **Team updated**.
- Trades can no longer be logged from the old v1.5.0 page.
- Scripts and styles carry a version tag, so browsers load the new files after an update.

#### Validation

- 8 automated suites, all PASS (Ruleset regression 64 / 64). `valuation.js` unchanged.
- Live launch check: **COMPLETE** (release-owner sign-off).

Full details: [[Web Release v2.1]], `docs/releases/RELEASE_NOTES_v2.1.md` and `docs/validation/VALIDATION_v2.1.md`.

### Web Release v2.0 | Ruleset v4.4

**Status:** Previous release (released November 22, 2026)  
**Release theme:** League mode  
**Ruleset impact:** None. Every value and verdict is calculated exactly as in v1.5.0.

#### Highlights

- **Practice / League** switch. Practice is for trying trades and no longer logs anything.
- **League mode:** enter your league by name, choose your team and the other team, and **Submit to league** with your name and an optional note.
- Trades are logged as **Unreviewed**. Trades that aren't FAIR can be submitted and are flagged.
- **Trade History** shows only your league's trades, with **Unreviewed / Reviewed / Corrected / Pre-league** badges and the original submission of corrected trades.
- A **Commissioner** area per league replaces Admin. It has its own password, a review queue with flags, **Mark reviewed / Correct / Reverse**, and an audit log.
- Existing history moved into the main league as **Pre-league**, and the shared Admin password was retired.
- Trades can only be read through a league name.

#### Validation

- Automated suites: **421 checks across 7 suites, all PASS**. These include Ruleset v4.4 regression 64 / 64, with every parity scenario giving the same result as v1.5.0.
- `valuation.js` is unchanged from the v4.4 baseline.
- Live launch and smoke test: **COMPLETE** (release-owner sign-off).

Full details: [[Web Release v2.0]], `docs/releases/RELEASE_NOTES_v2.0.md` and `docs/validation/VALIDATION_v2.0.md`.

### Web Release v1.5.0 | Ruleset v4.4

**Status:** Previous release  
**Release theme:** Draft Pick revaluation, continuous value curves, tighter verdicts  
**Ruleset impact:** Yes — new Ruleset v4.4

Web Release v1.5.0 introduces Ruleset v4.4. Ruleset v4.3 was drafted during development but never released; its Draft Pick changes are part of v4.4.

### Ruleset v4.4 Highlights

- First-round picks raised: 1.01 = **100** down to 1.16 = **80**, then 1.17 = **80** down to 1.32 = **50**
- Rounds 2–7 raised; Future 1sts re-anchored to the new curve
- Exact first-round slots are Current draft only; Future 1sts are Next year or Two years away
- Draft-only 1.01 / 1.02–1.03 protection depends on which pick it is
- **OT** replaces LT; CB and WR raised to **1.20x**
- Smooth curves for OVR, aging (every player), contract length, and draft timing
- Players scaled so first-round picks carry about **1.74x** their v4.2 weight against players
- FAIR range tightened from 8% to **5%**
- Verdicts measure how far a trade lands outside the FAIR range: QUESTIONABLE under 5%, UNFAIR under 15%, LEAGUE-BREAKING 15%+
- New **Fairness Score** (0–100) and favored team, shown with the verdict and as an eighth Trade Intelligence read

### Validation

- Automated Ruleset v4.4 regression (`tests/ruleset-v4.4.test.js`): **64 / 64 PASS**
- `accept-trade` function deployed before release: **COMPLETE**
- Desktop/mobile browser smoke: **COMPLETE** (release-owner sign-off)
- Excel/Web parity (v4.4 reference workbook): **16 / 16 PASS** (LibreOffice recalculation)
- Desktop Excel recalculation: **COMPLETE** (release-owner sign-off, November 22, 2026)

Full details: [[Web Release v1.5.0]] and `docs/releases/RELEASE_NOTES_v1.5.0.md`.

### Web Release v1.4.0 | Ruleset v4.2

**Status:** Previous release (frozen)  
**Release theme:** Trade History, Administration & UX  
**Ruleset impact:** None

Web Release v1.4.0 turns the calculator into a persistent trade-record application while keeping Ruleset v4.2 as the valuation authority.

#### Highlights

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

#### Validation

- Automated Ruleset v4.2 scenario regression: **24 / 24 PASS**
- Excel/Web scenario parity: **17 / 17 PASS**
- Desktop Excel recalculation: **COMPLETE** (release-owner sign-off)
- v1.4.0 integration validation: **PASS**
- Security/source review: **PASS**
- Desktop/mobile browser smoke: **COMPLETE** (release-owner sign-off)
- Final technical gate: **PASS**

Full details: [[Web Release v1.4.0]] and `docs/releases/RELEASE_NOTES_v1.4.0.md`.

#### Post-release Maintenance

After release, a structural refactor split the browser application into separate files (`styles.css`, `theme.js`, `valuation.js`, `calculator-ui.js`, `trade-history.js`, `admin.js`) for maintainability. The refactor has been merged to `main`.

It does not create a new Web Release or Ruleset and does not intentionally change valuation, snapshot fields, persistence, Admin, deletion, Audit, Trade History, or theme behavior.

Validation record: `archive/v1.4.0/REFACTOR_AUDIT_v1.4.0.md`

A later maintenance change added the inline **Accept & Log** confirmation step (Cancel / Accept & Log) and cleaned up encoding artifacts in two v1.4.0 records. Ruleset impact: none.

---

#### Ruleset v4.2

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

## Planned Releases

These releases were planned in November 2026. **Ruleset v4.4 was the valuation authority for every release until v5.0.** The releases before v5.0 added league features without changing how trades are valued.

| Release | Ruleset | Planned theme |
|---|---|---|
| **Web v2.0** | v4.4 | **Released November 22, 2026.** League mode: enter your league's name, build a trade between real league teams, and submit it for Commissioner review. Each league gets a protected Commissioner area. |
| **Web v2.1** | v4.4 | **Released November 24, 2026.** Commissioner team editing on screen (human / CPU, owner label). |
| **Web v3.0** | v4.4 | **Released November 27, 2026.** Draft-pick ownership: picks follow submitted trades ("Whose pick"); Commissioner Draft picks and Exports panels. |
| **Web v3.1** | v4.4 | **Released November 27, 2026.** Draft picks entered by Timing, Round and Pick number (Early / Mid / Late for future picks). |
| **Web v4.0** | v4.4 | **Released November 27, 2026.** League context (FYI) with trade posture; Commissioner League activity (unlogged moves, trade player links). |
| **Web v4.5** | v4.4 | **Released November 29, 2026** (planned as v4.1). **Shadow mode and the player picker.** The v5.0 candidate runs next to v4.4 without changing official results; choosing a player fills in his details from the league's exports (every field stays editable). |
| **Web v5.0** | **v5.0** | **Released November 29, 2026.** **Ruleset v5.0.** Valuation changes tested in shadow mode become official, with v4.4 kept in shadow. Also: each box shows what that team **gives** (headings User Team / CPU Team, or the team names), a display change only; an **Owner mode** for the site owner (new league setup, running leagues, repairs, oversight); and a feedback button, shown as *Coming soon* at first. |
| **Web v5.1** | v5.0 | **Released November 29, 2026.** Automatic draft rollover, stale-export warning, members' draft picks, whose pick it was in Trade History, league feedback for commissioners, Shadow tally in Owner mode. |
| **Web v5.2** | **v5.1** | **Released December 26, 2026.** Cornerstones fade out by position; the automatic draft rollover is switched off. |

Plans can change. Release notes for each version are published when it ships.

### Ruleset v5.0

Ruleset v5.0 shipped with **Web Release v5.0**. It was proposed from the league's logged trades and exports, tested in shadow mode against v4.4, and adopted with v4.4 kept running in shadow permanently as a safety net (instead of waiting for a separate approval gate).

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
- v1.5.0
- v2.0
- v2.1
- v3.0
- v3.1
- v4.0
- v4.5
- v5.0
- v5.1
- v5.2

From November 2026, Web Releases use **two-part numbers** (v2.0, not v2.0.0). v1.5.0 keeps its name.

- A **major** release (v2.0, v3.0, v4.0) changes how data is stored or adds a new way of using the site.
- A **minor** release (such as v2.1) adds features on top.
- Fixes are recorded as maintenance on the current release.

### Ruleset

**What valuation framework governs the calculator?**

Examples:

- v4.1
- v4.2
- v4.4
- v5.0
- v5.1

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
