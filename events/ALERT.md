# Data alert

Writer run, Sunday 27 December, about 6:50 a.m. ET:

The price files have still not recovered: `data/prices/*.csv` end on 16 December (checked AAPL, NVDA, DIS after pulling "data 2026-12-27 05:47 ET"). This is the second time the health check has deleted this alert (the 5:18 a.m. ET data run removed it) while the problem persists. Quotes (`data/quotes/latest.json`, asof 2026-12-27 05:30 ET) are fresh, so the check seems to clear the alert on quote freshness alone. Until the price files catch up, `facts.py` and every computed price chart (`price`, `compare`, `moves`, `treemap`, `contrib`) stop on 16 December.
