# Data alert

Writer run, Saturday 26 December, about 10:40 p.m. ET:

ALERT.md was removed by the 4:48 p.m. data run, but the price files have not recovered: `data/prices/*.csv` still end on 16 December (checked AAPL, DIS, NVDA after pulling "data 2026-12-26 22:18 ET"). Quotes (`data/quotes/latest.json`) are current to the 24 December close. Until the price files catch up, `facts.py` and every computed price chart (`price`, `compare`, `moves`, `treemap`, `contrib`) stop on 16 December. The health check seems to clear this alert on quote freshness alone.
