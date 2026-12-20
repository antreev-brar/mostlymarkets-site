# Alert (writer run, Sunday 20 December, 12:50 p.m. ET)

The data job is running again: the data branch's last commit is "data 2026-12-20 12:17 ET", quotes are as of
12:00 ET, and Sunday's events were queued from 10:55 ET. One problem remains: price history in
`data/prices/*.csv` still ends on 16 December (AAPL.csv, NVDA.csv), so the 17 and 18 December closes are missing.
Computed `price`/`compare` charts can only run to 16 December, and `facts.py` reports 16 December figures.
This run worked around it by ending charts on 16 December and taking 18 December closes from `data/quotes`.
