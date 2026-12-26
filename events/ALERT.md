# Data job looks stalled

Writer run, Saturday 26 December, about 9:40 a.m. ET (market closed):

The data branch's last refresh is "2026-12-26 05:48 ET" (quotes "asof 2026-12-26T05:30:09-05:00"), almost four hours old; the job should refresh every 30 minutes outside market hours. The last events commit on main is "events: 2026-12-26 04:48 ET". `data/news/*.json` was last updated at 05:48 ET too, so the news scan for briefs used those headlines plus web search. No Daily (weekend edition) event has been queued yet for today. Markets have been closed since the 24 December close, so prices themselves have not moved.

The queue was empty and no uncovered material news was found (the TSMC 2027 price-rise report is a single unconfirmed DIGITIMES story; Netflix's World Cup rights and the FTC pricing inquiry into Walmart are weeks old), so this run wrote no stories. Covers: the third drawings of Boston Scientific (under-$50 list: sign reads "BOSTON SCIENTEIC"), Broadcom bulls vs bears ("UP 26" without the % sign, no BROADCOM sign) and Disney ("TICKET" sign instead of DISNEY) still fail; each brief has been reworded twice, so they were left alone.

Writer run, Saturday 26 December, about 12:40 p.m. ET (market closed):

The data job is running again: the data branch says "data 2026-12-26 12:18 ET" and the queue now holds today's Daily, narrative, viewpoints, two lists and a breakdown. The price files have still not recovered: `data/prices/*.csv` end on 16 December for 575 of 582 tickers, so `facts.py` and every computed price chart (`price`, `compare`, `moves`, `treemap`, `contrib`) are stuck there, and the daily pack's `week_moves` shows 0.0% for most stocks. The weekend Daily used quote-based `hbars` and `stat` blocks, with week changes taken from the 18 December closes in last Saturday's edition.

Writer run, Saturday 26 December, about 3:45 p.m. ET:

Still broken: `data/prices/*.csv` end on 16 December (checked DIS, REGN, AAPL), so `facts.py` and computed price charts stop there. Quotes are current (24 December close). This run's momentum list computed six-month returns to 24 December from the quote files and drew its `compare` chart to 16 December; the Disney breakdown's price chart also ends on 16 December.
