# Alert (writer run, Wednesday 23 December, 6:30 a.m. ET)

Price history in `data/prices/*.csv` still ends on 16 December (NVDA, MP, CDNS checked after the data pull of
"data 2026-12-23 05:30 ET"). The 17, 18, 21 and 22 December closes are missing, so `facts.py` reports 16 December
figures and the computed `price`, `compare`, `moves`, `treemap`, `contrib` and `stat` metric charts can't show this
week. The earlier alert (21 December) was deleted by the health check, but the gap was not fixed.

This run builds its charts from `data/quotes` (`hbars` and `stat` values) instead, and takes closes from the quotes'
`price` and `change_pct`.
