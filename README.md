# ChubbFFLs — AMFFL & CAFFL Dashboard

League dashboard for Howard L.'s two ESPN keeper leagues, modeled on the
[BromigoFFL dashboard](https://homewrecker07.github.io/BromigoFFL/):

- **AMFFL** — The ACE Memorial League (est. 2007), 12 teams, divisions ACE Wild / ACE High / ACE Ventura
- **CAFFL** — Chubb Alliance FFL (est. 2023), 12 teams, divisions CA East / CA South / CA North

Live site: https://homewrecker07.github.io/ChubbFFLs/

## What's here

- `index.html` — self-contained dashboard (data embedded, no external requests):
  2026 championship matchup + road to the final, chalice tracker, 2026 final
  regular-season standings, weekly scores explorer, champions list, season
  history (final placements 2014–2025), all-time owners, single-game records,
  **Rivalries** (v2, Dec 31 2026: most-played / closest / most-lopsided
  owner-vs-owner with AMFFL / CAFFL / Combined toggle, nemesis board,
  closest games + biggest blowouts ever), and **Drafts** (draft recaps by
  year + league 2013–2026, owner NFL-team preferences, average round of
  first pick by position excluding keepers).
- **Active-owner toggle** (v3, Dec 31 2026): sticky Owners control —
  *Active only (2026)* (default; active = owner in the 2026 season per
  league, Combined = either league) or *All owners* (inactive owners sorted
  to the bottom, dimmed, badged). Applies to all-time owners, single-game
  records, rivalries/nemesis/closest/blowouts (a pair counts active only if
  both owners are active in the selected league view), and the draft owner
  tables. Champions, season history, and draft recaps are historical records
  and stay unfiltered. Choice persists in localStorage.
- `data.json` — the same dataset the page renders from.
- `ASK-YOUR-AI.md` — simple guide for owners to analyze their history with
  their own AI (ChatGPT/Claude/Gemini), with copy-paste prompts and a data
  dictionary. The dashboard's "Ask Your AI" section builds the prompt for them.

## Display / privacy conventions

- Owners are shown as **first name + last initial** (e.g. "Jeff B.", "Anthony S."
  vs "Anthony P.") everywhere on the public site. Team names stay full — except
  historical teams that were literally named after their owner, which get the
  same initial treatment.
- History is **keyed by owner, not team name**: owners who renamed their team
  over the years are one entry, with their team name listed per season.
- No email addresses, dues/payment info, or other personal data is published.

## Data sources & notes

- 2026 standings recomputed from weekly matchup scores (ESPN league pulls,
  Weeks 1–14); playoff results Weeks 15–16 verified Dec 23/29, 2026.
  Week 17 championship was still to be played when this was built (Dec 30, 2026):
  AMFFL Walker, Kansas City Ranger vs Old City Football Team;
  CAFFL Underwriters Anonymous vs Maye Day.
- Draft archive 2013–2026 from the Draft Recap tab (2013: 150 picks;
  2014–2022: 180/yr AMFFL; 2023+: 360/yr, both leagues, keepers flagged).
  2007–2012 drafts are not in the archive and are not shown.
- Head-to-head archive 2007–2026 (AMFFL) / 2023–2026 (CAFFL) and final
  placements 2014–2025 from the ChubbAllianceFFLdata spreadsheet.
  Known source quirks handled in the build: pre-2019 H2H rows store the score
  pair un-oriented (winner identified by the Result column); the sheet's 2022
  standings block duplicates 2021, so the 2022 champion is corrected to
  Old City Football Team (Bryce O., back-to-back 2022–2023).
- Points-against rule: least PA = luckiest schedule, not "best defense."
  PA is luck, PF is skill. Luck index = actual wins − all-play expected wins.
- Chalice rule: one traveling trophy per division; the holder defends it in
  their weekly matchup and surrenders it on a loss.

## Updating

After the Week 17 championship: append Weeks 15–17 results to the archive,
add the 2026 champions, regenerate `data.json`/`index.html` from the source
data, and push. The local build script lives with the commissioner's fantasy
working files (it contains full owner names, so it is deliberately not in
this public repo).
