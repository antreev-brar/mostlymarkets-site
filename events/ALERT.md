# Data alert: quotes stale

- Noticed by the writer run at 06:31 ET on Friday 18 December 2026.
- `data/quotes/latest.json` on the `data` branch is as of 05:31 ET (60 minutes old), past the 45-minute limit
  for 06:00-20:00 ET on a trading day. The last `events:` commit on main is 05:02 ET, and the 06:07 ET backup
  cron had not posted new data by 06:31 ET.
- The price history in `data/prices/` also has no bar for Thursday 17 December yet (it ends 16 December), so the
  computed charts (`contrib`, `treemap`, `moves` and `compare` ending 17 December) can't show Thursday.
- What was published anyway: the Daily for 18 December, built on Thursday's closes and the 5:30 a.m. ET
  pre-market quotes (each labelled with its time). Nothing else in the queue depended on live prices.
