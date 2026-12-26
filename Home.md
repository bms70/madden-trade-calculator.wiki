# Madden League Trade Calculator

A Madden league trade evaluation tool for comparing Player and Draft Pick packages using a governed valuation ruleset.

## Current Release

**Web Release:** v5.2 (cornerstones fade out by position)  
**Ruleset:** v5.1 (Ruleset v4.4 runs in shadow)

## Project Documentation

### [Using the Calculator](Using-the-Calculator)
Instructions for Practice and League modes, building trades, entering Players and Draft Picks, understanding results, Trade Intelligence, submitting league trades, Trade History, and the Commissioner area.

👉 **[Launch the Calculator](https://bms70.github.io/madden-trade-calculator/)**

### [[Build a Fair Trade]]
Start here if you're not sure what to offer: a four-step routine and four made-up trades to fix. It matches the **Fair Trades** tab on the calculator.

### [[Ruleset Overview]]
A member-friendly explanation of the current valuation framework. The canonical Ruleset stored in the repository remains the authoritative specification.

### [[Releases]]
Current, previous, and planned Web Releases, Ruleset mappings, major changes, and release status.

### [[Development]]
GitHub workflow, current development targets, testing, release governance, and repository organization.

### [[Web Release v5.2]]
The current release: Ruleset v5.1 became official. Cornerstones fade out by position over two years instead of losing everything at 27, and elite HBs keep more of it.

### [[Web Release v5.1]]
The previous release: commissioners are warned when Snallabot exports fall behind, members see the draft picks their two teams own, Trade History says whose pick each traded pick was, and members can send feedback to their league's commissioner. No ruleset change.

### [[Web Release v5.0]]
An earlier release: Ruleset v5.0 became official (contract value against the league's usual pay, aging by position, durability, per-pick 2nd and 3rd values, long snappers, posture in trades with a CPU team), each box shows what a team **gives**, a bigger desktop page, and Owner mode for the site owner. The Excel workbook is retired.

### [[Web Release v4.5]]
An earlier release: in League mode, **Pick a player** fills a player from the league's latest export (every field stays editable), there's an optional injury rating, and commissioners see how the Ruleset v5.0 candidate would have judged each trade.

### [[Web Release v4.0]]
A League context (FYI) box shows each team's Win-now / Bubble / Rebuilding situation, with warnings, and the Commissioner tab adds League activity.

### [[Web Release v3.1]]
Add a Draft Pick by Timing, Round, and the actual Pick number (or Early / Mid / Late for future picks).

### [[Web Release v3.0]]
Draft picks follow trades. Choose **Whose pick** in League mode, and submitted trades move picks to their new teams. The Commissioner tab adds Draft picks and Exports.

### [[Web Release v2.1]]
The Commissioner tab can set each team to Human or CPU and give it an owner label.

### [[Web Release v2.0]]
League mode. Enter your league by name, submit trades between real league teams, and each league's Commissioner reviews them. Practice mode stays for trying trades.

### [[Web Release v1.5.0]]
An earlier release: Ruleset v4.4 with revalued Draft Picks, smoother player value curves, tighter verdicts, and the Fairness Score.

### [[Web Release v1.4.0]]
An earlier release: accepted-trade logging, Trade History, protected Admin and Audit Log, User Team / CPU Team terminology, Light/Dark mode, and release validation.

### [[Ruleset v5.0 Roadmap]]
The path to Ruleset v5.0 and Web v5.0: league mode (v2.0), draft-pick ownership (v3.0), league activity and the trade posture FYI (v4.0), the player picker and shadow testing of the v5.0 candidate (v4.5), then Ruleset v5.0 and Web v5.0 together (released).

### [[Architecture]]
Technical design for the calculator, Trade Records, frozen historical evaluations, persistence, administration, Audit Records, and future league integration.

### [[Glossary]]
Quick-reference definitions for calculator values, verdicts, Ruleset terminology, Trade History, administration, and development concepts.

## [[Documentation Authority]]

Defines which repository artifacts govern valuation rules, application implementation, validation, releases, reference implementations, future planning, and historical records.

The Wiki is the human-readable project knowledge base. Governed project artifacts remain version-controlled in the repository.