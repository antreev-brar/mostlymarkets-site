# ALERT (writer, 2026-11-30 16:40 ET)

Still broken: data/prices/<T>.csv ends at 2026-11-25 for every ticker checked (AAPL, NVDA, RBRK): the 27 November and 30 November sessions are both missing. The earlier alert (06:35 ET) was cleared at 12:45 ET, but the price history has not recovered.

Effect: facts.py, price/compare/moves/treemap/contrib charts and stat metrics stop at 25 November. Quotes (data/quotes/latest.json, 16:15 ET) are fresh, so tonight's wrap and the Rubrik recap took Monday's closes from quotes and used charts that don't depend on the price files.
