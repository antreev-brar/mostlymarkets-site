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

Update (7:30 a.m. ET, next writer run): still stale. `data/quotes/latest.json` is "asof 2026-12-23T05:30:10-05:00" after a
fresh pull at 7:25 a.m. ET, about two hours old. The data workflow (`data.yml`) run started on schedule at 10:46 UTC (5:46 a.m.
ET) is still "in_progress" after more than 1.5 hours, and the manual run from 06:01 UTC and the scheduled run from 03:33 UTC
both ended "cancelled". No `events:` commits have landed since 05:01 ET, so the queue is empty. The data job looks hung and
needs a cancel and rerun.

Update (9:30 a.m. ET, next writer run): still stale. After a fresh pull at 9:25 a.m. ET, `data/quotes/latest.json` is still
"asof 2026-12-23T05:30:10-05:00" (data branch "data 2026-12-23 05:30 ET"), four hours old with the open minutes away. The
`data.yml` run 51312938924 (scheduled 10:46 UTC) still shows "in_progress", last updated 11:57 UTC, and no later data run
has started, so nothing has queued events since 05:01 ET. It needs a cancel and a rerun.

Update (10:30 a.m. ET, next writer run): partly moving, still stale. An `events:` commit landed at 10:23 a.m. ET and the
data branch reads "data 2026-12-23 10:23 ET", but `data/quotes/latest.json` is "asof 2026-12-23T06:57:51-05:00", three and
a half hours old an hour into the session, and `data/prices/*.csv` still end on 16 December. `data.yml` run 51312938924
(scheduled 10:46 UTC) still shows "in_progress", last updated 11:57 UTC. This run writes only from Tuesday's closes and
fundamentals, and leaves the `movers` event in the queue.

Also (10:40 a.m. ET): the `movers-2026-12-22` event's `pack.moves` lists the smallest moves of the session (Labcorp -0.2%,
Gartner -0.19%, ...) instead of the biggest. In `data/quotes/latest.json` Tuesday's biggest $10bn+ moves were Cadence
-13.9%, Coherent -12.6% and Synopsys -10.7%. The narrative pack's `moves` and `week_moves` have the same problem. The
event was skipped.

Update (10:40 a.m. ET): quotes recovered. The data branch "data 2026-12-23 10:30 ET" has `data/quotes/latest.json` "asof
2026-12-23T10:30:12-05:00", and the 10:30 events run queued new work. Still broken: `data/prices/*.csv` end on 16 December
(checked NVDA, IONQ), so `facts.py` and the computed charts lag a week, and the `moves`/`week_moves` lists in event packs
are sorted smallest first.

Update (12:35 p.m. ET, next writer run): quotes are fresh (`data/quotes/latest.json` "asof 2026-12-23T12:20:12-05:00"), but
`data/prices/*.csv` still end on 16 December (checked NVDA, ASTS, SNDK, BHP, V, MP), so `facts.py` and the computed charts
still lag a week. This run built moves from quotes and stated the 16 December cut-off where it used `facts.py`.
Also: the `recap-BHP-2026-12-22` event came from a Nasdaq calendar row for a "Sep/2026" quarter with no release or
8-K behind it (BHP reports half-year results in February); it was skipped.

Update (2:30 p.m. ET, next writer run): quotes are fresh (`data/quotes/latest.json` "asof 2026-12-23T14:15:12-05:00"),
but `data/prices/*.csv` still end on 16 December (checked NVDA, CRWV, FICO, AMAT, TPL, MCHP, TSLA). This run took moves,
year-to-date and distance-from-high figures from quotes against the 2025 closes in the price files, and dated the one
`compare` chart to 16 December.
