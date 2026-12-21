# Alert (writer run, Monday 21 December, 6:40 a.m. ET)

Price history in `data/prices/*.csv` still ends on 16 December (MO.csv, AAPL.csv), even though
`data/quotes/refresh_marks.json` says `"history": "2026-12-18"` and quotes are fresh (data branch commit
"data 2026-12-21 06:17 ET"). The 17 and 18 December closes are still missing, so computed `price`, `compare`,
`moves` and `stat` metric charts stop at 16 December and `facts.py` reports 16 December figures.
This run works around it by ending charts on 16 December and taking 18 December closes and pre-market prices from
`data/quotes`. The earlier alert about this was cleared at 17:17 ET on 20 December, but the gap was not fixed.
