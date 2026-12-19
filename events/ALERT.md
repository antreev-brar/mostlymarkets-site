# Data alert: price history stale

- Noticed by the writer run at 06:40 ET on Saturday 19 December 2026. The health check removed the earlier alert at
  23:01 ET on Friday, but the price history is still broken.
- `data/prices/` still ends on Wednesday 16 December (AAPL checked: last bar 2026-12-16). There are no bars for
  Thursday 17 or Friday 18 December, so `facts.py` and the computed charts (`price`, `compare`, `moves`, `treemap`,
  `contrib`) stop at Wednesday's close. `refresh_marks.json` says history ran on 2026-12-18 but the files lack the bars.
- Quotes are fine: `data/quotes/latest.json` as of 05:30 ET Saturday.
- This run: queue empty, no stories written; reworded six cover briefs.

## Update, writer run at 09:40 ET Saturday 19 December

- The data branch is now stale too: its last commit is "data 2026-12-19 05:48 ET", nearly four hours old (the limit off
  market hours is three).
- No events have been queued since 00:18 ET, so Saturday's Daily, analysis slots and list events are missing from the
  queue.
- In GitHub Actions, the scheduled `data` run created at 08:26 UTC waited about five hours for a runner and only started
  its job at 13:44 UTC (still in progress at "Watch the market"); a newer scheduled run is pending behind it. Earlier
  runs at 02:31 and 07:48 UTC were cancelled.
- This run: the queue was empty; wrote one brief from Friday-evening headlines (Berkshire's Delta stake). Price history
  still ends 16 December.

## Update, writer run at 12:35 ET Saturday 19 December

- The data branch is fresh again (last commit "data 2026-12-19 12:28 ET"), and today's Daily, analysis and list events
  were queued at 12:28 ET.
- Price history is still broken: `data/prices/` (AAPL, NVDA, JPM checked) still ends on Wednesday 16 December, so
  `facts.py` and the computed charts stop there.
- Knock-on: the Daily pack's `week_moves` runs from 11 December to the 16 December close, not to Friday's close
  (it lists CoreWeave +15.7%; the 11 to 18 December move from quotes is +36.2%). The weekend Daily used hand-built
  charts from price files (11 December) and quotes (18 December) instead.
- This run: wrote the weekend Daily, the narrative, viewpoints, two lists, a breakdown and one brief; reworded one
  cover brief (Oracle pipeline). Three covers still fail after two rewordings and were left alone: the fast-grower list
  (FAST GROWERS missing), Friday's market wrap ('3DAYS UP') and the weekly movers ('COREWEVE', 'UP 38' without %).

## Update, writer run at 15:35 ET Saturday 19 December

- Price history is still broken: `data/prices/` (TPL, GOOGL, HUBB, LITE, NVDA checked) still ends on Wednesday 16 December.
  Quotes are fresh (15:00 ET). Computed charts in this run's list stop at 16 December and say so in their subtitle.
- This run: wrote the compounder list (Alphabet, Cadence, Hubbell; skip Lumentum) and a brief on Progressive buying Fetch.
  Skipped the breakdown slot: Berkshire, the only eligible candidate, was broken down on 15 November. Reworded five cover
  briefs (Oracle pipeline for the second and last time; Anthropic narrative, weekend Daily, Berkshire-Delta, Emirates-Boeing).
