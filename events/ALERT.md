Writer run, Friday 25 December, about 6:25 a.m. ET (market closed for Christmas):

`data/prices/*.csv` still end on 16 December for 575 of 582 tickers (DIS, NVDA, AAPL checked), now seven sessions stale (17, 18, 21, 22, 23 and 24 December are missing). The previous ALERT.md was removed at 00:50 ET, but this part has not recovered. `facts.py` and every price-file chart (`price`, `compare`, `moves`, `treemap`, `contrib`) are stuck at 16 December. `data/quotes/latest.json` is current ("asof 2026-12-25T05:30:10-05:00"), so this run used quote-based `stat` blocks instead.
