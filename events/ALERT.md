# Data alert

Writer run, Sunday 27 December, about 6:50 a.m. ET:

The price files have still not recovered: `data/prices/*.csv` end on 16 December (checked AAPL, NVDA, DIS after pulling "data 2026-12-27 05:47 ET"). This is the second time the health check has deleted this alert (the 5:18 a.m. ET data run removed it) while the problem persists. Quotes (`data/quotes/latest.json`, asof 2026-12-27 05:30 ET) are fresh, so the check seems to clear the alert on quote freshness alone. Until the price files catch up, `facts.py` and every computed price chart (`price`, `compare`, `moves`, `treemap`, `contrib`) stop on 16 December.

Writer run, Sunday 27 December, about 9:45 a.m. ET:

Still unresolved, and the data job is now behind as well. The last data commit is "data 2026-12-27 05:47 ET", so quotes are more than 4 hours old (the limit is 3 hours outside trading hours). The scheduled `data.yml` run created at 10:01 UTC waited in the queue until 13:42 UTC and is still in its "Watch the market" step. Earlier scheduled runs (02:45, 23:30, 20:00, 15:37 UTC) were all cancelled. No 27 December events (daily, week-ahead, analysis slots) have been queued yet, so this run found an empty queue and published nothing. Price files still end on 16 December.

Writer run, Sunday 27 December, about 12:50 p.m. ET:

Quotes have recovered (`data/quotes/latest.json` asof 12:30 p.m. ET, data commit "data 2026-12-27 12:47 ET") and the 12:25 p.m. ET data run queued today's events. The price files are still broken: `data/prices/*.csv` end on 16 December (checked AAPL, NVDA, UBER, VLO). This run published six stories (Sunday Daily, narrative, viewpoints, week-ahead, two lists) using quotes, filings and sourced figures only, with no computed price, compare, moves, treemap or contrib charts. The covers job has drawn nothing since 05:23 UTC, so the Disney breakdown cover brief reworded at 11:36 UTC and today's new covers are still waiting.

Writer run, Sunday 27 December, about 3:45 p.m. ET:

Price files still end on 16 December (checked FTNT, CRM, AAPL, NVDA, EQT after pulling "data 2026-12-27 15:17 ET"); quotes are fresh (asof 3:00 p.m. ET). The covers job has recovered (it drew covers at 18:33 UTC). This run published two stories (a high-margin list and a Salesforce breakdown); the breakdown's one price chart is labelled "to 16 December". Every breakdown candidate in the queue's pack had been broken down in the last 30 days, so this run chose Salesforce, which was not in the pack.
