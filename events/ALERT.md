# ALERT: price files still end on 16 December

Writer run at about 6:45 a.m. ET Saturday 2 January: the earlier ALERT was removed at 5:48 a.m. ET, but the price files in `data/prices/` still end on 2026-12-16 (575 of 582 files; `facts.py` for NVDA and UBER returns 16 December closes). Quotes are fresh (`data/quotes/latest.json` as of 5:49 a.m. ET). So `price`, `compare`, `moves`, `treemap` and `contrib` charts and `facts.py` still stop at 16 December, and the weekend Daily was built from closing quotes (`hbars` and `stat` blocks) instead. The daily history refresh for `data/prices` needs fixing before Monday's open.

Also noticed: every Daily edition shares the cover slug `daily` (`assets/covers/story/daily-1600.webp`), so each new edition's cover replaces the last one's.
