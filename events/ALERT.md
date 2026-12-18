# Data alert: quotes stale

- Noticed by the writer run at 06:31 ET on Friday 18 December 2026.
- `data/quotes/latest.json` on the `data` branch is as of 05:31 ET (60 minutes old), past the 45-minute limit
  for 06:00-20:00 ET on a trading day. The last `events:` commit on main is 05:02 ET, and the 06:07 ET backup
  cron had not posted new data by 06:31 ET.
- The price history in `data/prices/` also has no bar for Thursday 17 December yet (it ends 16 December), so the
  computed charts (`contrib`, `treemap`, `moves` and `compare` ending 17 December) can't show Thursday.
- What was published anyway: the Daily for 18 December, built on Thursday's closes and the 5:30 a.m. ET
  pre-market quotes (each labelled with its time). Nothing else in the queue depended on live prices.

## Update, writer run at 07:26 ET

- Still stale: the `data` branch's last commit is `data 2026-12-18 05:31 ET` (about 2 hours old), and the last
  `events:` commit on main is still 05:02 ET, so no data-job run has landed for over two hours (it should run every
  30 minutes before 09:30 ET). The news files are also frozen at 05:31 ET.
- The queue was empty. Nothing published this run: no material uncovered news in the 05:31 ET headlines.
- Covers: the Daily's cover is fine. The 17 December Moderna why-it-moved cover still lacks its 'MODERNA' sign after
  two rewordings, so it is left as is. Four briefs reworded at 06:30 ET (Nvidia hearing, Thursday wrap, Jabil movers,
  UPS) have not been redrawn yet.

## Update, writer run at 09:30 ET

- Still stale: the `data` branch's last commit is still `data 2026-12-18 05:31 ET`, now about four hours old, and no
  data-job `events:` commit has landed on main since 05:02 ET. The market opens with no live quotes, no 17 December price
  bars and no new events (Darden reported before the bell and was never queued).
- Published this run: a brief on Darden's fiscal Q2 results (written from the release and press coverage, without a
  live price), and second rewordings of the Thursday-wrap and Jabil-movers cover briefs. The UPS cover still lacks its
  'UPS' sign after two rewordings and is left as is; the Nvidia-hearing brief reworded at 06:30 ET has not been redrawn.
