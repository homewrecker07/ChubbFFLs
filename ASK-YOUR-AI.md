# Ask Your AI — analyze your AMFFL / CAFFL history

You don't need to be technical. The league's full history sits in one public
data file, and any AI assistant (ChatGPT, Claude, Gemini, Copilot — whichever
you already use) can read it and tell you how your season really went.

**The data:** https://homewrecker07.github.io/ChubbFFLs/data.json
(fallback if your AI can't open that one:
https://raw.githubusercontent.com/homewrecker07/ChubbFFLs/main/data.json)

## The 3 steps

1. **Copy a prompt** below (or use the "Ask your AI" button on the
   [dashboard](https://homewrecker07.github.io/ChubbFFLs/#ask-ai) — it fills
   in your name for you).
2. **Paste it into your AI** of choice and hit send. Replace `[YOUR NAME]`
   with how you appear on the dashboard (first name + last initial, e.g.
   "Jeff B.") and `[YOUR TEAM]` with your team name.
3. **Ask follow-ups.** Once it has the data loaded, keep going: "What about
   2024?" "Who should I fear next year?" "Write that as a trash-talk post."

> Tip: if your AI says it can't open links, download `data.json` from the
> link above and attach/upload the file to the chat instead. Same result.

## Ready-made prompts

### Rate my season
```
You are reviewing my fantasy football season. Load the league data at
https://homewrecker07.github.io/ChubbFFLs/data.json (fallback:
https://raw.githubusercontent.com/homewrecker07/ChubbFFLs/main/data.json).
I am [YOUR NAME], owner of [YOUR TEAM]. Use ONLY that data — cite the actual
numbers for every claim, and say so if something isn't in the file. Owners
are listed as first name + last initial, and history is keyed by owner, so
my past team names are grouped under me. Rate my 2026 season out of 10:
record, points for/against, luck (least points against = luckiest schedule,
not best defense), best and worst weeks, and whether my finish was earned
or gifted. Be honest, then be kind.
```

### Roast my worst week
```
Load https://homewrecker07.github.io/ChubbFFLs/data.json (fallback:
https://raw.githubusercontent.com/homewrecker07/ChubbFFLs/main/data.json).
I am [YOUR NAME] ([YOUR TEAM]). Use only that data and cite real scores.
Find my lowest-scoring week of 2026 and roast it properly — what I scored,
who I lost to, how it compares to the league's all-time lowest scores in
the file. Funny, not cruel. End with one genuine silver lining from my season.
```

### Who owns me? (head-to-head nemesis)
```
Load https://homewrecker07.github.io/ChubbFFLs/data.json (fallback:
https://raw.githubusercontent.com/homewrecker07/ChubbFFLs/main/data.json).
I am [YOUR NAME]. History is keyed by owner across team renames, so track
people, not team names. Using only that data: who is my historical nemesis —
the owner who beats me most / outscores me most — and who do I own? Show
the records and average scores behind your answer, across all seasons in
the file, not just 2026.
```

### Compare me to the league
```
Load https://homewrecker07.github.io/ChubbFFLs/data.json (fallback:
https://raw.githubusercontent.com/homewrecker07/ChubbFFLs/main/data.json).
I am [YOUR NAME] ([YOUR TEAM]). Using only that data, compare me to the
rest of my league: where do I rank all-time by win%, points per game, and
titles? Am I a points machine with bad luck, or a schedule merchant?
Remember: least points against = luckiest schedule — PA is luck, PF is
skill. Cite the numbers.
```

### Draft / keeper advice from history
```
Load https://homewrecker07.github.io/ChubbFFLs/data.json (fallback:
https://raw.githubusercontent.com/homewrecker07/ChubbFFLs/main/data.json).
I am [YOUR NAME] ([YOUR TEAM]). Using only that data, look at my season
history and the champions list: what do title teams in this league look
like (points per game, consistency, luck), where do I fall short of that
profile, and what should my draft/keeper strategy be next season to close
the gap? Ground every claim in numbers from the file; flag anything the
data can't tell you (it has no player-level stats).
```

## What the data file contains (for your AI)

`data.json` has these sections:

- `standings` — 2026 final regular-season standings per league (`AMFFL`,
  `CAFFL`), 12 teams each: `team`, `owner` (first name + last initial),
  `division`, `w`/`l` (wins/losses, Weeks 1–14), `pf`/`pa` (points for /
  against), `diff` (pf − pa), `luck` (actual wins minus all-play expected
  wins; positive = luckier than deserved), `seed` (playoff seed, 0 = missed).
- `weekly` — every 2026 regular-season matchup: `league`, `week`, `home`
  team, `hs` (home score), `away` team, `as` (away score).
- `playoffs` — 2026 playoff results per league: `w15` and `w16` arrays of
  `[winner, winner score, loser, loser score]`, plus the Week 17 finalists.
- `champions` — past champions: `year`, `league`, `team`, `owner`
  (2014–2025; CAFFL from 2023).
- `seasons` — final placements by season, keyed like `"2025 AMFFL"`: `rank`,
  `team`, `owner`, `w`, `l`, `pf`, `pa` (2014–2025).
- `owners` — all-time owner records, keyed by owner across team renames:
  `owner`, `record` ("W-L"), `winpct`, `games`, `pf_g`/`pa_g` (points for /
  against per game), `seasons` (span + count), `titles`, `teams` (every team
  name they've used), `history` (year/league/team per season).
- `top_scores` / `low_scores` — highest and lowest single-game scores ever:
  `score`, `owner`, `team`, `year`, `league`, `week`, `opp` (opponent),
  `opp_score`.

League rules of thumb your AI should respect: points-against is schedule
luck, not defense — least PA means the luckiest schedule. Each division has
one traveling "chalice" trophy defended in the holder's weekly matchup.
AMFFL est. 2007 (ACE Wild / ACE High / ACE Ventura); CAFFL est. 2023
(CA East / CA South / CA North).

No emails, dues, or personal data are in the file — owners are first name +
last initial only.


## New in v2 (Dec 31, 2026)

`data.json` now also carries `rivalries` (AMFFL/CAFFL/Combined most-played,
closest, most-lopsided), `nemesis`, `closest_games`, `blowouts`, `drafts`
(2013–2026 picks with keeper flags), `nfl_prefs`, and `first_pick`
(average round of first non-keeper by position). Ask your AI who owns you,
which NFL team you can't stop drafting, or how early you reach for a QB.
