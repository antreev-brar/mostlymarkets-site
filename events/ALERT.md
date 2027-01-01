# Data problem: daily price files still end on 16 December

Writer run at about 6:30 a.m. ET Friday 1 January: the 31 December alert was cleared once quotes came back (the data branch was pushed at 05:49 ET and `data/quotes/latest.json` is as of 05:30 ET, so quotes are fresh), but the price-file fault is not fixed. `data/prices/*.csv` still end on 2026-12-16 (NVDA and NSC checked), even though `refresh_marks.json` says `history` ran on 2027-01-01 and `history-catchup` on 2026-12-31. `price`, `compare`, `moves`, `treemap` and `contrib` charts and `facts.py` therefore still stop on 16 December. This has now lasted more than two weeks.

Also: no cover has been drawn since 23:44 UTC on 31 December, so the four briefs reworded at 03:37 UTC and the Canada tariff story are still waiting for the covers job.
