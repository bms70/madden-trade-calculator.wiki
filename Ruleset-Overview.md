# Ruleset Overview

The Madden League Trade Calculator uses **Ruleset v5.1** from [[Web Release v5.2]]. Ruleset v4.4 runs beside it in shadow, and a league can be switched back to it; where v4.4 differs, this page says so.

This page provides a member-friendly overview of the current valuation framework. It is not a replacement for the canonical Ruleset specification.

It matches the **Rules** tab in the calculator. As in the app, combined formulas and implementation code are intentionally not shown.

**Current Web Release:** v5.2

## Rules Authority

The canonical Ruleset specification stored in the repository is the authoritative source for:

- Player and Draft Pick valuation policy
- Package-quality treatment
- Player acquisition protection
- Draft-only protection
- Verdict thresholds and the Fairness Score
- Suggested Correction
- Trade Intelligence
- Calculation precision

If this Wiki page ever conflicts with the canonical specification, the canonical specification governs.

---

## What Changed in v5.1

- **Cornerstones fade out by position** over two years, instead of losing everything at 27. Elite HBs keep more of it.

Everything else carries forward from v5.0. Sections below marked v5.0 still apply.

## What Changed in v5.0

- **Contract:** cap hit against the league's usual pay for that position, OVR and experience (no more cap tiers).
- **Aging by position**, instead of one curve for everyone.
- **Durability** from the injury rating.
- **Draft picks:** late 1sts closer to early 2nds; 2nds and 3rds valued by pick; 4th–7th 8/5/3/1.
- **Long snappers** valued.
- **Trades with a CPU team** take each team's situation into account.
- **Like-for-like swaps** and **1.5 points of give** make verdicts steadier.

Everything else carries forward from v4.4.

## What Changed in v4.4

- Draft Picks are worth much more, especially in the back half of round 1.
- Future 1sts can no longer skip the timing discount.
- Player value now uses smooth curves for OVR, aging, contract length, and draft timing.
- LT is now **OT**; CB and WR rise to **1.20x**.
- The FAIR range is tighter (**5%**, was 8%), and verdicts measure how far a trade misses the FAIR range.
- Every result shows a **Fairness Score** and which team the trade favors.

---

## Trade Structure

Each side of a trade supports up to **six assets**.

Supported asset types are:

- Player
- Draft Pick

The calculator evaluates the package that each team **receives**. On screen (from Web v5.0), each box shows what a team **gives**, so a team's box holds the other team's receipts.

---

## Player Value

Player valuation considers multiple factors, including:

- OVR
- Age and Development Trait
- Position
- Contract (cap hit against the usual pay)
- Contract control
- Years in league
- Current and projected role
- Aging by position
- Durability (injury rating)
- QB-to-QB age context
- Trade posture (trades with a CPU team)

A Player requires OVR, age, position, and development trait before contributing value. A Player with an OVR of 60 or lower has no value.

### OVR

Every OVR point above 60 counts, and each point is worth more than the one before it, so stars gain value faster than depth players.

| OVR | 65 | 70 | 75 | 80 | 85 | 90 | 95 | 99 |
|---|---|---|---|---|---|---|---|---|
| Value before other factors | 3.3 | 8.2 | 13.8 | 20.1 | 26.8 | 34.0 | 41.5 | 47.8 |

### Position Emphasis

- QB: **1.40x**
- EDGE / CB / WR: **1.20x**
- OT: **1.10x** (left and right tackle)
- DT: **1.05x**
- TE / S: **1.00x**
- LB: **0.95x**
- HB / IOL: **0.90x**
- FB / K / P / LS: **0.50x** (LS from v5.0)

### Early-Career Treatment

- Year 0: **1.50x**
- Year 1: **1.30x**
- Year 2: **1.15x**
- Year 3+: **1.00x**

### Contract Control

Each added year of control is worth a little less than the one before it.

| Years left | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Multiplier | 1.00 | 1.10 | 1.19 | 1.27 | 1.34 | 1.41 | 1.47 |

An overpaid contract keeps at least three quarters of this bonus (v4.4: expensive contracts earned half the bonus or none).

### Contract (v5.0)

A player's cap hit is compared with the **usual pay** in this league for his position, OVR and experience (rookie or veteran). A bargain is worth up to about **5% more**; an overpay up to about **5% less**. The change is smooth, with no tiers or cliffs, and a contract in its final year counts a little less either way. The usual pay comes from the league's own export and is refreshed once a season, after the draft.

*v4.4:* five cap tiers, from 1.15x (cheap) to 0.80x (very expensive).

### Durability (v5.0)

An **injury rating** of 88 or higher changes nothing. Below that, value falls a little, down to **8% less** at 75 or lower. Blank means no change. *v4.4 doesn't use it.*

### Aging

Aging applies to every player and every development trait. Players under 80 OVR lose about 10% of value per year once decline starts; players rated 80+ about 8%. Under v5.0, decline starts at a different age by position, one year later for 80+ OVR:

| Position | Under 80 OVR | 80+ OVR |
|---|---|---|
| HB | 28 | 29 |
| WR, CB, S, LB, EDGE, FB | 30 | 31 |
| OT, IOL, TE, DT, QB | 31 | 32 |
| K, P, LS | 33 | 34 |

| Years past the start | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Under 80 OVR | 1.00 | 0.90 | 0.81 | 0.73 | 0.66 | 0.59 | 0.53 | 0.48 |
| 80+ OVR | 1.00 | 0.92 | 0.85 | 0.79 | 0.73 | 0.67 | 0.62 | 0.57 |

*v4.4:* every position starts at 30 (under 80 OVR) or 31 (80+).

### Defaults for Blank Fields

- Blank Years in League is neutral and is **not** Year 0.
- Blank Years Remaining counts as a contract in its final year (no control premium).
- Roles have no default: every player needs a current and a projected role (since December 26, 2026).
- Blank (or $0) cap hit is the **usual pay** under v5.0 (v4.4: **$0M**).
- Blank injury rating means no durability change.
- Blank Draft Timing means Current draft, except a Future 1st, which means Next year.

---

## Draft Pick Values

### Current First Round

| Pick | Value | Pick | Value | Pick | Value | Pick | Value |
|---|---|---|---|---|---|---|---|
| 1.01 | 100 | 1.09 | 92.2 | 1.17 | 78.5 | 1.25 | 66.5 |
| 1.02 | 99.7 | 1.10 | 90.7 | 1.18 | 77 | 1.26 | 65 |
| 1.03 | 99 | 1.11 | 89.1 | 1.19 | 75.5 | 1.27 | 63.5 |
| 1.04 | 98.2 | 1.12 | 87.4 | 1.20 | 74 | 1.28 | 62 |
| 1.05 | 97.2 | 1.13 | 85.7 | 1.21 | 72.5 | 1.29 | 60.5 |
| 1.06 | 96.2 | 1.14 | 83.9 | 1.22 | 71 | 1.30 | 59 |
| 1.07 | 94.9 | 1.15 | 82 | 1.23 | 69.5 | 1.31 | 57.5 |
| 1.08 | 93.6 | 1.16 | 80 | 1.24 | 68 | 1.32 | 56 |

The top seven picks hold their value. The drop gets steeper toward 1.16, then falls 1.5 points per pick from 1.17 to 1.32 (v4.4: 2 points, to 50).

### Later Rounds

- 2nd round, by pick: 2.01 = **47** down to 2.32 = **31** (about 1.3% less each pick)
- 3rd round, by pick: 3.01 = **18** down to 3.32 = **13** (about 1% less each pick)
- Without a pick number (future picks): Early / Mid / Late 2nd **44.3 / 38.5 / 33.2**, 3rd **17.2 / 15.4 / 13.7**
- 4th **8** · 5th **5** · 6th **3** · 7th **1**

*v4.4:* 2nds 30 / 26 / 22, 3rds 16 / 13 / 10, 4th–7th 7 / 5 / 3 / 2.

### Future First-Round Projections

Before timing:

- Future Early 1st: **97.2**
- Future Mid 1st: **85.7**
- Future Late 1st: **66**
- Future 1st – Unknown: **83.9**

---

## Draft Timing

- Current draft: **1.00x**
- Next year: **0.85x**
- Two years away: **0.72x**

Which timings a pick can have:

| Pick | Allowed timing |
|---|---|
| Exact slot 1.01–1.32 | Current draft only |
| Future 1st | Next year or Two years away |
| Rounds 2–7 | Any |

The Timing list in the calculator only shows the options that fit the selected pick. Each pick is discounted once.

---

## Trades with a CPU Team (v5.0)

In a trade between a human team and a CPU team, each team's record and the week matter (nothing in weeks 1–3, full strength from week 9):

- A **Win-now** CPU team (.600 or better) asks more for its starters: up to about **13%**.
- A human team trading against its situation (selling players for picks while winning, or buying veterans while rebuilding) gets a warning, and what it receives counts up to about **5% less**.

Between two human teams, and under v4.4, this is information only.

---

## Package Quality

Quality matters more than simply adding more assets.

Assets are ranked from highest to lowest Individual Asset Value.

The six possible package positions receive:

1. **100%**
2. **90%**
3. **75%**
4. **60%**
5. **50%**
6. **50%**

This produces the Adjusted Package Value used in broader trade evaluation.

---

## Player and Mixed-Trade Protection

For a Player or mixed Player/Draft Pick trade, each package identifies its highest eligible positive-value Player.

When one package receives the higher selected Player, that package becomes the protected acquisition side.

The counter-package is FAIR when it falls between the **target** (protected package × the applicable multiplier) and **target × 1.05**, inclusive.

If neither package contains an eligible positive-value Player, the trade uses the **5% Adjusted Gap** path.

### Standard Player

Required return:

**1.10x**

### Franchise Cornerstone

Qualification includes:

- 87+ OVR
- Superstar or X-Factor
- Young enough for his position (v5.1)

Treatment at full strength:

- **1.25x** individual scarcity
- **1.20x** acquisition requirement

Both fade together by age, down to no bonus and the standard 1.10x:

| Position | Full through | Two-thirds | One-third | Gone at |
|---|---|---|---|---|
| HB | 26 | 27 | 28 | 29 |
| CB, WR, TE, S, EDGE | 27 | 28 | 29 | 30 |
| OT, DT, IOL, LB | 28 | 29 | 30 | 31 |
| QB | 29 | 30 | 31 | 32 |
| FB, K, P, LS | 26 | – | – | 27 |

**Elite HBs:** an HB rated above 90 keeps more of it, up to the OT ages at 95 or higher. If the rating drops, so does the protection.

*v4.4 and v5.0:* full through age 26 and gone at 27, at every position.

### Elite QB

Qualification includes:

- QB
- 90+ OVR
- Superstar or X-Factor
- Age 31 or younger (v5.1)

Required return:

**1.30x** through age 29, fading at 30 and 31 to the standard 1.10x at 32.

*v4.4 and v5.0:* age 26 or younger.

---

## Exact Player-Value Ties

### Within the Same Package

An exact Player-value tie uses protection rank:

1. Elite QB
2. Franchise Cornerstone
3. Standard

If value and protection rank are also tied, input order breaks the tie.

### Across the Two Packages

If the selected eligible positive-value Players are exactly equal across packages, protection tier does **not** break the tie.

The trade instead uses the **5% Adjusted Gap** path.

### Like-for-Like Swaps (v5.0)

If the two selected Players play the **same position** and are within **5%** of each other, the trade is a straight swap: no premium, and the **5% Adjusted Gap** path applies. Different positions aren't a swap.

---

## Draft-Only Protection

A draft-only trade contains only Draft Picks on both sides. The team receiving the stronger single pick is the protected side and can receive additional acquisition protection. Protection depends on which pick it is, not just its value.

### Acquire 1.01

**1.15x** required return

### Acquire 1.02 or 1.03

**1.08x** required return

### Other Meaningful Trade-Up

**1.04x** required return (the stronger pick is worth more than 8% more than the other side's best pick)

### Lateral or Near-Lateral

**1.00x**

The draft-only FAIR range runs from the target to **target × 1.05**.

If the best pick on each side has exactly equal value, the trade uses the 5% Adjusted Gap path.

---

## Verdicts

Every trade has a FAIR range. Verdicts measure how far outside that range the trade lands, from the nearest edge. Falling short and overpaying are judged the same way.

| Verdict | Distance outside the FAIR range |
|---|---|
| **FAIR** | Inside the range |
| **QUESTIONABLE** | Under 5% |
| **UNFAIR** | 5% to under 15% |
| **LEAGUE-BREAKING** | 15% or more |

Under v5.0 the FAIR range has **1.5 points of give** on each side, which matters in small trades and hardly at all in big ones.

### Fairness Score

Each result shows a **Fairness Score** from 0 to 100 and the team the trade favors. Trades inside the FAIR range score 100. The score falls off smoothly the further outside the range a trade lands: about 84 at 5% outside, about 21 at 15% outside.

---

## Suggested Correction

Suggested Correction identifies the package adjustment required to enter the applicable FAIR range.

- **Player/mixed and draft-only trade-ups:** the number of adjusted-value points to add to, or remove from, the counter-package.
- **5% path:** the lower package must reach **95% of the higher package**; the correction gives the points needed.

Correction calculations use full internal precision.

---

## Trade Intelligence

The calculator provides eight Trade Intelligence reads:

1. Primary Read
2. Best Asset
3. Raw Value
4. Adjusted Value
5. Draft Capital
6. Package Structure
7. Fairness Score
8. Suggested Correction

---

## Precision

Every Ruleset uses full internal precision.

Rounding is for display only and does not determine the verdict.

---

## Canonical Source

For authoritative rules and implementation requirements, refer to:

`docs/rules/CANONICAL_RULESET_v5.1.md`, which builds on `docs/rules/CANONICAL_RULESET_v5.0.md` (Ruleset v4.4: `docs/rules/CANONICAL_RULESET_v4.4.md`)

The Wiki is intended to explain the Ruleset. It does not replace the canonical specification.
