# Ruleset v5.0 Roadmap

**Ruleset:** v5.0, **released** with [[Web Release v5.0]]  
**Status:** Complete through Phase 9. Ruleset v5.0 became official, and Ruleset v5.1 ([[Web Release v5.2]]) followed on December 26, 2026 with cornerstone ages by position. Ruleset v4.4 runs beside it in shadow permanently, as the safety net. The remaining research (Phase 6, part 2: league-wide calibration from a full season of history) informs future rulesets.

Ruleset v5.0 is the long-term program for turning the Madden League Trade Calculator from a standalone trade evaluator into a league-aware system, backed by league data and evidence-based valuation research.

Ruleset v5.0 became the production Ruleset with Web Release v5.0. Instead of waiting for a separate approval gate, it shipped with Ruleset v4.4 running in shadow on every trade. The commissioner's calls on disagreements show whether v5.0 is holding up, and the site owner can switch a league back to v4.4 without a new release.

---

# Roadmap Principle

**League Integration → League Context → Historical Evidence → Model Research → Shadow Validation → Ruleset v5.0**

League-data features alone do not justify a new Ruleset. A new major Ruleset ships only when league evidence supports material changes to the governed valuation model.

---

# Release Plan

Ruleset v5.0 and **Web Release v5.0 ship together**. The web releases along the way add league features. None of them change how trades are valued: the Ruleset stays v4.4 until v5.0.

| Release | What it brings |
|---|---|
| **Web v2.0** | **Released.** League mode: enter your league's name, build a trade between real league teams, and submit it to the Commissioner for review |
| **Web v2.1** | **Released.** Commissioner team editing on screen |
| **Web v3.0** | **Released.** Draft-pick ownership: picks follow submitted trades; Commissioner Draft picks and Exports |
| **Web v3.1** | **Released.** Simpler draft-pick entry: Timing, Round, then Pick number or Early / Mid / Late |
| **Web v4.0** | **Released.** League context (FYI) with each team's trade posture; Commissioner League activity |
| **Web v4.5** | **Released.** The League-mode player picker, plus shadow testing of the v5.0 candidate against v4.4 |
| **Web v5.0 + Ruleset v5.0** | **Released November 29, 2026.** The valuation changes become official, with v4.4 in shadow. Also: the trade boxes show what each team **gives** (display only), **Owner mode** for the site owner (setting up and running leagues), and a feedback button (shown as *Coming soon* at first) |

**Numbering:** major releases (v2.0, v3.0, v4.0) change how data is stored or add a new way of using the site. Minor releases (such as v2.1) add features on top. Fixes are recorded as maintenance. Web Releases use two-part numbers. v1.5.0 kept its three-part name.

---

# How League Mode Works (Web v2.0)

- **Practice mode stays.** The calculator stays open to everyone. It doesn't log anything.
- **League mode.** Enter your league's name, pick your team and the team you're trading with (CPU or human), and build the trade.
- **You can always edit every field.** Once imports arrive (Web v3.0), choosing a player fills in his details, but every field stays editable. If an import is ever wrong or out of date, fix the value and carry on.
- **The Commissioner reviews every league trade.** A submitted trade is logged right away and marked **Unreviewed** until the Commissioner checks it. The Commissioner can mark it reviewed, correct a value, or reverse the trade. Trades with a verdict that isn't FAIR, trades between two human teams and possible duplicates are flagged; once imports arrive, changed imported values will be too.
- **Commissioner tools are protected.** Each league's Commissioner area has its own password.
- **Only the Commissioner imports league data.**

---

# League Data

The league plays **Madden 27 with cross-play**. The Madden Companion App's roster export has been unreliable this year, so league data will come through **Snallabot**, the free Discord bot the league uses, which can send franchise data to the calculator. The Companion App remains a backup.

Imported data includes teams, rosters, standings, and player details such as OVR, age, position, development trait, cap hit, contract years, and years in the league. Draft-pick ownership is not part of the export. Since Web v3.0 it's tracked by the calculator itself: picks move with submitted trades, and the Commissioner fixes trades made outside the calculator.

Since November 2026, every export is also saved as history (players, free agents and standings, week by week), and league trades are kept as a ledger linked to the real players. This is the evidence base for Ruleset v5.0.

---

# Trade Posture (Planned for Ruleset v5.0)

Ruleset v5.0 considers **where each team stands**: contending, on the bubble, or rebuilding, based on its record and the point in the season. Examples:

- A CPU team that's winning won't give up its starters as easily.
- A human owner whose trade with a **CPU team** cuts against their team's situation, like selling off starters while undefeated, gets a warning, plus a small amount of protection built into the evaluation. Between two human teams posture adds no protection: if one owner gets the better of another, that's part of the game. The FYI warning still shows.

**Before Ruleset v5.0**, posture appeared only as **information next to the verdict (FYI)**, with no effect on official values or verdicts. **Since Web v4.0** the FYI is live (see [[Web Release v4.0]]), and the posture shown is saved with each trade as evidence for v5.0.

How much posture counts in Ruleset v5.0 is governed and isn't published here, just like the other combined formulas.

---

# Phases

| Phase | Focus | Release |
|---|---|---|
| **0** | Freeze the v4.4 baseline so v5 work can't touch the live calculator *(done)* | — |
| **1** | League data foundation, data source, access rules *(done)* | — |
| **2** | League mode *(Web v2.0)*, draft-pick ownership and export review *(Web v3.0)* | Web v2.0, v3.0 |
| **3** | League-aware calculator: owned picks *(done in v3.0)*; pick real players *(done in Web v4.5)* | Web v3.0, v4.5 |
| **4** | League trade ledger *(built; commissioner League activity in Web v4.0) (done)* | Web v4.0 |
| **5** | League context beside the verdict *(posture FYI live in Web v4.0; more to come)* | Web v4.0, v4.x |
| **6** | Historical calibration: find repeatable gaps in v4.4 using league history *(trade replay done Nov 2026; league-wide player history after the first offseason)* | — |
| **7** | v5.0 model proposal: each candidate change is kept, retuned, added, or rejected, based on evidence *(done Nov 2026)* | — |
| **8** | Shadow mode: the v5 candidate runs alongside v4.4 without changing official results *(done in Web v4.5; from Web v5.0, v4.4 runs in shadow permanently)* | Web v4.5 |
| **9** | Ruleset v5.0 and Web v5.0 release *(done November 29, 2026)* | Web v5.0 |

The changes planned for v5.0 are trade posture, a value for every 2nd and 3rd-round pick (instead of Early / Mid / Late), a value for long snappers, durability (from the injury rating), aging that depends on position, and cap efficiency (a smooth curve instead of tiers). Development trajectory was considered and dropped: v4.4 already rewards young players. The proposal also steadies the verdict rules, so a like-for-like swap at the same position, or a point or two in a small trade, can't flip a verdict. Starting values are set by judgment and checked in shadow mode against v4.4 before approval. Calibration uses trades between human and CPU teams only; trades between two humans are left out. None of them loosen the protection on premium assets such as elite young QBs, young stars, rookies, and high firsts.

---

# Decision Gates

- **Data viability:** can the needed league data be sourced or maintained? *Passed on paper.*
- **Historical evidence:** does league history show repeatable patterns that v4.4 misses?
- **Model value:** is the candidate a defensible improvement over v4.4?
- **Shadow validation:** does the candidate behave consistently alongside v4.4, and does the league approve it?

Failing a gate leads to more research, revision, or rejection. It never leads to automatic promotion.

**Shadow validation for v5.0** was replaced by the permanent shadow (decided November 29, 2026): v5.0 shipped with v4.4 running beside it, the commissioner's calls on disagreements show whether v5.0 holds up, and the site owner can switch a league back.

---

# Governance Boundary

League imports, rosters, team selection, the trade ledger, and league context don't, by themselves, justify a new Ruleset. Ruleset v5.0 has to be a governed change to valuation, backed by evidence and validation.

---

# Roadmap Authority

This page is the human-readable overview. The detailed planning lives in the repository:

- `docs/roadmap/RULESET_V5.0_ROADMAP.md`: the current roadmap
- `docs/roadmap/v5/`: the v5 project charter, assumptions and risks, the v4.4 baseline manifest, the phase plan, data-source feasibility, field mapping, league data spec, identity and access, and open questions

The frozen v4.4 baseline that every v5 comparison measures against is tagged `ruleset-v4.4-baseline` in the repository.

The earlier `.docx` roadmap and roadmap graphic in `docs/roadmap/` are kept for reference. The originals from the v4.1 era are archived under `archive/roadmap-v4.1/`.

---

# Related Wiki Pages

- [[Home]]
- [[Ruleset Overview]]
- [[Releases]]
- [[Development]]
- [[Web Release v5.0]]
- [[Web Release v4.5]]
- [[Web Release v2.1]]
- [[Web Release v2.0]]
- [[Web Release v1.5.0]]
- [[Web Release v1.4.0]]
- [[Architecture]]
- [[Glossary]]
