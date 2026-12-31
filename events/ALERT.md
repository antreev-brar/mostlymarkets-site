Writer run at about 6:25 a.m. ET Thursday 31 December: **price files are still stale (re-raising; this alert was deleted at 18:45 ET on 30 December but the problem has not recovered).**

`data_pull.sh` pulled "data 2026-12-31 05:30 ET" with fresh quotes (`data/quotes/latest.json` as of 05:30 ET), but `data/prices/FCX.csv`, `AAPL.csv`, `TSLA.csv` and `NVDA.csv` still end on 2026-12-16. So `facts.py`, pack `facts` and every computed chart (`price`, `compare`, `moves`, `treemap`, `contrib`, `stat` with `metric`) stop on 16 December. The health check appears to read quote freshness only, so it cleared this alert while daily history was still two weeks behind.

Also: the daily pack's `moves` list (daily-2026-12-31) holds the twelve *smallest* moves of the session (all within 0.2%), not the biggest.

This run is working from quotes, SEC data and `hbars`/`stat` with values only.

---

Writer run at about 7:30 a.m. ET Thursday 31 December: **quotes are now stale too.** `data_pull.sh` still pulls "data 2026-12-31 05:30 ET"; the last data-branch commit is 10:30 UTC (05:30 ET) and `data/quotes/latest.json` is as of 05:30 ET, about two hours old on a trading day (limit 45 minutes after 06:00 ET). No events were queued after 05:01 ET either, so the data job looks to have stopped. Daily price files still end 2026-12-16.

**Covers: every Daily shares one cover file.** `pipeline/covers.py` takes the slug from the filename after the date, so every `YYYY-MM-DD-daily.md` maps to `assets/covers/story/daily-*.webp` and `daily.sha`. Each edition's brief differs from the stored fingerprint, so the covers job redraws dailies every run and they overwrite each other: at 12:22 UTC it left the 30 December brief's art ("DEATH CROSS" / "SP 500") on the file, so today's Daily (brief: COPPER / 15% TARIFF) shows yesterday's cover. Rewording a brief cannot fix this; it needs a pipeline change (a dated slug for dailies). The same 12:22 UTC job drew no covers for the three stories pushed at 11:31-11:32 UTC (BP wind site, copper tariff, oil/Iran).

---

Writer run at about 9:25 a.m. ET Thursday 31 December: **still stale, now about four hours.** `data_pull.sh` again pulled "data 2026-12-31 05:30 ET"; quotes and `data/news/*.json` both stop at about 05:30 ET, and no events have been queued since 05:01 ET, with the open five minutes away. The data job looks stopped. Queue empty; this run only reworded four failing cover briefs (ASML, BP, oil, copper) and wrote no stories. The Daily cover is still wrong (no labels, garbled signs) because of the shared `daily-*.webp` file noted above.

---

Writer run at about 10:25 a.m. ET Thursday 31 December: **quotes have recovered; daily price history has not.** `data_pull.sh` pulled "data 2026-12-31 10:15 ET" and later "10:30 ET", with `data/quotes/latest.json` current and events queuing again. But `data/prices/*.csv` (FCX, AAPL, MSTR, PLTR, MU checked) still end on 2026-12-16, so `facts.py`, pack `facts` and every computed chart (`price`, `compare`, `moves`, `treemap`, `contrib`, `stat` with `metric`) stop two weeks back. This run wrote from quotes and SEC data, with `hbars`/`stat` values only.

The `movers-2026-12-30` pack again listed the twelve *smallest* moves of the session (all under 0.2%), so it was skipped. The shared `daily-*.webp` cover file for every Daily (noted above) is unchanged.
