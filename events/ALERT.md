# Data problem: no data since 5:45 p.m. ET, and the data job looks stuck

Writer run at about 10:40 p.m. ET Thursday 31 December: the `data` branch was last pushed at 17:45 ET (22:45 UTC), almost 5 hours ago, past the 3-hour limit. The scheduled `data.yml` run that started at 22:47 UTC still shows `in_progress`, so it has probably hung, and no run has started since. The two runs before it (17:27 UTC schedule and 20:01 UTC manual) ended `cancelled`. So no new events have been queued since then either, and the evening queue was empty.

The faults below from the 4:25 p.m. run are still open.

# Data problem: daily price files still end on 16 December

Writer run at about 4:25 p.m. ET Thursday 31 December: the earlier alert was cleared after its 6-hour window, but the fault is not fixed. **575 of 581 files in `data/prices/` still end on 2026-12-16** (NVDA, FCX, UAL checked); quotes are current (16:15 ET). `price`, `compare`, `moves`, `treemap` and `contrib` charts and `facts.py` still stop on 16 December, so the market wrap used `hbars` charts from closing quotes and 2025 year-end closes from the price files. This has now lasted two weeks.

**Four covers still not drawn** about two hours after their stories were pushed at about 19:30 UTC: UAL why-it-moved, CoreWeave why-it-moved, the compounder list (ADI, CPAY, VST, QCOM) and the Datadog brief have no `.sha` or image in `assets/covers/story/`. The covers runs at 20:10 and 21:04 UTC drew other stories but skipped or failed these.
