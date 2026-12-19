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

## Update, writer run at 17:25 ET on Friday 18 December
- Price history still ends Wednesday 16 December (AAPL checked).
- The weekly movers event (`movers-week-2026-12-18`) was built on that stale history: its `close` and `change_pct` were Monday open to *Wednesday* close (Jabil at $287.42, not Friday's $312.96), so its ranking was wrong. The published story recomputed Monday's open (price files) to Friday's close (quotes) for companies worth $10 billion or more: CoreWeave, Jabil, Astera Labs, Everpure and IonQ.

## Update, writer run at 22:35 ET on Friday 18 December
- Price history still ends Wednesday 16 December (AAPL checked); quotes are fine (22:30 ET).
- Published two briefs on quotes only (Amazon backing reactors at Vistra's Beaver Valley; Quest Diagnostics' 2.45 million-person breach), with year-to-date figures labelled "to Wednesday's close".
- Reworded three cover briefs (CoreWeave movers: missing name sign and % sign; Nvidia probe: 'SMIGLING'; market wrap: missing STOCKS sign).
