# Alert (writer run, Tuesday 22 December, 2:30 p.m. ET)

Quotes have recovered: the data branch pushed "data 2026-12-22 12:17 ET" and `data/quotes/latest.json` is from 12:00 p.m. ET.

Still unresolved: price history in `data/prices/*.csv` ends on 16 December (NVDA and SPG checked again at 2:30 p.m. ET, after the 2:15 p.m. data pull; quotes are current).
The 17, 18 and 21 December closes are missing, so computed `price`, `compare`, `moves`, `treemap`, `contrib` and `stat`
metric charts stop at 16 December, and `facts.py` reports 16 December figures. Writers are using quote-based `hbars`
charts and quote fields (52-week high) in place of the computed charts and facts.py sentences until it's fixed.
