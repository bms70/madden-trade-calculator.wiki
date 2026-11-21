# Using the Calculator

The Madden League Trade Calculator evaluates Player and Draft Pick packages using the current governed Ruleset.

**Current Web Release:** v1.5.0  
**Current Ruleset:** v4.4

## Open the Calculator

👉 **[Launch the Madden League Trade Calculator](https://bms70.github.io/madden-trade-calculator/)**

> This page explains how to use the calculator. The repository's canonical Ruleset specification remains the authority for valuation rules and calculations.

The application has five tabs:

- **Calculator** — build and evaluate a trade
- **How to Use** — the in-app version of this guide
- **Rules** — the Ruleset v4.4 member guide
- **Trade History** — accepted trades that have been logged
- **Admin** — password-protected maintenance

The header also has a **Dark mode / Light mode** toggle and a **Clear trade** button.

---

## Quick Start

1. Add assets under the team that **receives** them.
2. Choose **Player** or **Draft Pick** for each asset.
3. Complete the fields for that asset.
4. Review the Adjusted Values and the verdict.
5. Expand **Trade Analysis** when you want the explanation.
6. If the trade is actually accepted, select **Accept & Log Trade**.

---

## Build the Trade

The calculator has two sides:

- **User Team Receives**
- **CPU Team Receives**

Read each side as *"What does this team get?"*

**Example:** the User Team sends a quarterback to the CPU Team for two Draft Picks.

- Put both **Draft Picks** under **User Team Receives**.
- Put the **quarterback** under **CPU Team Receives**.

Each side supports up to **six assets**. The counter on each side (for example, `3 / 6`) shows how many slots are used, and **+ Add asset** is disabled once a side is full.

---

## Adding a Player

Select **+ Add asset**, then set **Asset type** to **Player**.

### Required fields

A Player does not contribute any value until these are complete:

- **OVR**
- **Age**
- **Position**
- **Dev trait** (Normal, Star, Superstar, X-Factor)

A Player with an OVR of 60 or lower has no trade value.

### Fields that refine the value

- **Player name** — label only; it does not affect value
- **Cap hit $M**
- **Years left** on the contract — whole number, **1 or more** (enter 1 for a final-year contract; 0 can't be entered)
- **Years in league**
- **Current role** and **Projected role** (Starter or Backup)

### Rookies

Enter **0** for **Years in league** to apply Year 0 rookie treatment.

Blank is **not** Year 0.

### Positions

QB, EDGE, CB, WR, OT, DT, TE, S, LB, HB, IOL, FB, K, P

**OT** covers both left and right tackles.

---

## Adding a Draft Pick

Set **Asset type** to **Draft Pick**, then choose:

- **Pick** — an exact current pick (1.01 through 1.32, Early/Mid/Late 2nd and 3rd, 4th through 7th) or a future first-round projection (Future Early, Mid, Late, or Unknown 1st)
- **Timing** — the list only shows timings that fit the pick:
  - Exact slots 1.01–1.32 are this year's picks: **Current draft** only
  - Future 1sts: **Next year** or **Two years away**
  - Rounds 2–7: Current draft, Next year, or Two years away

Changing the pick corrects the timing automatically.

---

## Optional Fields & Defaults

| Left blank | What the calculator does |
|---|---|
| Years in league | Neutral — no early-career boost. Not Year 0. |
| Years left | Neutral contract control (treated as 1 year) |
| Either role | No role adjustment |
| Draft timing | Current draft (Next year for a Future 1st) |
| Cap hit | Treated as **$0M** |

> **Tip:** a blank cap hit counts as the cheapest possible contract, which raises the Player's value. Enter the real cap hit when you know it.

---

## Understanding the Results

The top of the Calculator shows:

- **User Team Adjusted** — the Adjusted Value of what the User Team receives
- **The verdict** — with the **Fairness Score** (0–100) underneath and, when the trade is not FAIR, which team it favors
- **CPU Team Adjusted** — the Adjusted Value of what the CPU Team receives

Each asset card also shows that asset's **Individual Value**.

### Three kinds of value

- **Individual Value** — one asset's calculated value.
- **Raw Value** — the package total before package-quality adjustments.
- **Adjusted Value** — the package value after package-quality compression. This is what the verdict uses.

Raw Value can look balanced while Adjusted Value shows that one package is stronger. That's because the best assets count the most: a few strong assets usually beat many weak ones.

### Verdicts

| Verdict | Meaning |
|---|---|
| **ADD ASSETS** | One or both sides has no value yet |
| **FAIR** | Inside the FAIR range for the applicable test |
| **QUESTIONABLE** | Under 5% outside the FAIR range |
| **UNFAIR** | 5% to under 15% outside |
| **LEAGUE-BREAKING** | 15% or more outside |

Distance is measured from the nearest edge of the FAIR range, so a team getting a bargain and a team overpaying are judged the same way.

The **Fairness Score** is 100 inside the FAIR range and drops off smoothly the further outside it the trade lands (about 84 at 5% outside, about 21 at 15% outside).

---

## Using Trade Analysis

The **Primary Read** always stays visible under the trade. It names the rule governing the trade, for example *"Standard player acquisition protection governs User Team."*

Expand **Trade Analysis** for the other reads:

- **Best Asset** — which team receives the best single asset
- **Raw Value** — which team leads before package-quality adjustments
- **Adjusted Value** — which team leads after them
- **Draft Capital** — which team receives more raw Draft Pick value
- **Package Structure** — whether quantity-for-quality protection is active (3+ assets on either side)
- **Fairness Score** — the score, which team the trade favors, and how far outside the FAIR range it is
- **Suggested Correction** — what to change to reach FAIR: the exact number of adjusted-value points to add to or remove from a package.

The verdict tells you what the calculator decided. Trade Analysis helps explain why.

---

## Common Trade Types

**Player / mixed trades:** the package that receives the higher-value eligible Player is the protected side. The other package must return at least the required target and no more than 5% above it:

- Standard Player: **1.10x**
- Franchise Cornerstone: **1.20x**
- Elite QB: **1.30x**

**Exact Player-value tie:** when the top Players on each side are exactly equal, protection tier does not break the tie. The trade uses the 5% Adjusted Gap test instead.

**No eligible Player on either side:** the 5% Adjusted Gap test applies.

**Draft-only trades:** the team getting the stronger pick can trigger **1.15x**, **1.08x**, **1.04x**, or **1.00x** protection, with a 5% acceptance window. 1.01–1.03 protection depends on which pick it is, not just its value.

See [[Ruleset Overview]] for the full explanation.

---

## Common Mistakes

- Entering assets on the side **sending** them instead of **receiving** them.
- Leaving required Player information blank.
- Leaving Years in league blank when you mean Year 0.
- Leaving cap hit blank and getting an inflated Player value.
- Looking only at Raw Value.
- Assuming more low-value assets automatically fix a trade.
- Assuming equal draft points automatically mean FAIR.
- Ignoring Trade Analysis and Suggested Correction.

---

## Edit or Reset

- Select a completed asset card to reopen its inputs.
- Select **Done** to collapse the card.
- Select **Remove** to delete an asset and free a slot.
- Select **Clear trade** to reset both sides.

---

## Accept & Log Trade

Use **Accept & Log Trade** only after the trade has **actually been accepted** in the league.

- The button is available once both sides have value.
- Selecting it opens a confirmation: **"Log this trade as accepted?"** Select **Accept & Log** to save it, or **Cancel** to back out. Nothing is saved until you confirm.
- If you change the trade while the confirmation is open, it closes, so you always confirm the trade you're looking at.
- When it succeeds, the status line shows the new Trade Number, for example *"Trade #12 accepted and logged."*
- Any verdict can be logged, including UNFAIR and LEAGUE-BREAKING. Logging records that the trade happened; it does not change the verdict.
- The button stays disabled until the trade changes, so the same trade can't be logged twice by accident.

Calculating a trade without logging it does not create any record.

If a trade is logged by mistake, an administrator can remove it from Trade History (see [Admin](#admin)).

---

## Trade History

Open the **Trade History** tab to see accepted trades, newest first.

Each entry shows:

- Trade Number
- Date and time accepted
- Verdict
- What each team received
- The Web Release and Ruleset used

Select **View Trade** to open the full record, including every asset's inputs and value, Raw and Adjusted Values, Adjusted Gap, evaluation path, protection tier, Required Target, FAIR Maximum, all Trade Intelligence reads, and the Suggested Correction.

Historical records are **frozen**. They show what the calculator decided when the trade was accepted, and they do not change if the calculator or Ruleset changes later.

Trade History is read-only. Nobody can edit a logged trade from this tab.

---

## Admin

The **Admin** tab is for league administrators only.

1. Enter the shared administrator password and select **Unlock Admin**.
2. The session lasts **30 minutes**. The expiration time is shown at the top.
3. **Active Trades** lists every trade currently in Trade History.
4. To remove a trade, select **Delete Trade**, enter your **Administrator Name** (required) and an optional **Deletion Reason**, then select **Confirm Delete**.
5. The **Audit Log** shows every deletion, with the Administrator Name and reason entered.
6. Select **Lock Admin** when finished. Reloading the page also locks Admin.

Deleting a trade hides it from public Trade History, but the original record and its Trade Number are kept, and the deletion is recorded in the Audit Log. Trade Numbers are never reused.

Administrator Name is self-reported. It is not verified identity.

---

## Light and Dark Mode

Use the toggle in the header to switch between Light and Dark mode. Your choice is remembered in your browser.

Changing the appearance does not change any inputs, values, verdicts, or records.

---

## Precision

Calculations use full internal precision. Displayed values are rounded for readability, but rounding does not determine the verdict.

---

## Related Wiki Pages

- [[Home]]
- [[Ruleset Overview]]
- [[Glossary]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
