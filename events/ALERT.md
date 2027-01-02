# ALERT: price files still end on 16 December

Writer run at about 6:45 a.m. ET Saturday 2 January: the earlier ALERT was removed at 5:48 a.m. ET, but the price files in `data/prices/` still end on 2026-12-16 (575 of 582 files; `facts.py` for NVDA and UBER returns 16 December closes). Quotes are fresh (`data/quotes/latest.json` as of 5:49 a.m. ET). So `price`, `compare`, `moves`, `treemap` and `contrib` charts and `facts.py` still stop at 16 December, and the weekend Daily was built from closing quotes (`hbars` and `stat` blocks) instead. The daily history refresh for `data/prices` needs fixing before Monday's open.

Also noticed: every Daily edition shares the cover slug `daily` (`assets/covers/story/daily-1600.webp`), so each new edition's cover replaces the last one's.

## Update, writer run at about 9:50 a.m. ET Saturday 2 January

- **The data job looks stuck.** The `data` branch's last commit is "data 2027-01-02 06:08 ET", more than three and a half hours old, past the 3-hour weekend limit. In Actions, the `data.yml` run started at 10:48 UTC (5:48 a.m. ET) still shows `in_progress` about four hours later, and runs are far apart (08:19 UTC and 01:29 UTC were cancelled). The event queue was empty this run, so nothing new was queued.
- **The Daily cover slug problem has now bitten.** The covers job redrew `assets/covers/story/daily-1600.webp` at 12:55 UTC, but the picture is the 30 December Daily's "DEATH CROSS" brief (telescope, lettered "SP500" and a garbled "DE?TH CROSS"), not today's "S&P 500 / DOWN 2%" escalator brief. Rewording today's brief can't fix it while every edition shares the `daily` slug, so the writer left it alone.
- Steel Dynamics list cover (2026-12-31) failed a third time ("STEEL DYNAMITICS"); left as is after two rewordings.

## Update, writer run at about 12:35 p.m. ET Saturday 2 January

- **The data job has recovered.** The data branch pulled cleanly at 12:18 p.m. ET and `data/quotes/latest.json` is as of 12:00 p.m. ET, inside the weekend limit.
- **The price files still end on 2026-12-16** (`data/prices/NVDA.csv`, `DHI.csv` and the rest; `facts.py` still returns 16 December closes). This run built 2026 returns from the 31 December closing quotes against the 31 December 2025 rows of the price files and used `hbars`/`stat` charts instead of `price`/`compare`. Monday's stories need the history refresh fixed first.
- **The Daily cover is wrong again.** `assets/covers/story/daily-1600.webp` (redrawn 16:23 UTC) now shows a New Year's rooftop party with a garbled "EFER" sign, not today's "S&P 500 / DOWN 2%" brief. Same shared-slug cause as above; left alone.
