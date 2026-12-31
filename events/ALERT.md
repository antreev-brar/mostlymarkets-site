Writer run at about 6:25 a.m. ET Thursday 31 December: **price files are still stale (re-raising; this alert was deleted at 18:45 ET on 30 December but the problem has not recovered).**

`data_pull.sh` pulled "data 2026-12-31 05:30 ET" with fresh quotes (`data/quotes/latest.json` as of 05:30 ET), but `data/prices/FCX.csv`, `AAPL.csv`, `TSLA.csv` and `NVDA.csv` still end on 2026-12-16. So `facts.py`, pack `facts` and every computed chart (`price`, `compare`, `moves`, `treemap`, `contrib`, `stat` with `metric`) stop on 16 December. The health check appears to read quote freshness only, so it cleared this alert while daily history was still two weeks behind.

Also: the daily pack's `moves` list (daily-2026-12-31) holds the twelve *smallest* moves of the session (all within 0.2%), not the biggest.

This run is working from quotes, SEC data and `hbars`/`stat` with values only.
