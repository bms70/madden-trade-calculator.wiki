# Web Release v1.5.0

**Ruleset:** v4.4  
**Status:** Previous release (replaced by [[Web Release v2.0]] on November 22, 2026)  
**Release theme:** Draft Pick revaluation, continuous value curves, tighter verdicts  
**Ruleset impact:** Yes

Web Release v1.5.0 introduces **Ruleset v4.4**. It changes how trades are valued and judged. Trade History, Admin, the Audit Log, and Light/Dark mode work the same as in [[Web Release v1.4.0]].

Ruleset v4.3 was drafted during development and never released. Its Draft Pick changes are part of v4.4.

---

## Why This Release

- **Draft Picks were undervalued** against the players they were traded for.
- **Future 1sts could skip the timing discount** by being set to Current draft.
- **Verdicts could point the wrong way.** Getting an elite QB for an even swap read QUESTIONABLE, while slightly overpaying for him read LEAGUE-BREAKING, because severity was measured from an even trade instead of from the FAIR range.

---

## Draft Picks

| Pick | v4.2 | v4.4 |
|---|---|---|
| 1.01 | 90 | 100 |
| 1.07 | 60 | 94.9 |
| 1.16 | 40 | 80 |
| 1.17 | 38 | 80 |
| 1.32 | 23 | 50 |
| Early / Mid / Late 2nd | 19 / 16 / 13 | 30 / 26 / 22 |
| Early / Mid / Late 3rd | 9 / 7 / 5 | 16 / 13 / 10 |
| 4th / 5th / 6th / 7th | 4 / 3 / 2 / 1 | 7 / 5 / 3 / 2 |
| Future Early / Mid / Late / Unknown 1st | 67 / 46 / 31 / 44 | 97.2 / 85.7 / 66 / 83.9 |

- Exact slots 1.01–1.32 are **Current draft** only. Future 1sts are **Next year** or **Two years away**. Rounds 2–7 can be any timing.
- The Timing list only shows options that fit the selected pick.
- Draft-only 1.01 (1.15x) and 1.02–1.03 (1.08x) protection depends on which pick it is, not on its value.

The full first-round table is on [[Ruleset Overview]].

---

## Player Value

| Factor | v4.2 | v4.4 |
|---|---|---|
| OVR | Every point above 60 worth the same | Each point worth more than the one before (90 OVR = 34) |
| Positions | EDGE 1.20, CB/WR 1.15, LT 1.10 | EDGE/CB/WR 1.20, **OT** 1.10 (both tackles) |
| Aging | 70–79 OVR only, in steps from 31 | Every player: about 10%/year from 30 under 80 OVR; about 8%/year from 31 at 80+ |
| Contract control | 1.00 / 1.07 / 1.16 / 1.25 / 1.34 (5+) | 1.00 / 1.10 / 1.19 / 1.27 / 1.34 / 1.41 / 1.47 |
| Draft timing | 1.00 / 0.85 / 0.70 | 1.00 / 0.85 / 0.72 |

Players are scaled so that first-round picks carry about **1.74x** their v4.2 weight against players. The shift is largest for late firsts: about 1.05x at 1.01, 1.88x at 1.16, and 2.05x at 1.32.

---

## Verdicts

| | v4.2 | v4.4 |
|---|---|---|
| FAIR range | Target to +8% | Target to **+5%** |
| QUESTIONABLE | Adjusted Gap under 12% | Under **5%** outside the FAIR range |
| UNFAIR | 12% to under 22% | 5% to under 15% outside |
| LEAGUE-BREAKING | 22% or more | 15% or more outside |

Distance is measured from the nearest edge of the FAIR range, so a bargain and an overpay are judged the same way.

### Fairness Score

Every result now shows a **Fairness Score** (0–100) and, when the trade is not FAIR, the team it favors. The score is 100 inside the FAIR range and falls off smoothly outside it. It appears under the verdict and as the seventh of eight Trade Intelligence reads.

---

## Example Changes

| Trade | v4.2 | v4.4 |
|---|---|---|
| 85 OVR Star CB (27) for 1.20 | QUESTIONABLE | LEAGUE-BREAKING, favors the team getting the pick |
| Young elite QB for 1.01 + 1.12 | QUESTIONABLE | UNFAIR, favors the QB side |
| Young elite QB for 1.01 + 1.02 + Early 2nd | FAIR | QUESTIONABLE (QB side overpays slightly) |
| Future Early 1st set to Current draft | No timing discount | Valued as Next year |

More examples: `docs/validation/IMPACT_COMPARISON_v4.2_to_v4.4.md`.

---

## Trade History

- New trades record **Web Release v1.5.0** and **Ruleset v4.4**.
- Trades logged before v1.5.0 keep their original v4.2 values, verdicts, and seven Trade Intelligence reads.
- The `accept-trade` backend function accepts both v1.4.0 / v4.2 and v1.5.0 / v4.4 records. It was deployed before the site update.
- The database schema did not change.

---

## Validation

- Automated Ruleset v4.4 regression (`node tests/ruleset-v4.4.test.js`): **64 / 64 PASS**
- `accept-trade` deployment: **COMPLETE**
- Desktop/mobile browser smoke: **COMPLETE** (release-owner sign-off)
- Excel/Web parity (v4.4 reference workbook): **16 / 16 PASS** (LibreOffice recalculation)
- Desktop Excel recalculation: **COMPLETE** (release-owner sign-off, November 22, 2026)

---

## Records

- `docs/rules/CANONICAL_RULESET_v4.4.md`
- `docs/releases/RELEASE_NOTES_v1.5.0.md`
- `docs/validation/IMPACT_COMPARISON_v4.2_to_v4.4.md`
- `docs/validation/PARITY_REPORT_v1.5.0_RULESET_v4.4.md`
- `reference/Madden League Trade Calculator v4.4.xlsx`
- `docs/rules/Madden League Trade Rules and Valuation Guide - Ruleset v4.4.docx`
- Ruleset v4.2 specification, workbook, and member guide archived at `archive/ruleset-v4.2/`

## Related Pages

- [[Ruleset Overview]]
- [[Releases]]
- [[Web Release v1.4.0]]
- [[Using the Calculator]]
