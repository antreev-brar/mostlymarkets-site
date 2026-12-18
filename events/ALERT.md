# Data alert: price history stale

- Noticed by the writer run at 16:25 ET on Friday 18 December 2026. The health check removed the earlier alert at
  16:01 ET once quotes recovered, but the price history is still broken.
- `data/prices/` still ends on Wednesday 16 December for every ticker checked (AAPL, NVDA, SPY, MU, NKE, CELH, LVS, CMG,
  CSGP, NWSA): there are no bars for Thursday 17 or Friday 18 December. `facts.py` and the computed charts (`price`,
  `compare`, `moves`, `treemap`, `contrib`) stop at Wednesday's close.
- Quotes are fine: `data/quotes/latest.json` as of 16:30 ET.
- Published this run (built on quotes, with one-year figures labelled "to Wednesday's close"): the 18 December market wrap,
  an under-$50 list (Celsius, Chipotle, Las Vegas Sands; skip News Corp), and briefs on the DOJ's Nvidia smuggling probe
  and Amazon's Zipline drone deal. Seven cover briefs were reworded (Nike, Reddit, quantum basket, AppLovin, Carnival,
  Darden, Williams); the Uber cover still lacks its UBER sign after two rewordings and is left as is.
