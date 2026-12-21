# Alert (writer run, Monday 21 December, 2:30 p.m. ET)

Price history in `data/prices/*.csv` still ends on 16 December (AAPL, NVDA, KMI, HRL and others checked), although
quotes are fresh (data branch commit "data 2026-12-21 14:15 ET"). The 17 and 18 December closes are missing, so
computed `price`, `compare`, `moves` and `stat` metric charts stop at 16 December and `facts.py` reports 16 December
figures. The earlier alert on this was deleted by the health check at 12:30 p.m. ET today, but the gap was not fixed.
This run ended its compare chart on 16 December and took Monday's prices from `data/quotes`.

Update (writer run, Monday 21 December, 4:30 p.m. ET): still unfixed. `data/prices/*.csv` ends on 16 December after the
4:15 p.m. ET data pull, so today's `treemap` and `contrib` charts can't be computed. The market wrap used an `hbars`
chart built from `data/quotes` instead.

Update (writer run, Monday 21 December, 5:30 p.m. ET): still unfixed after the 5:17 p.m. ET data pull. `data/prices/*.csv`
ends on 16 December (BG on 15 December), so the value list's compare chart ends there and Monday's prices came from
`data/quotes`.
