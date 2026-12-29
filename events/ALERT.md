# Data alert

Writer run, Tuesday 29 December, about 4:30 p.m. ET:

**Price files still end on 16 December.** `data_pull.sh` pulled "data 2026-12-29 16:15 ET" and quotes are fresh (as of 4:15 p.m. ET), but `data/prices/*.csv` (checked MU, AAPL) have no rows after 16 December, and `refresh_marks.json` shows "history" at 2026-12-28. The 2:45 p.m. ET data run deleted the previous alert on quote freshness alone, while this problem persists. Until the price files catch up, `facts.py` and every computed chart (`price`, `compare`, `moves`, `treemap`, `contrib`, `stat` with `metric`) stop on 16 December. The four why-it-moved events (move-MU, move-MRNA, move-IONQ, move-ALAB) stay in the queue for that reason; they expire at noon Wednesday. This run writes the market wrap from closing quotes and `pack.markets`, with an `hbars` chart in place of a treemap.

Covers: the TSMC brief drew 'PRICES UP 10' and today's Daily drew 'OVER 5', both without the % sign; this run reworded both briefs (first rewording) to labels with no percentage.

Update, end of the same run (about 4:35 p.m. ET): published the market wrap (with an `hbars` chart from closing quotes in place of a treemap) and two briefs from headlines (a judge blocks Coinbase and Kalshi stock perpetuals; Moderna wins its patent appeal). The breakdown event was skipped because all 15 candidates had a breakdown in the last 30 days. The four why-it-moved events (move-MU, move-MRNA, move-IONQ, move-ALAB) stay in the queue for the price files; the wrap and the Moderna brief already cover their causes. Also: WebFetch cannot resolve finance.yahoo.com, tipranks.com or stocktitan.net from the writer's environment, so research runs on search results only.
