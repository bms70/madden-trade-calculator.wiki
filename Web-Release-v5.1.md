# Web Release v5.1

**Ruleset:** **v5.0** (official, unchanged) · Ruleset v4.4 runs beside it in shadow  
**Status:** Previous release (released November 29, 2026; replaced by [[Web Release v5.2]])  
**Release theme:** The draft rolls over by itself, stale-export warnings, members' draft picks, whose pick it was, and league feedback  
**Ruleset impact:** **None.** Values, verdicts and stored trades are unchanged.

---

## For Members

- **Draft picks these two teams own.** In League mode, once both teams are chosen, a list below the trade shows each team's picks for the next three drafts, such as "2029: 1st, 2nd via OMH". It's read-only.
- **Whose pick it was.** In Trade History, each traded pick names the team it originally belonged to, such as **Mid 2nd (2029, KC's pick)**. Trades logged before pick tracking show picks as before.
- **Feedback is on.** In League mode the form asks who it's for: **the site** (the site owner) or **this league's commissioner**. Practice mode sends to the site. Up to 5 a day from one browser.

## For Commissioners

- **The draft rolls over by itself.** *(Switched off December 26, 2026: it would have run before the draft. Use **Draft complete** after the draft.)*
  - When a complete Snallabot export shows the new draft class on rosters (100 or more rostered players whose rookie year is the current draft year), the draft is marked complete automatically.
  - The used picks retire, the next draft becomes current, the picks three years out are created, and the contract curve refits from that export.
  - The Draft picks panel says so. It happens once per draft and goes in the audit log.
  - **Draft complete** still works for a missed signal.
- **Stale-export warning** at the top of the Commissioner tab: no complete export for 72 hours, or the newest one arrived incomplete. If the league has advanced, send a manual export from Snallabot.
- **Feedback panel:** what members sent to the commissioner. Mark it New, Seen or Done, with a note. Each mark goes in the audit log.

## For the Site Owner

- The Owner league list shows each league's **Shadow tally** (including how many disagreements wait for a call), a **stale-export warning** and the **current draft**.
- **Manage → Export warning after (hours)**, 12 to 720.
- The feedback inbox shows which items went to the commissioner, and the commissioner's status and note.

## Known

- The automatic rollover relied on Snallabot's rookie year. Madden labels this season's rookies with next year's rookie year, so the rollover was switched off on December 26, 2026.

---

## Validation

- Automated suites **all PASS**: Ruleset v4.4 regression 64 / 64, Ruleset v5.0 89 / 89, browser 306 / 306, Edge Functions 242 / 242, and 51 new database checks. Every earlier database suite passes.
- Ruleset v4.4 is byte-for-byte unchanged.

Records: `docs/releases/RELEASE_NOTES_v5.1.md`, `docs/validation/VALIDATION_v5.1.md`, `docs/roadmap/v5/V5_WEB_V5.1_SPEC.md`.

---

## Related Wiki Pages

- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v5.2]]
- [[Web Release v5.0]]
- [[Glossary]]
