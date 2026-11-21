# Ruleset Overview

The Madden League Trade Calculator currently uses **Ruleset v4.4**.

This page provides a member-friendly overview of the current valuation framework. It is not a replacement for the canonical Ruleset specification.

It matches the **Rules** tab in the calculator. As in the app, combined formulas and implementation code are intentionally not shown.

**Current Web Release:** v1.5.0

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

The calculator evaluates the package that each team **receives**.

---

## Player Value

Player valuation considers multiple factors, including:

- OVR
- Age and Development Trait
- Position
- Cap cost
- Contract control
- Years in league
- Current and projected role
- Aging treatment
- QB-to-QB age context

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
- FB / K / P: **0.50x**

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

Contract control interacts with cap treatment: expensive contracts earn half the bonus or none.

### Aging

Aging applies to every player and every development trait. Players under 80 OVR lose about 10% of value per year from age 30. Players rated 80+ lose about 8% per year from age 31.

| Age | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 |
|---|---|---|---|---|---|---|---|---|
| Under 80 OVR | 1.00 | 0.90 | 0.81 | 0.73 | 0.66 | 0.59 | 0.53 | 0.48 |
| 80+ OVR | 1.00 | 1.00 | 0.92 | 0.85 | 0.79 | 0.73 | 0.67 | 0.62 |

### Defaults for Blank Fields

- Blank Years in League is neutral and is **not** Year 0.
- Blank Years Remaining uses neutral contract control.
- Either blank role means no role adjustment.
- Blank cap hit is treated as **$0M**.
- Blank Draft Timing means Current draft, except a Future 1st, which means Next year.

---

## Draft Pick Values

### Current First Round

| Pick | Value | Pick | Value | Pick | Value | Pick | Value |
|---|---|---|---|---|---|---|---|
| 1.01 | 100 | 1.09 | 92.2 | 1.17 | 80 | 1.25 | 64 |
| 1.02 | 99.7 | 1.10 | 90.7 | 1.18 | 78 | 1.26 | 62 |
| 1.03 | 99 | 1.11 | 89.1 | 1.19 | 76 | 1.27 | 60 |
| 1.04 | 98.2 | 1.12 | 87.4 | 1.20 | 74 | 1.28 | 58 |
| 1.05 | 97.2 | 1.13 | 85.7 | 1.21 | 72 | 1.29 | 56 |
| 1.06 | 96.2 | 1.14 | 83.9 | 1.22 | 70 | 1.30 | 54 |
| 1.07 | 94.9 | 1.15 | 82 | 1.23 | 68 | 1.31 | 52 |
| 1.08 | 93.6 | 1.16 | 80 | 1.24 | 66 | 1.32 | 50 |

The top seven picks hold their value. The drop gets steeper toward 1.16, then falls 2 points per pick from 1.17 to 1.32.

### Later Rounds

- 2nd round: Early **30** · Mid **26** · Late **22**
- 3rd round: Early **16** · Mid **13** · Late **10**
- 4th **7** · 5th **5** · 6th **3** · 7th **2**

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

- Age 26 or younger
- 87+ OVR
- Superstar or X-Factor

Treatment includes:

- **1.25x** individual scarcity
- **1.20x** acquisition requirement

### Elite QB

Qualification includes:

- QB
- Age 26 or younger
- 90+ OVR
- Superstar or X-Factor

Required return:

**1.30x**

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

For a plain even-trade comparison, that works out to: FAIR up to a 5% gap, QUESTIONABLE under 10%, UNFAIR under 20%.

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

Ruleset v4.4 uses full internal precision.

Rounding is for display only and does not determine the verdict.

---

## Canonical Source

For authoritative rules and implementation requirements, refer to:

`docs/rules/CANONICAL_RULESET_v4.4.md`

The Wiki is intended to explain the Ruleset. It does not replace the canonical specification.
