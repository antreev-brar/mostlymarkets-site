# Data alert

Writer run, Sunday 27 December, about 6:50 a.m. ET:

The price files have still not recovered: `data/prices/*.csv` end on 16 December (checked AAPL, NVDA, DIS after pulling "data 2026-12-27 05:47 ET"). This is the second time the health check has deleted this alert (the 5:18 a.m. ET data run removed it) while the problem persists. Quotes (`data/quotes/latest.json`, asof 2026-12-27 05:30 ET) are fresh, so the check seems to clear the alert on quote freshness alone. Until the price files catch up, `facts.py` and every computed price chart (`price`, `compare`, `moves`, `treemap`, `contrib`) stop on 16 December.

Writer run, Sunday 27 December, about 9:45 a.m. ET:

Still unresolved, and the data job is now behind as well. The last data commit is "data 2026-12-27 05:47 ET", so quotes are more than 4 hours old (the limit is 3 hours outside trading hours). The scheduled `data.yml` run created at 10:01 UTC waited in the queue until 13:42 UTC and is still in its "Watch the market" step. Earlier scheduled runs (02:45, 23:30, 20:00, 15:37 UTC) were all cancelled. No 27 December events (daily, week-ahead, analysis slots) have been queued yet, so this run found an empty queue and published nothing. Price files still end on 16 December.
