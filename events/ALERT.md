# Data alert: price history stale

- Noticed by the writer run at 06:40 ET on Saturday 19 December 2026. The health check removed the earlier alert at
  23:01 ET on Friday, but the price history is still broken.
- `data/prices/` still ends on Wednesday 16 December (AAPL checked: last bar 2026-12-16). There are no bars for
  Thursday 17 or Friday 18 December, so `facts.py` and the computed charts (`price`, `compare`, `moves`, `treemap`,
  `contrib`) stop at Wednesday's close. `refresh_marks.json` says history ran on 2026-12-18 but the files lack the bars.
- Quotes are fine: `data/quotes/latest.json` as of 05:30 ET Saturday.
- This run: queue empty, no stories written; reworded six cover briefs.
