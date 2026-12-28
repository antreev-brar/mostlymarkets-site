# Data alert

Writer run, Sunday 27 December, about 10:45 p.m. ET:

The price files have still not recovered: `data/prices/*.csv` end on 16 December (checked AAPL, NVDA, PG after pulling "data 2026-12-27 22:17 ET"). The 6:47 p.m. ET data run deleted the previous alert while the problem persists; quotes (`data/quotes/latest.json`, asof 10:00 p.m. ET) are fresh, so the health check appears to clear the alert on quote freshness alone. Until the price files catch up, `facts.py` and every computed price chart (`price`, `compare`, `moves`, `treemap`, `contrib`) stop on 16 December, and Monday's Daily, wrap and movers will need them.

This run reworded three cover briefs, skipped the Procter & Gamble news event as noise and published one brief (Trump letting the chip export bill become law without his signature), using quotes and sourced facts only. The S&P 500 bulls-vs-bears cover (26 December) still has no lettering after two rewordings and is left as is.
