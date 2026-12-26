# Web Release v5.2

**Ruleset:** **v5.1** (official) · Ruleset v4.4 runs beside it in shadow  
**Status:** Current production (released December 26, 2026)  
**Release theme:** Cornerstones fade out by position instead of losing everything at 27  
**Ruleset impact:** **Yes,** for cornerstones only. Trades already logged keep the ruleset they were submitted under.

---

## For Members

A **cornerstone** is a Superstar or X-Factor rated 87 or higher. He's worth up to 1.25x, and the team giving him up is owed more. Before this release, all of that ended on his 27th birthday. Now it depends on his position and fades over two years:

| Position | Full through | Two-thirds | One-third | Gone at |
|---|---|---|---|---|
| HB | 26 | 27 | 28 | 29 |
| CB, WR, TE, S, EDGE | 27 | 28 | 29 | 30 |
| OT, DT, IOL, LB | 28 | 29 | 30 | 31 |
| QB | 29 | 30 | 31 | 32 |
| FB, K, P, LS | 26 | – | – | 27 |

- **Elite HBs** rated above 90 keep more of it, up to the OT ages at 95 or higher. If the rating drops, so does the protection.
- **Elite QBs** (90+) have their extra protection fade at the QB ages too.
- **No player's value goes down.** Cornerstone-level players aged 27 to 31 are worth up to 25% more than under Ruleset v5.0.
- The **Rules** tab has a new **Franchise Cornerstones** card.

If you see "Unsupported Web Release version", your page is from before the update. Reload it and submit again.

## For Commissioners

- **Draft complete is manual again.** The automatic draft rollover from Web v5.1 is switched off: Madden labels this season's rookies with next year's rookie year, so it would have run before the draft and retired that draft's picks. After the draft, select **Draft complete**, then send a new export.
- **Shadow** compares v5.1 with v4.4, and names **cornerstone age** when it drove a difference. The call is now **v5 right**.
- A correction is judged by the trade's own ruleset, so trades logged under v5.0 are corrected under v5.0.

## Added After Release

On December 26, 2026, with no change to values, verdict rules or stored trades:

- **Fair Trades tab:** a four-step routine and four made-up trades to fix in Practice mode ([[Build a Fair Trade]]).
- **Both roles are required** for every player. The verdict says **SET ROLES** until they're set. Commissioners can still correct older trades that have blank roles.
- **Check these roles:** a commissioner flag when one side gives three or more players marked as starters for their new team.
- **How to Use:** a Common Mistakes line had the two sides backwards since Web v5.0. It's fixed.
- **Pick a player** has its own list: search by name, position or OVR. The player card also stays open while the roster loads.
- **Last season's record** counts in the offseason and preseason.

## For the Site Owner

- Leagues on v5.0 moved to v5.1 (in the audit log). Owner mode switches a league between v5.1 and v4.4.

---

## Validation

- Automated suites **all PASS**: Ruleset v4.4 regression 64 / 64, Ruleset v5 engine 106 / 106, browser 308 / 308, Edge Functions 249 / 249, and 24 new database checks. Every earlier database suite passes.
- Ruleset v4.4 is byte-for-byte unchanged.
- The nine standing league trades keep the same values and verdicts under v5.0 and v5.1.

Records: `docs/releases/RELEASE_NOTES_v5.2.md`, `docs/validation/VALIDATION_v5.2.md`, `docs/rules/CANONICAL_RULESET_v5.1.md`.

---

## Related Wiki Pages

- [[Ruleset Overview]]
- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v5.1]]
- [[Glossary]]
