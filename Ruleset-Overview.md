# Ruleset Overview

The Madden League Trade Calculator currently uses **Ruleset v4.2**.

This page provides a member-friendly overview of the current valuation framework. It is not a replacement for the canonical Ruleset specification.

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

A Player requires OVR, age, position, and development trait before contributing value.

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

Draft-only trades can receive additional acquisition protection.

### Acquire 1.01

**1.15x** required return

### Acquire 1.02 or 1.03

**1.08x** required return

### Other Meaningful Trade-Up

**1.04x** required return

### Lateral or Near-Lateral

**1.00x**

The applicable draft-only evaluation uses an **8% target window**.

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

For the 8% path, the lower package must reach **92% of the higher package**.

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

## Current Implementation Note

A pre-v1.4.0 maintenance issue is currently tracking alignment of the web implementation's exact cross-package Player-value tie comparison with the canonical Ruleset requirement.

The intended Ruleset v4.2 behavior remains **strict equality** for that comparison.

---

## Canonical Source

For authoritative rules and implementation requirements, refer to:

`docs/rules/CANONICAL_RULESET_v4.2.md`

The Wiki is intended to explain the Ruleset. It does not replace the canonical specification.