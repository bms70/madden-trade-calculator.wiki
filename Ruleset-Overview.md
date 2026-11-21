# Ruleset Overview

The Madden League Trade Calculator currently uses **Ruleset v4.2**.

This page provides a member-friendly overview of the current valuation framework. It is not a replacement for the canonical Ruleset specification.

It matches the **Rules** tab in the calculator. As in the app, combined formulas and implementation code are intentionally not shown.

**Current Web Release:** v1.4.0

## Rules Authority

The canonical Ruleset specification stored in the repository is the authoritative source for:

- Player and Draft Pick valuation policy
- Package-quality treatment
- Player acquisition protection
- Draft-only protection
- Verdict thresholds
- Suggested Correction
- Trade Intelligence
- Calculation precision

If this Wiki page ever conflicts with the canonical specification, the canonical specification governs.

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

### Position Emphasis

- QB: **1.40x**
- EDGE: **1.20x**
- CB / WR: **1.15x**
- LT: **1.10x**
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

- 1 year: **1.00x**
- 2 years: **1.07x**
- 3 years: **1.16x**
- 4 years: **1.25x**
- 5+ years: **1.34x**

Contract control interacts with cap treatment under the full valuation model.

### Defaults for Blank Fields

- Blank Years in League is neutral and is **not** Year 0.
- Blank Years Remaining uses neutral contract control.
- Either blank role means no role adjustment.
- Blank cap hit is treated as **$0M**.

---

## Draft Pick Values

### Current First Round

| Pick | Value | Pick | Value | Pick | Value | Pick | Value |
|---|---|---|---|---|---|---|---|
| 1.01 | 90 | 1.09 | 55 | 1.17 | 38 | 1.25 | 30 |
| 1.02 | 83 | 1.10 | 53 | 1.18 | 37 | 1.26 | 29 |
| 1.03 | 77 | 1.11 | 50 | 1.19 | 36 | 1.27 | 28 |
| 1.04 | 71 | 1.12 | 48 | 1.20 | 35 | 1.28 | 27 |
| 1.05 | 67 | 1.13 | 46 | 1.21 | 34 | 1.29 | 26 |
| 1.06 | 63 | 1.14 | 44 | 1.22 | 33 | 1.30 | 25 |
| 1.07 | 60 | 1.15 | 42 | 1.23 | 32 | 1.31 | 24 |
| 1.08 | 57 | 1.16 | 40 | 1.24 | 31 | 1.32 | 23 |

### Later Rounds

- 2nd round: Early **19** · Mid **16** · Late **13**
- 3rd round: Early **9** · Mid **7** · Late **5**
- 4th **4** · 5th **3** · 6th **2** · 7th **1**

### Future First-Round Projections

- Future Early 1st: **67**
- Future Mid 1st: **46**
- Future Late 1st: **31**
- Future 1st – Unknown: **44**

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

The counter-package is FAIR when it falls between the **target** (protected package × the applicable multiplier) and **target × 1.08**, inclusive.

If neither package contains an eligible positive-value Player, the trade uses the **8% Adjusted Gap** path.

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

The trade instead uses the **8% Adjusted Gap** path.

---

## Draft-Only Protection

A draft-only trade contains only Draft Picks on both sides. The team receiving the stronger single pick is the protected side and can receive additional acquisition protection.

### Acquire 1.01

**1.15x** required return

### Acquire 1.02 or 1.03

**1.08x** required return

### Other Meaningful Trade-Up

**1.04x** required return

### Lateral or Near-Lateral

**1.00x**

The applicable draft-only evaluation uses an **8% target window**.

If the best pick on each side has exactly equal value, the trade uses the 8% Adjusted Gap path.

---

## Draft Timing

Future Draft Picks receive reduced weight:

- Current draft: **1.00x**
- Next year: **0.85x**
- Two years away: **0.70x**

Blank timing defaults to Current draft.

---

## Verdicts

### FAIR

The applicable Player/mixed or draft-only acquisition test passes.

### QUESTIONABLE

The trade is not FAIR and the Adjusted Gap is under **12%**.

### UNFAIR

The Adjusted Gap is **12% to under 22%**.

### LEAGUE-BREAKING

The Adjusted Gap is **22% or more**.

---

## Suggested Correction

Suggested Correction identifies the package adjustment required to enter the applicable FAIR range.

- **Player/mixed directional trades:** the number of adjusted-value points to add to, or remove from, the counter-package.
- **8% path:** the lower package must reach **92% of the higher package**; the correction gives the points needed.
- **Draft-only trades:** a general instruction to adjust the trade-down package into the protected target window.

Correction calculations use full internal precision.

---

## Trade Intelligence

The calculator provides seven Trade Intelligence reads:

1. Primary Read
2. Best Asset
3. Raw Value
4. Adjusted Value
5. Draft Capital
6. Package Structure
7. Suggested Correction

---

## Precision

Ruleset v4.2 uses full internal precision.

Rounding is for display only and does not determine the verdict.

---

## Implementation Note

The web implementation uses **strict equality** for the exact cross-package Player-value tie comparison, as Ruleset v4.2 requires.

---

## Canonical Source

For authoritative rules and implementation requirements, refer to:

`docs/rules/CANONICAL_RULESET_v4.2.md`

The Wiki is intended to explain the Ruleset. It does not replace the canonical specification.