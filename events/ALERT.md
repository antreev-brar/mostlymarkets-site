Writer run, Friday 25 December, about 6:25 a.m. ET (market closed for Christmas):

`data/prices/*.csv` still end on 16 December for 575 of 582 tickers (DIS, NVDA, AAPL checked), now seven sessions stale (17, 18, 21, 22, 23 and 24 December are missing). The previous ALERT.md was removed at 00:50 ET, but this part has not recovered. `facts.py` and every price-file chart (`price`, `compare`, `moves`, `treemap`, `contrib`) are stuck at 16 December. `data/quotes/latest.json` is current ("asof 2026-12-25T05:30:10-05:00"), so this run used quote-based `stat` blocks instead.

Writer run, Friday 25 December, about 10:30 a.m. ET (market closed for Christmas):

The data branch has stopped updating. Its last commit is "data 2026-12-25 05:30 ET" (10:30 UTC), and `data/quotes/latest.json` says "asof 2026-12-25T05:30:10-05:00", five hours old, past the 3-hour limit for a non-trading day. The data job should run every 30 minutes, so about ten runs are missing. The price files still end on 16 December (see above). The story queue was empty and no new news has arrived since 05:30 ET, so this run wrote no stories. The Ares (XPLR) and Disney (Avengers) stories pushed this morning still have no covers drawn.

Writer run, Friday 25 December, about 12:30 p.m. ET (market closed for Christmas):

The data branch is updating again: `data/quotes/latest.json` says "asof 2026-12-25T12:00:09-05:00". The price files have not recovered: `data/prices/*.csv` still end on 16 December (NVDA, AAPL, AVGO, HPQ checked), so `facts.py` and every computed price chart are still stuck there. This run wrote six stories (an Apple narrative, Broadcom viewpoints, two lists, and Coinbase and Amazon briefs). It used quote-based `stat` and `hbars` charts and computed year-to-date changes from the 31 December 2025 close in the price files and the 24 December quote. The Ares, Disney, chip-bill and Strategy covers are still waiting to be drawn or redrawn.

Writer run, Friday 25 December, about 2:30 p.m. ET (market closed for Christmas):

Quotes are current ("asof 2026-12-25T14:15:08-05:00"). The price files still end on 16 December (AMD checked). The covers job's last commit is from 8:16 a.m. ET, so none of today's eight stories has a cover yet. This run skipped three immaterial news briefs (AMD, AT&T, Cisco) and found no uncovered material news, so it wrote no stories.

Writer run, Friday 25 December, about 4:30 p.m. ET (market closed for Christmas):

Quotes are current ("asof 2026-12-25T16:15:09-05:00"). The price files still end on 16 December (NVDA, ALL, COF, USB, OMC checked), so this run's value list used a fundamentals `bars` chart and a year-to-date `hbars` chart from the 31 December 2025 close and the 24 December quote. Covers: five of today's covers failed the check and had their briefs reworded (Boston Scientific, XPLR, Broadcom, Disney, Apple). The Strategy (MSTR) cover still lacks its STRATEGY sign after three drawings and was left alone.

Writer run, Friday 25 December, about 5:25 p.m. ET (market closed for Christmas):

Quotes are current ("asof 2026-12-25T17:00:09-05:00"). The price files still end on 16 December (NVDA, AAPL checked). The queue was empty and no uncovered material news was found (Berkshire's Delta stake was covered on 19 December), so this run wrote no stories. Covers: the Generac (GNRC) cover's third drawing still has no GENERAC sign and shows a stray "RP1" sign; its brief has been reworded twice, so it was left alone. The five briefs reworded at 4:30 p.m. (Boston Scientific, XPLR, Broadcom, Disney, Apple) and the Allstate value list have not been drawn yet.
