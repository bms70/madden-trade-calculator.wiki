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

Ruleset v4.4 qualification includes:

- Age 26 or younger
- 87+ OVR
- Superstar or X-Factor

The tier includes:

- 1.25x individual scarcity treatment
- 1.20x acquisition requirement

## Elite QB

The highest current Player acquisition protection tier.

Ruleset v4.4 qualification includes:

- QB
- Age 26 or younger
- 90+ OVR
- Superstar or X-Factor

The acquisition requirement is **1.30x**.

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

# Trade History and Admin Terms

## User Team

The user-facing name for the User-controlled side of the transaction (**User Team Receives**). Internally, Side A.

## CPU Team

The user-facing name for the CPU-controlled side of the transaction (**CPU Team Receives**). Internally, Side B.

## Accept & Log Trade

The action that saves a completed calculator evaluation as an accepted historical Trade Record.

Calculating a trade alone does not create a Trade Record. The trade is saved only after the confirmation prompt is accepted.

## Duplicate-State Protection

Accept & Log Trade stays disabled while the calculator is unchanged since the last successful log, preventing accidental double logging.

## Trade Record

A persistent historical record of an accepted trade.

The record preserves:

- Trade UUID and Trade Number
- Acceptance timestamp
- Trade packages
- Calculated values
- Verdict
- Trade Intelligence
- Web Release
- Ruleset

## Trade Number

The stable, sequential number shown for an accepted trade (for example, **Trade #12**).

Deleted Trade Numbers are never reused.

## Trade UUID

The unique internal identifier of a Trade Record, referenced by Audit Events.

## Frozen Evaluation Snapshot

The stored calculator result associated with an accepted Trade Record.

The snapshot preserves what the calculator determined when the trade was accepted rather than silently recalculating the historical result later.

## Trade History

The public read-only view of active accepted Trade Records, newest first.

## Logical Deletion

Removing a Trade Record from public Trade History while preserving the original record, its Trade Number, and its frozen evaluation.

## Admin

The password-protected maintenance area for Active Trades, Delete Trade, and the Audit Log.

## Administrative Session

The temporary signed authorization created after successful administrator-password entry. It expires after 30 minutes and ends immediately with **Lock Admin** or a page reload.

## Administrator Name

A required free-form name entered when deleting a Trade Record.

Under the shared-password model, Administrator Name is self-reported rather than authenticated identity.

## Deletion Reason

An optional explanation recorded when an administrator deletes a Trade Record.

## Audit Record

The retained administrative record created when a protected historical action occurs.

## Audit Event ID

A stable unique identifier assigned to an Audit Record.

## Audit Log

The protected, read-only Admin view of Audit Records.

## `TRADE_DELETED`

The Audit action recorded when an administrator successfully deletes an accepted Trade Record.

## Atomic Deletion

The integrity requirement that Trade deletion and required Audit creation succeed together.

If the Audit Record cannot be retained, the Trade Record should remain active.

---

# Release and Governance Terms

## Web Release

The version of the application.

Examples include:

- v1.2.0
- v1.3.0
- v1.4.0
- v1.5.0 (current)

A Web Release may change application functionality without changing the valuation Ruleset.

## Ruleset

The governed trade-valuation and evaluation framework.

The current production Ruleset is **v4.4**.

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

# Future Architecture Terms

## League Data Foundation

The planned future model for structured League, Team, Player, Draft Asset, and Transaction information.

## Source-Independent Import Layer

The planned normalization layer intended to keep future league integration from depending permanently on one data source.

## League Transaction Ledger

The planned future normalized historical record of completed league transactions.

Web Release v1.4.0 Trade History is intended as an early architectural foundation, not the completed League Transaction Ledger.

## League Context

Future descriptive league-aware information such as roster, scarcity, Draft-capital, or historical-market context.

League Context does not automatically change official valuation.

## Historical Calibration

Future analysis of completed league transactions intended to identify repeatable model gaps rather than isolated trade outcomes.

## Candidate Ruleset

A proposed future Ruleset that is still undergoing analysis and validation and does not yet govern official trades.

## Shadow Mode

A future validation approach in which the official production Ruleset and a candidate Ruleset evaluate the same transactions in parallel.

The candidate does not govern official trades during Shadow Mode.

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

# Related Wiki Pages

- [[Home]]
- [[Using the Calculator]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Development]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Architecture]]
- [[Ruleset v5.0 Roadmap]]