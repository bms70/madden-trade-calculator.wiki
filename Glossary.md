# Glossary

Quick-reference definitions for the Madden League Trade Calculator.

This page is intended to make project terminology easier to understand.

For governed valuation rules, the canonical Ruleset specification remains authoritative.

---

# Calculator Terms

## Asset

A Player or Draft Pick included in a trade package.

The current calculator supports up to six assets per side.

## Individual Asset Value

The calculated value of a single Player or Draft Pick before package-quality treatment is applied.

## Raw Package Value

The combined Individual Asset Value of the assets in a package before package-quality adjustments.

## Adjusted Package Value

The package value after package-quality treatment.

Assets are ranked by Individual Asset Value and receive the applicable package credit.

Adjusted Package Value is used in the broader trade evaluation.

## Adjusted Gap

The relative difference between the two Adjusted Package Values.

Adjusted Gap is used in the 5% even-trade FAIR path. Under Ruleset v4.4, verdict severity is measured from the FAIR range (see Distance Outside the FAIR Range), not from the Adjusted Gap.

## Package Quality

The system that gives greater weight to the strongest assets in a package.

Under Ruleset v4.4, ranked assets receive:

1. 100%
2. 90%
3. 75%
4. 60%
5. 50%
6. 50%

## Full Internal Precision

Calculations and governed comparisons use unrounded internal values.

Displayed values may be rounded for readability.

Display rounding does not determine the verdict.

---

# Player Protection Terms

## Eligible Player

A Player eligible for Player/mixed-trade protection.

Under Ruleset v4.4, the Player must have complete required Player information and a positive Individual Asset Value.

## Selected Player

The highest eligible positive-value Player selected from a package for Player/mixed protection evaluation.

## Protected Acquisition Side

When one package receives the higher selected Player, that receiving package becomes the Protected Acquisition Side.

The applicable acquisition multiplier determines the return required from the counter-package.

## Standard Player Acquisition

The standard Player acquisition protection tier.

Ruleset v4.4 requires a **1.10x** return.

## Franchise Cornerstone

A premium Player protection tier.

Qualification includes:

- 87+ OVR
- Superstar or X-Factor
- Young enough for his position (Rulesets v4.4 and v5.0: 26 or younger)

The tier includes, at full strength:

- 1.25x individual scarcity treatment
- 1.20x acquisition requirement

Under Ruleset v5.1 both fade over two years. See **Cornerstone Fade** under Ruleset v5 Terms.

## Elite QB

The highest current Player acquisition protection tier.

Qualification includes:

- QB
- 90+ OVR
- Superstar or X-Factor
- Age 31 or younger (Rulesets v4.4 and v5.0: 26 or younger)

The acquisition requirement is **1.30x**. Under Ruleset v5.1 it's full through 29, then fades to the standard 1.10x at 32.

## Required Target

The minimum counter-package value required by the applicable directional acquisition test.

## Evaluation Path

The route the calculator used to reach the verdict, stored with every logged trade:

- `DIRECTIONAL` — Player/mixed protection applies to one side
- `POSITIVE_PLAYER_TIE` — the top eligible Players on each side are exactly equal; the 5% Adjusted Gap test applies
- `NO_ELIGIBLE_PLAYER` — neither side has an eligible positive-value Player; the 5% Adjusted Gap test applies
- `DRAFT_ONLY` — both sides contain only Draft Picks

## FAIR Maximum

The upper end of the directional FAIR window.

Under Ruleset v4.4, the FAIR Maximum is the Required Target × 1.05.

## Exact Cross-Package Player-Value Tie

A condition where the selected eligible positive-value Players on the two packages have exactly equal values.

Ruleset v4.4 sends this condition to the 5% Adjusted Gap path.

Protection tier does not break an exact cross-package tie.

---

# Draft Terms

## Draft Pick

A Draft asset valued using the current Draft Pick schedule and applicable timing.

## Draft Timing

The treatment applied based on how far away the Draft Pick is.

Ruleset v4.4 uses a smooth yearly discount:

- Current draft: 1.00x
- Next year: 0.85x
- Two years away: 0.72x

Exact first-round slots (1.01–1.32) are Current draft only. Future 1sts are Next year or Two years away.

## Pick Number

The actual pick in the current draft (1–32), entered as Madden shows it (Web v3.1). Shown with its round, for example **Pick 2.14**. A 1st-round pick is valued at that slot; a 2nd or 3rd-round pick counts as Early (1–10), Mid (11–21) or Late (22–32).

## Projected (Early / Mid / Late)

How a future pick (Next year or Two years away) is entered: where that team's pick is expected to land. The 1st round also has **Unknown**. Rounds 4–7 have one value, so they need only the round (Web v3.1).

## Whose Pick

The League-mode field (Web v3.0) that names which actual pick is being traded: one of the giving team's picks for that round and year, shown as **own** or **via** the team it came from. When a trade is submitted, the chosen picks move to their new teams.

## Current Draft Year

The next draft the league will hold (for example 2028 during the 2027 season). **Current draft** timing means this year's picks; **Next year** and **Two years away** are the two after it. The commissioner moves it forward with **Draft complete**.

## Draft Complete

The Commissioner action (Web v3.0) used after the draft: the used picks are retired, next year becomes the current draft, and a new year of picks is added, each team owning its own. The contract curve refits from the next complete export. Web v5.1 could also do this automatically; that's been switched off since December 26, 2026.

## Stale Export

From Web v5.1: no complete Snallabot export within the league's warning time (72 hours unless the site owner changes it), or a newest export that arrived incomplete. The Commissioner tab and the Owner league list show a warning.

## Draft-Only Trade

A trade containing Draft Picks without Players.

Draft-only trades use the applicable Draft acquisition protection and FAIR treatment.

## Meaningful Trade-Up

A Draft-only transaction where the stronger acquired Draft asset triggers additional acquisition protection under the current Ruleset.

---

# Verdict Terms

## FAIR Range

The range a counter-package must land in to be FAIR: Required Target through Required Target × 1.05, or an Adjusted Gap of 5% or less on the even-trade path.

## Distance Outside the FAIR Range

How far a trade misses the FAIR range, measured from the nearest edge. Falling short and overpaying are measured the same way. Ruleset v4.4 uses this distance to set the verdict.

## FAIR

The trade is inside the applicable FAIR range.

## QUESTIONABLE

The trade is under 5% outside the FAIR range.

## UNFAIR

The trade is 5% to under 15% outside the FAIR range.

## LEAGUE-BREAKING

The trade is 15% or more outside the FAIR range.

## Fairness Score

A 0–100 score shown with every verdict. Trades inside the FAIR range score 100; the score falls off smoothly the further outside the range a trade lands (about 84 at 5% outside, about 21 at 15%).

## Favored Team

For a trade that is not FAIR, the team the trade benefits: the acquiring team when the return is short, the other team when the return is above the FAIR Maximum.

## ADD ASSETS

The calculator does not yet have a complete trade to evaluate.

## SET ROLES

Shown in place of a verdict while a player still needs a **current role** or a **projected role** (his spot on the new team). Every player needs both.

## Suggested Correction

The calculated package adjustment required to enter the applicable FAIR range.

---

# Trade Intelligence

## Trade Intelligence

The calculator's explanatory layer.

Ruleset v4.4 provides eight reads:

1. Primary Read
2. Best Asset
3. Raw Value
4. Adjusted Value
5. Draft Capital
6. Package Structure
7. Fairness Score
8. Suggested Correction

Trades logged under Ruleset v4.2 keep their original seven reads.

## Primary Read

The main explanation of the evaluation path governing the current trade.

## Best Asset

A comparison of the strongest individual asset received by each package.

## Draft Capital

The Trade Intelligence view focused on Draft Pick value contained in each package.

## Package Structure

The Trade Intelligence view describing relevant package-quality or quantity-for-quality effects.

---

# League, Trade History and Commissioner Terms

## Practice Mode

The default mode: the calculator without a league. Nothing is saved.

## League Mode

The mode for real league trades. You enter a league by typing its name, choose two teams and submit agreed trades.

## League Name

The name members type to enter a league. Case and extra spaces don't matter. There are no member accounts, so knowing the name is the access.

## Your Team / Other Team

The two teams chosen in League mode. Your team (the submitting team) is team A, on the left; the other team is team B, on the right. From Web v5.0 each box is headed by the team that **gives** those assets, so your box holds what you give (engine side B). The names replace "User Team" / "CPU Team" on screen only.

## User Team

The left team in Practice mode (**USER TEAM GIVES** from Web v5.0; **User Team Receives** before), and the name of side A in the engine's text.

## CPU Team

The right team in Practice mode (**CPU TEAM GIVES** from Web v5.0; **CPU Team Receives** before), and the name of side B in the engine's text.

## Human Team / CPU Team (league)

A league team is **USER** (human-run) or **CPU**. It is first taken from the league's Snallabot export, and the commissioner can change it in the Teams panel (v2.1). A trade between two human teams is flagged for the commissioner.

## Owner Label

A short note naming who runs a team (for example a gamertag), set by the commissioner in the Teams panel. Only visible in the Commissioner area.

## Teams Panel

The Commissioner area's collapsible list of the league's teams, grouped by division, where each team's Human / CPU setting and owner label are edited. Changes save automatically (v2.1).

## Draft Picks Panel

The Commissioner area's collapsible list of who owns each pick, by team (its own picks and the ones it got from others), where a pick can be moved by hand for a trade made outside the calculator (Web v3.0).

## Exports Panel

The Commissioner area's list of the newest Snallabot exports with their health. **Mark current** records which export the league is on (Web v3.0).

## Submit to League

The League-mode action that logs an agreed trade, with your name and an optional note. The trade is logged as **Unreviewed**. Calculating a trade alone never creates a record.

## Accept & Log Trade

The v1.4.0–v1.5.0 action that logged a trade from the calculator. It was replaced by Submit to league in v2.0.

## Duplicate-State Protection

Submit to league stays disabled while the same trade between the same two teams is unchanged since the last successful submission, preventing accidental double logging.

## Trade Record

A persistent record of a submitted trade.

The record preserves:

- Trade UUID and Trade Number
- Submission timestamp
- League, both teams, submitter name and note
- Trade packages and calculated values
- Verdict and Trade Intelligence
- Web Release and Ruleset
- Review status and current revision

## Trade Number

The stable, sequential number shown for a trade (for example, **Trade #12**). Reversed or deleted Trade Numbers are never reused.

## Trade UUID

The unique internal identifier of a Trade Record, referenced by Audit Events.

## Frozen Evaluation Snapshot

The stored calculator result of a trade. It preserves what the calculator determined at the time, rather than recalculating later.

## Revision

One frozen evaluation of a trade. **Revision 0** is the member's submission, and each commissioner correction adds the next one. Earlier revisions are never overwritten.

## Review Status

Where a trade stands in review:

- **Unreviewed:** waiting for the commissioner.
- **Reviewed:** checked, possibly after a correction.
- **Reversed:** removed from Trade History, with a reason.

## Corrected

The Trade History badge for a reviewed trade whose values the commissioner fixed. The original submission can still be viewed.

## Pre-league

A trade logged before league mode (v1.x), moved into the main league at the v2.0 launch.

## Trade History

The read-only view of the entered league's active trades, newest first, with status badges.

## Commissioner

The person who reviews a league's trades. Each league has its own commissioner password.

## Commissioner Session

The temporary signed authorization created after the commissioner password is entered. It lasts 30 minutes, works only for that league, and ends with **Sign out**, a page reload or leaving the league.

## Lockout

After 5 wrong commissioner passwords within 15 minutes, sign-in for that league is refused for 15 minutes. The site owner can clear a lockout by resetting the password.

## Review Queue

The commissioner's list of Unreviewed trades, oldest first, with flags: not FAIR, human to human, or a possible duplicate.

## Mark Reviewed / Correct / Reverse

The three commissioner actions:

- **Mark reviewed** sets Reviewed, with an optional comment.
- **Correct** edits the trade in the calculator and adds a revision (reason required).
- **Reverse** removes the trade from Trade History (reason required). Nothing is erased.

## Correction Mode

The calculator state used to correct a trade. A bar shows **Save correction** and **Cancel**, and the Submit button is hidden.

## Commissioner Name

The name the commissioner enters, recorded with every action. It is self-reported, not authenticated identity.

## Site Owner

The person who manages leagues, teams and commissioner passwords, using one-line SQL functions in the Supabase dashboard (the owner toolkit).

## Audit Record

The retained record created for every review action, owner change and history move.

## Audit Event ID

A stable unique identifier assigned to an Audit Record.

## Audit Log

The Commissioner area's read-only view of the league's Audit Records.

## Logical Deletion

Removing a trade from Trade History while preserving the record, its Trade Number and its evaluation. Reversing a trade is a logical deletion.

## `TRADE_DELETED`

The Audit action recorded by the v1.x Admin's Delete Trade. It's kept in history; v2.0 uses `TRADE_REVERSED`.

## Admin (retired)

The v1.4.0–v1.5.0 password-protected maintenance area with one shared password. It was replaced in v2.0 by the per-league Commissioner area.

## Atomic Operation

The integrity requirement that a change and its Audit Record succeed together. If the Audit Record can't be retained, nothing changes.

## Snallabot Export

League data (teams, rosters, standings) sent from the league's Madden franchise by the Snallabot Discord bot to the calculator's backend. League teams are loaded from it.

---

# Release and Governance Terms

## Web Release

The version of the application.

Examples include:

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
- v5.2 (current)

A Web Release may change application functionality without changing the valuation Ruleset.

## Ruleset

The governed trade-valuation and evaluation framework.

The current production Ruleset is **v5.1**, with **v4.4** running in shadow (and official in any league switched back).

## Canonical Ruleset

The authoritative repository specification for the governed valuation Ruleset.

## Regression Testing

Testing used to confirm that governed behavior remains correct after implementation changes.

## Cross-File Audit

Validation that the governed implementation, documentation, and release artifacts are aligned.

## Release Gate

A required validation condition that must be satisfied before a release is considered ready.

## Production Baseline

The current governed and validated application/Ruleset pairing used as the authoritative starting point for future development.

---

# League Data and Research Terms

## League Data Foundation

The model for structured League, Team, Player, Draft Asset, and Transaction information, built through Web v2.0–v4.5.

## Source-Independent Import Layer

The normalization layer (import history) that keeps league integration from depending permanently on one data source. Snallabot is the current source.

## League Transaction Ledger

The normalized historical record of completed league transactions.

It links each league trade to the real players in the Snallabot exports. Since Web v4.0 the commissioner's **League activity** panel shows moves it can't explain and players it couldn't link.

## League Context

Descriptive league-aware information shown beside the verdict. The first piece is the **trade posture FYI** (Web v4.0); roster, scarcity, Draft-capital or historical-market context may follow.

League Context does not change official valuation, except trade posture under Ruleset v5.0 in a trade between a human team and a CPU team.

## Trade Posture

A team's situation from its record: **Win-now** (.600 or better), **Bubble**, or **Rebuilding** (.400 or worse), with a strength that grows from week 4 to full at week 9. Shown as an FYI in League mode since Web v4.0, with warnings for human teams selling while winning or buying veterans while rebuilding. Under Ruleset v5.0 it counts in a trade between a human team and a CPU team (see **Trade Posture** under Ruleset v5.0 Terms); otherwise it's information only.

## Historical Calibration

Analysis of completed league transactions to identify repeatable model gaps rather than isolated trade outcomes. Part 1 (trade replay) informed Ruleset v5.0; part 2 (league-wide history over a full season) informs the next ruleset.

## Candidate Ruleset

A proposed future Ruleset that is still undergoing analysis and validation and does not yet govern official trades.

## Shadow Mode

A validation approach in which the official production Ruleset and another Ruleset evaluate the same transactions in parallel. It tested the v5.0 candidate in Web v4.5, and from Web v5.0 the previous ruleset runs in shadow permanently (see **Shadow** under Ruleset v5 Terms).

The ruleset in shadow does not govern official trades.

---

# Documentation Terms

## Repository

The version-controlled source for application code, canonical Ruleset specifications, validation records, release records, reference implementations, roadmaps, and historical artifacts.

## Wiki

The human-readable project handbook.

The Wiki explains the project but does not replace governed repository artifacts.

## Archive

The preserved repository area for historical release and Ruleset artifacts.

Archived material should remain separate from active development.

---

# Ruleset v5 Terms

Entries above that say "Ruleset v4.4" apply to Rulesets v5.0 and v5.1 too, unless a term below changes them. Terms marked v5.0 also apply to v5.1.

## Cornerstone Fade

Ruleset v5.1: a cornerstone's bonus and protection are full through age 26 (HB), 27 (CB, WR, TE, S, EDGE), 28 (OT, DT, IOL, LB) or 29 (QB). The next year two-thirds is left, the year after one-third, then none. An HB rated above 90 keeps more of it, up to the OT ages at 95.

## Official Ruleset

The ruleset a league's members see, **v5.1** by default from Web Release v5.2 (v5.0 before). The site owner can switch a league to **v4.4** and back in Owner mode. Each trade keeps the ruleset it was submitted under.

## Shadow

The other ruleset, which runs on every League trade in the background. Its result is stored for the commissioner's **Shadow** panel, and members never see it. With v5.1 official, v4.4 runs in shadow permanently.

## Usual Pay

What players of a given position, OVR and experience (rookie or veteran) usually earn in the league. It's taken from the league's own export as a smooth curve and refreshed once a season, after the draft. Under v5.0 a player's **Contract** value compares his cap hit with it: a bargain is worth up to about 5% more, and an overpay up to about 5% less.

## Durability

A small reduction from the **injury rating**: none at 88 or higher, down to 8% at 75 or lower.

## Aging Start

The age at which a player's value starts to decline. Under v5.0 it depends on position: HB 28; WR, CB, S, LB, EDGE and FB 30; OT, IOL, TE, DT and QB 31; K, P and LS 33. It's one year later for 80+ OVR.

## Trade Posture

A team's situation from its record and the week: **Win-now**, **Bubble** or **Rebuilding**. Under v5.0, in a trade between a human team and a CPU team, a Win-now CPU team's starters cost more, and a warned human team's receipts count less. Otherwise it's information only.

## Like-for-Like Swap

A Player trade where the two selected Players play the same position and are within 5% of each other. Under v5.0 it uses the 5% Adjusted Gap path, with no acquisition premium.

## Point Tolerance

The 1.5 adjusted-value points of give on each side of the FAIR range under v5.0. It keeps one late pick from swinging a small trade.

## Gives

From Web Release v5.0, each box on the calculator shows what that team **gives**. The engine still values what each team receives, and stored trades are unchanged.

## Owner Mode

The site owner's area (sign in with GitHub). It covers every league and its official ruleset, Commissioner access in any league, new league setup, the contract curve, repairs, an audit log across leagues, and the feedback inbox.

## Feedback

A form on the calculator that sends a bug, idea or other note. It shipped switched off in Web v5.0 (*Coming soon*) and is on from Web v5.1. In League mode it goes to **the site** (the site owner) or **this league's commissioner** (the Commissioner tab's Feedback panel); the site owner sees both.

---

# Related Wiki Pages

- [[Home]]
- [[Using the Calculator]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Development]]
- [[Web Release v5.2]]
- [[Web Release v5.0]]
- [[Web Release v2.0]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Architecture]]
- [[Ruleset v5.0 Roadmap]]