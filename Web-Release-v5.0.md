# Web Release v5.0

**Ruleset:** **v5.0** (official) · Ruleset v4.4 runs beside it in shadow  
**Status:** Previous release (released November 29, 2026; followed by [[Web Release v5.1]])  
**Release theme:** Ruleset v5.0, the "gives" layout and a bigger desktop page, and Owner mode  
**Ruleset impact:** **Yes.** New trades are judged by Ruleset v5.0. Trades already logged keep the ruleset they were submitted under.

Web Release v5.0 makes Ruleset v5.0 official: the first change to how trades are valued since Ruleset v4.4. The proposed rules were tested in shadow mode in [[Web Release v4.5]] against every logged trade. Ruleset v4.4 keeps running in the background on every trade as a safety net, and a league can be switched back to it without a new release.

---

## What's New in Ruleset v5.0

Member guide: the calculator's **Rules** tab and [[Ruleset Overview]].

- **Contract against the usual pay.** A player's cap hit is compared with what players of his position, OVR and experience usually earn in this league. A bargain is worth up to about 5% more and an overpay up to about 5% less, along a smooth curve with no tiers. A blank or $0 cap hit counts as the usual pay. The usual pay comes from the league's own export and is refreshed once a season, after the draft.
- **Aging by position.**
  - Decline starts at 28 for HB; 30 for WR, CB, S, LB, EDGE and FB; 31 for OT, IOL, TE, DT and QB; and 33 for K, P and LS.
  - It starts one year later for players 80+ OVR.
- **Durability.** An injury rating below 88 lowers value slightly, down to 8% less at 75 or below.
- **Draft picks.**
  - Late 1sts (1.17–1.32) sit closer to early 2nds.
  - 2nd and 3rd-round picks are valued by pick number: 2.01 = 47 down to 2.32 = 31, and 3.01 = 18 down to 3.32 = 13.
  - 4th–7th are 8 / 5 / 3 / 1.
- **Long snappers** are valued, like K and P.
- **Trades with a CPU team.** A Win-now CPU team asks more for its starters, up to about 13%. A human team warned for trading against its situation counts its receipts a little lower, up to about 5%. Between two human teams it stays information only.
- **Steadier verdicts.**
  - A **like-for-like swap** is judged as a straight swap: the two best players play the same position and are within 5% of each other.
  - The FAIR range has **1.5 points of give**, so one late pick can't swing a small trade.

## What's New on the Page

- **Each box shows what that team gives:** your team on the left, the other team on the right. The number over each box is the value of what that team gives. Trade History and the Commissioner area use the same wording.
- **Bigger desktop page:** wider, with larger text and numbers. Phones are unchanged.
- **Who counts as a starter?** on every player card, and in How to Use.
- **Feedback** button: *Coming soon* until the site owner turns it on.

## For Commissioners

- **Shadow** now compares the league's official ruleset with the other one. With v5.0 official, v4.4 is the one in shadow. The calls show whether v5.0 is holding up.
- A **correction** is judged by the ruleset the trade was submitted with.

## For the Site Owner: Owner mode

Sign in with GitHub from the **Site owner** link at the bottom of the page. Only the owner's account gets in.

- Every league, with its official ruleset. **Switch a league to v4.4 or back** after typing its name.
- **Open Commissioner** in any league with no password. Actions are recorded as the site owner.
- New league setup, rename, commissioner password, Snallabot import secret, archive, teams and draft picks.
- The contract curve: compare, refit, or fit the shape too.
- Repairs, an audit log across leagues, and the feedback inbox.

## Retired

- **The Excel workbook.** The v4.4 workbook is the last one, and the website is the calculator from v5.0.

---

## Validation

- Automated suites **all PASS**:
  - Ruleset v4.4 regression 64 / 64
  - Ruleset v5.0 89 / 89
  - browser 281 / 281
  - Edge Functions 219 / 219
  - 105 new database checks for Owner mode and feedback
- Ruleset v4.4 is byte-for-byte unchanged.
- Launched November 29, 2026.

Records: `docs/releases/RELEASE_NOTES_v5.0.md`, `docs/validation/VALIDATION_v5.0.md`, `docs/rules/CANONICAL_RULESET_v5.0.md`.

---

## Related Wiki Pages

- [[Ruleset Overview]]
- [[Using the Calculator]]
- [[Releases]]
- [[Web Release v5.1]]
- [[Web Release v4.5]]
- [[Ruleset v5.0 Roadmap]]
