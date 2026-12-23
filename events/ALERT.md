# Alert (writer run, Wednesday 23 December, 6:30 a.m. ET)

Price history in `data/prices/*.csv` still ends on 16 December (NVDA, MP, CDNS checked after the data pull of
"data 2026-12-23 05:30 ET"). The 17, 18, 21 and 22 December closes are missing, so `facts.py` reports 16 December
figures and the computed `price`, `compare`, `moves`, `treemap`, `contrib` and `stat` metric charts can't show this
week. The earlier alert (21 December) was deleted by the health check, but the gap was not fixed.

This run builds its charts from `data/quotes` (`hbars` and `stat` values) instead, and takes closes from the quotes'
`price` and `change_pct`.

Update (6:31 a.m. ET): `data/quotes/latest.json` is also stale. After a fresh pull at 6:31 a.m. ET it is still "asof
2026-12-23T05:30:10-05:00" (data branch "data 2026-12-23 05:30 ET"), more than 45 minutes old after 6 a.m. on a trading
day, so the 6:00 a.m. data run seems not to have landed. This run's Daily and briefs used only Tuesday's closes and
pre-market quotes stamped 5:30 a.m. ET or earlier, with the time stated.
