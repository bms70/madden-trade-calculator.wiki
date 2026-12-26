# Using the Calculator

The Madden League Trade Calculator evaluates Player and Draft Pick packages using the current governed Ruleset.

**Current Web Release:** v5.2  
**Current Ruleset:** v5.1 (a league can be switched back to v4.4; the header shows which one it uses)

## Open the Calculator

👉 **[Launch the Madden League Trade Calculator](https://bms70.github.io/madden-trade-calculator/)**

> This page explains how to use the calculator. The repository's canonical Ruleset specification remains the authority for valuation rules and calculations.

The application has six tabs:

- **Calculator** — build and evaluate a trade
- **How to Use** — the in-app version of this guide
- **Fair Trades** — how to build a fair trade, with four to fix (see [[Build a Fair Trade]])
- **Rules** — the Ruleset v5.1 member guide
- **Trade History** — your league's logged trades
- **Commissioner** — the league commissioner's review area

The header also has a **Dark mode / Light mode** toggle and a **Clear trade** button. Above the calculator is the **Practice / League** switch. Below it is a **Feedback** button (see [Feedback](#feedback-web-v51)).

---

## Practice or League

- **Practice** (the default) is for trying trades. Nothing is saved, and there's no submit button.
- **League** is for real trades. Type your league's name and select **Enter**; ask your commissioner for the name. Case and spacing don't matter. Then choose **Your team** (left side) and the **Other team** (right side). Human-run teams are marked.

Once both teams are chosen, the headings, the verdict line and Trade Analysis show the team names. Your browser remembers the league; **Leave league** forgets it.

---

## Quick Start

Not sure what to offer? Read [[Build a Fair Trade]] first, or open the **Fair Trades** tab on the calculator.

1. Add assets under the team that **gives them up**.
2. Choose **Player** or **Draft Pick** for each asset.
3. Complete the fields for that asset. Every player needs both roles.
4. Review the Adjusted Values and the verdict.
5. Expand **Trade Analysis** when you want the explanation.
6. In League mode, once the trade is agreed, select **Submit to league**.

---

## Build the Trade

The calculator has two boxes (Web v5.0):

- **User Team Gives** (left; your team in League mode)
- **CPU Team Gives** (right; the other team)

Read each box as *"What does this team give up?"*

**Example:** the User Team sends a quarterback to the CPU Team for two Draft Picks.

- Put the **quarterback** under **User Team Gives**.
- Put both **Draft Picks** under **CPU Team Gives**.

In League mode the boxes use the team names, for example **DALLAS COWBOYS GIVES**. Before Web v5.0 each box showed what the team received; only the display changed, so trades already logged are unaffected.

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

Since December 26, 2026, both roles are required too:

- **Current role** (Starter or Backup): his spot now
- **Projected role** (Starter or Backup): his spot on the new team

The verdict says **SET ROLES** until every player has both, and a League trade can't be submitted. A backup is worth less than a starter, so be honest: the commissioner is alerted when one side gives three or more players marked as starters for their new team.

A Player with an OVR of 60 or lower has no trade value.

### Fields that refine the value

- **Player name** — label only; it does not affect value
- **Cap hit $M**
- **Years left** on the contract — whole number, **1 or more** (enter 1 for a final-year contract; 0 can't be entered)
- **Years in league**
- **Injury rating** (optional; filled by the player picker in League mode): under Ruleset v5.0 a rating below 88 lowers the player's value a little, down to 8% less at 75 or below. Blank means no change.

### Who counts as a starter

Every player card has a **Who counts as a starter?** hint. A player is a **Starter** if he holds one of these depth-chart spots: QB1, RB1, FB1, WR1, WR2, TE1, LT1, LG1, C1, RG1, RT1, LEDG1, REDG1, DT1, DT2, WILL1, MIKE1, SAM1, CB1, CB2, FS1, SS1, K1, P1, LS1. Everyone else is a **Backup**.

### Pick a player (League mode, Web v4.5)

Once both teams are chosen, each player row has **Pick a player**. Select it to open the list, search by name, position or OVR, then select him or press Enter.

- The list shows the players of the team **giving** the player, from the league's latest export: active roster, plus **IR** and practice squad (**PS**), tagged.
- It fills name, position, OVR, age, dev trait, cap hit, years left, years in league and injury rating. **Choose the two roles yourself.**
- Every field stays editable. A field you change after picking is marked **edited**, and the commissioner sees which fields were changed.
- Long snappers are listed when the league uses Ruleset v5.0 (which values them).
- Practice mode has no picker: type the fields as before.

### Rookies

Enter **0** for **Years in league** to apply Year 0 rookie treatment.

Blank is **not** Year 0.

### Positions

QB, EDGE, CB, WR, OT, DT, TE, S, LB, HB, IOL, FB, K, P, LS

**OT** covers both left and right tackles. **LS** isn't available in a league switched back to Ruleset v4.4.

---

## Adding a Draft Pick

Set **Asset type** to **Draft Pick**, then answer in order:

1. **Timing:** Current draft, Next year, or Two years away.
2. **Round:** 1 to 7.
3. **Current draft:** choose the **Pick number** (1–32), the actual pick as Madden shows it. The card shows it as, for example, **Pick 2.14**.
   - 1st round: valued at that exact slot.
   - 2nd and 3rd round: valued at that exact pick under Ruleset v5.0; under v4.4, picks 1–10 count as **Early**, 11–21 **Mid**, 22–32 **Late**.
   - Rounds 4–7: one value per round.
4. **Next year or Two years away:** choose where the pick is **Projected**, Early, Mid or Late. The 1st round also has **Unknown**, for when nobody can tell how that team will do. Rounds 4–7 need only the round.

### Whose pick (League mode, Web v3.0)

If your league tracks draft picks, a Draft Pick in League mode also has **Whose pick**:

- It lists the picks the **giving team** owns for that round and year: **own** for its own pick, or **via KC** for a pick it got from another team.
- If only one fits, it's chosen for you. If the team owns none, the field says so.
- **Submit to league** waits until every pick is chosen.

### Draft picks these two teams own (League mode, Web v5.1)

Once both teams are chosen, **Draft picks these two teams own** (below the trade) lists each team's picks for the next three drafts, for example *"2029: 1st, 2nd via OMH"*. It's read-only; the commissioner keeps the full table.

---

## League Context (Web v4.0; counts from Ruleset v5.0)

In League mode, once both teams are chosen, a **League context (FYI)** box appears below the trade.

- Each team gets a label from its record: **Win-now** (.600 or better), **Bubble**, or **Rebuilding** (.400 or worse). A tie counts as half a win.
- The strength (*too early*, *slight*, *moderate*, *strong*) grows the further the record is from .500 and as the season goes on: nothing in weeks 1–3, full strength by week 9.
- A human team gets a warning if it's **Win-now but giving up players for draft picks**, or **Rebuilding but taking on veterans** (29 or older) while giving up picks or young players.
- Records come from the league's current export. After the season, each team's final record still counts, fading out by preseason week 3. If a record or the week is wrong, type the right one into the box.

**Ruleset v5.0:** in a trade between a human team and a CPU team, a **Win-now** CPU team's starters cost more (up to about 13%), and what a **warned** human team receives counts a little less (up to about 5%). Between two human teams, and under Ruleset v4.4, it's information only. What the box shows is saved with your submission.

---

## Optional Fields & Defaults

| Left blank | What the calculator does |
|---|---|
| Years in league | Neutral — no early-career boost. Not Year 0. |
| Years left | Treated as 1 year: a contract in its final year (no control premium) |
| Either role | Not allowed: every player needs both (**SET ROLES**) |
| New Draft Pick | Current draft, Round 1, Pick 1 (change Timing, Round and Pick number as needed) |
| Cap hit | Ruleset v5.0: the **usual pay** for that player (so does $0). Ruleset v4.4: **$0M** |
| Injury rating | No durability change |

> **Tip:** enter the real cap hit when you know it. Under v5.0 a bargain is worth a little more and an overpay a little less than the usual pay.

---

## Understanding the Results

The top of the Calculator shows:

- **User Team Gives** — the Adjusted Value of what the User Team gives up (left)
- **The verdict** — with the **Fairness Score** (0–100) underneath and, when the trade is not FAIR, which team it favors
- **CPU Team Gives** — the Adjusted Value of what the CPU Team gives up (right)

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
| **SET ROLES** | A player still needs a current or projected role |
| **FAIR** | Inside the FAIR range for the applicable test |
| **QUESTIONABLE** | Under 5% outside the FAIR range |
| **UNFAIR** | 5% to under 15% outside |
| **LEAGUE-BREAKING** | 15% or more outside |

Distance is measured from the nearest edge of the FAIR range, so a team getting a bargain and a team overpaying are judged the same way.

Under Ruleset v5.0 the FAIR range has **1.5 points of give** on each side, which matters in small trades and hardly at all in big ones.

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
- Franchise Cornerstone: up to **1.20x**
- Elite QB: up to **1.30x**

From Ruleset v5.1 the last two fade with age, at different ages by position. See [[Ruleset Overview]].

**Exact Player-value tie:** when the top Players on each side are exactly equal, protection tier does not break the tie. The trade uses the 5% Adjusted Gap test instead.

**Like-for-like swap** (Ruleset v5.0): when the top Players play the same position and are within 5% of each other, it's a straight swap: no premium, and the 5% Adjusted Gap test applies.

**No eligible Player on either side:** the 5% Adjusted Gap test applies.

**Draft-only trades:** the team getting the stronger pick can trigger **1.15x**, **1.08x**, **1.04x**, or **1.00x** protection, with a 5% acceptance window. 1.01–1.03 protection depends on which pick it is, not just its value.

See [[Ruleset Overview]] for the full explanation.

---

## Common Mistakes

- Entering assets under the team **receiving** them instead of the team **giving** them (the boxes changed in Web v5.0).
- Leaving required Player information blank.
- Leaving Years in league blank when you mean Year 0.
- Leaving cap hit blank. He counts at the usual pay, so an overpaid player looks better than he is.
- Marking a player as a starter when he won't start for the new team.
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

## Submit to League

Use **Submit to league** once a trade has been **agreed** in the league.

1. Switch to **League**, enter your league, and choose both teams. Your team is always on the left.
2. Build the trade and check the verdict.
3. Select **Submit to league**, enter **your name** (remembered next time) and an optional **note**, then select **Submit**.

- The trade is logged right away as **Unreviewed**. A line above the button confirms it, for example *"✓ Trade #12 went through"*. If it didn't, the line says **The trade did not go through** and nothing was saved. If the connection drops mid-submit, the page checks Trade History and tells you whether the trade was logged, so you don't submit it twice.
- Any verdict can be submitted. A trade that isn't FAIR gets a warning in the form and is flagged for the commissioner. Submitting doesn't change the verdict.
- The same trade between the same two teams can't be submitted twice in a row by accident.
- **Draft picks in the trade move to their new teams** as soon as it's logged. If the commissioner reverses the trade, they move back.
- The **League context** shown is saved with the trade (Web v4.0).

Practice mode never saves anything.

---

## Trade History

Open **Trade History** (in League mode) to see your league's trades, newest first.

Each entry shows the trade number, date, who submitted it, the verdict and Fairness score, what each team gave, and its **status**:

- **Unreviewed:** waiting for the commissioner.
- **Reviewed:** checked by the commissioner.
- **Corrected:** the commissioner fixed the values. Select **View Trade**, then **Show original submission** to see what was first submitted and the reason for the change.
- **Pre-league:** logged before league mode.

Select **View Trade** for the full record: every asset's inputs and value, Raw and Adjusted Values, Adjusted Gap, evaluation path, protection tier, Required Target, FAIR Maximum, all Trade Intelligence reads, the Suggested Correction, and (from Web v4.0) the League context at submission.

From Web v5.1, a traded pick also says whose pick it was, for example **Mid 2nd (2029, KC's pick)**. Trades logged before pick tracking show picks as before.

Records are **frozen**: they show what the calculator decided at the time, and they don't change if the calculator or Ruleset changes later. Trade History is read-only. Reversed trades aren't listed.

---

## Commissioner

The **Commissioner** tab is for each league's commissioner. It needs League mode and that league's commissioner password. (The site owner, signed in to Owner mode, gets in without it; those actions are recorded as the site owner.)

1. Enter the password and select **Sign in**. The session lasts **30 minutes** and only works for this league. After 5 wrong passwords, sign-in is blocked for 15 minutes.
2. Enter **your name** at the top. It's recorded with every action. A warning at the top (Web v5.1) means there's been no complete Snallabot export for 72 hours, or the newest one arrived incomplete: if the league has advanced, send a manual export from Snallabot.
3. The **Review queue** lists Unreviewed trades, oldest first. Flags point out what to check: a verdict that isn't FAIR, a trade between two human teams, a possible duplicate, a League context warning (Web v4.0), a picked player whose fields were changed (**Hand-edited**, Web v4.5), three or more players marked as starters for the same new team (**Check these roles**; compare them with the depth chart in Madden), or a trade the ruleset in shadow judges differently (**v4.4 differs** or **v5.0 differs**).
4. For each trade:
   - **Mark reviewed**, with an optional comment.
   - **Correct:** opens the trade in the calculator. Fix the assets (the verdict re-runs under the ruleset the trade was submitted with), enter a reason, and select **Save correction**. The original submission is kept.
   - **Reverse**, with a reason: removes the trade from Trade History. Nothing is erased; it stays in the audit log.
5. **All trades** lists every trade, so reviewed trades can still be corrected or reversed. The **Audit log** shows every action.
6. Select **Sign out** when finished. Reloading the page also signs out.

The name entered is self-reported, not verified identity. Leagues and commissioner passwords are managed by the site owner.

### Shadow (Web v4.5; both rulesets from Web v5.0)

The **Shadow** panel compares the league's official ruleset with the other one, which runs on every trade in the background (from Web v5.0, Ruleset v4.4 runs in shadow permanently, as a safety net). Members never see it.

- It lists trades where the two disagree: a different verdict, or the shadow ruleset moving the balance by 2 points or more. **All trades** shows the rest; trades between two human teams are hidden unless ticked.
- Each line shows both verdicts and what drove the difference. **Details** shows each asset's value under both.
- Make a call on each disagreement: **v4.4 right**, **v5 right** or **Neither**, with an optional note. The tally shows whether the official ruleset is holding up; if it isn't, the site owner can switch the league back.
- **Recompute** values a trade that has no result yet (trades from before Web v4.5). Saving a correction recomputes that trade automatically, and an earlier call no longer counts.
- Each action needs your name and is recorded in the audit log.

### League activity (Web v4.0)

The **League activity** panel compares the newest exports, for example *"2 to check"*.

- **Needs a look:** a player who changed teams with no submitted trade, involving a human team. Get the trade submitted, or add an optional note and select **Mark handled**. Handled moves are listed under **Handled**, with **Undo**.
- **Trades to check:** a traded player the site couldn't match to a Madden player, or who never showed up on the new team. Select **Choose player**, pick the right one from both teams' players, then **Link**.
- **Other moves** (collapsed): logged trades, CPU trades, signings, releases and practice-squad moves.
- Each action needs your name and is recorded in the audit log.

### Teams (Web v2.1)

The **Teams** panel sits above the Review queue and starts collapsed, showing how many teams are human (for example *"32 teams, 6 human"*). Click it to open.

- Teams are grouped by division, one line each: abbreviation, **Human / CPU**, and an **owner label**. Hover over the abbreviation to see the full team name.
- **Changes save automatically.** Human / CPU saves as soon as you change it. The owner label saves when you leave the box or press Enter. Your name at the top is required.
- Each change appears in the team pickers right away, updates the human-to-human flags in the review queue, and is recorded in the audit log as **Team updated**.
- Owner labels are only visible in the Commissioner area.

The site owner can also reload teams from Snallabot. That overwrites these settings with Snallabot's, so the site owner will tell you when it happens.

### Draft picks (Web v3.0)

The **Draft picks** panel shows who owns each pick, for example *"current draft 2028 · 4 picks moved"*.

- Choose a **team** and a **draft** (or **All drafts**). Each draft year is a column with rounds 1st to 7th running down and the **owner** beside each: first the team's **own picks** (traded ones highlighted), then the **picks it got from other teams** (for example *"6th from KC"*).
- **Send a pick:** the row at the top moves one pick quickly. Choose the **Draft**, **Round** and **Pick of** (the team it originally belonged to); it shows who owns it **now**. Choose the **New owner** and select **Send**.
- Picks move automatically with submitted trades. Change an owner here **only for a trade made outside the calculator**. It saves when you choose, needs your name, and is recorded as **Pick moved**.
- **Draft complete:** select it after the draft and confirm. The used picks are retired, next year becomes the current draft, and a new year is added. Then send a new export from Snallabot, so the contract curve refits.
- When you correct a trade with picks, **Whose pick** keeps each choice. A reversal or correction is refused if one of its picks has been traded again since; undo the later trade first.

### League feedback (Web v5.1)

The **Feedback** panel lists what members sent to this league's commissioner, newest first: the type, when, who (if they gave a name), and whether they included the trade. Mark each **New**, **Seen** or **Done**, with an optional note. Each mark needs your name and is recorded in the audit log. The site owner sees it too.

### Exports (Web v3.0)

The **Exports** panel lists the newest Snallabot exports: season and week, when it arrived, rosters, players, free agents, and **Healthy** or what's wrong. Select **Mark current** on the export the league is on (audited).

---

## Light and Dark Mode

Use the toggle in the header to switch between Light and Dark mode. Your choice is remembered in your browser.

Changing the appearance does not change any inputs, values, verdicts, or records.

---

## Precision

Calculations use full internal precision. Displayed values are rounded for readability, but rounding does not determine the verdict.

---

## Feedback (Web v5.1)

Select **Feedback** below the calculator to send a bug, an idea or anything else, with the trade if you like. In League mode, choose who it's for: **the site** (the site owner) or **this league's commissioner**. Practice mode sends to the site. The site owner sees both. You can send up to 5 a day from one browser.

---

## Related Wiki Pages

- [[Home]]
- [[Build a Fair Trade]]
- [[Ruleset Overview]]
- [[Glossary]]
- [[Web Release v5.2]]
- [[Web Release v5.1]]
- [[Web Release v5.0]]
- [[Web Release v4.5]]
- [[Web Release v4.0]]
- [[Web Release v3.1]]
- [[Web Release v3.0]]
- [[Web Release v2.1]]
- [[Web Release v2.0]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
