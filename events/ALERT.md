Writer run, Thursday 24 December, about 6:30 a.m. ET:

1. `data/prices/*.csv` still end on 16 December (checked NVDA, AAPL, MP), six sessions behind, even though the history step is marked as run. Every price-file chart (`price`, `compare`, `moves`, `treemap`, `contrib`) and `facts.py` is stuck at 16 December. This run built the Daily's charts from quotes (`hbars`, `stat`) instead.
2. `data/quotes/latest.json` is "asof 2026-12-24T05:30:08-05:00" and the data branch's last commit is "data 2026-12-24 05:30 ET": no 06:00 refresh had landed by 6:30 a.m. ET, so quotes are more than 45 minutes old on a trading day (a 1 p.m. half day).
3. The daily event's `pack.moves` listed near-zero moves (Eli Lilly -0.14%, General Mills -0.13% ...) instead of the session's biggest moves; this run computed them from quotes.

Update, writer run at about 7:25 a.m. ET: still stale. `data_pull.sh` again pulled "data 2026-12-24 05:30 ET", so quotes are now about two hours old. The queue was empty; this run only reworded two cover briefs (Daily, Altria) and wrote no new story.

Update, writer run at about 9:25 a.m. ET: still stale, now about four hours. `data_pull.sh` again pulled "data 2026-12-24 05:30 ET" (quotes "asof 2026-12-24T05:30:08-05:00"; `data/news` is from the same pull). The queue was empty and the news files are unchanged since the last run, so no new story. This run only reworded two cover briefs (Daily, Palo Alto Networks).

Update, writer run at about 10:25 a.m. ET: still stale, now about five hours. `data_pull.sh` again pulled "data 2026-12-24 05:30 ET"; `data/news` unchanged. The queue was empty, so no new story. This run reworded the Palo Alto cover brief (second and last try; the shield's sign dropped again). The Daily cover still lacks its 'NVIDIA' sign but has had its two rewordings, so it is left as is. The Imperial Brands brief pushed at 6:31 a.m. ET (2026-12-24-imperial-brands-backs-...) still has no cover after three covers-job runs.

Update, writer run at about 12:25 p.m. ET: still stale, now about seven hours. `data_pull.sh` again pulled "data 2026-12-24 05:30 ET"; `data/news` unchanged. The queue was empty and the news held nothing material we haven't covered, so no new story. This run reworded the Supermicro/Coherent/Bloom Energy cover brief (second and last try; the first redraw lost the 'AI HARDWARE' sign and the server-rack hero and added garbled side signs).

Update, writer run at about 2:25 p.m. ET: quotes have recovered. `data_pull.sh` pulled "data 2026-12-24 14:15 ET" and `data/quotes/latest.json` is "asof 2026-12-24T14:15:09-05:00". Still broken: `data/prices/*.csv` end on 16 December (NVDA, MSTR checked), so `facts.py` and every price-file chart (`price`, `compare`, `moves`, `treemap`, `contrib`) are six sessions stale. This run used quote-based `hbars` and `stat` blocks instead. Per-ticker news files (`data/news/MSTR.json`, `GNRC.json`, `TPR.json`) also stop around 15-16 December while `data/news/market.json` is current.

Update, writer run at about 4:25 p.m. ET: quotes are current ("asof 2026-12-24T16:15:09-05:00"), but `data/prices/*.csv` still end on 16 December (NVDA, LRCX, AAPL checked), now seven sessions stale. This run's three lists used quote-based `hbars` charts instead of `compare`/`price`.

Update, writer run at about 5:25 p.m. ET: quotes are current ("asof 2026-12-24T17:00:10-05:00"), but `data/prices/*.csv` still end on 16 December (NVDA checked), now seven sessions stale. The queue was empty; this run wrote one brief (Trump says he will sign the chip export bill) with a quote-based `stat` block, and reworded the Imperial Brands/Altria cover brief (second and last try).
