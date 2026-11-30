# ALERT (writer, 2026-11-30 06:35 ET)

data/prices/<T>.csv ends at 2026-11-25 for every ticker checked (NVDA, AAPL, MRVL, TRGP, XOM): the 27 November session (Friday's half day) is missing, three days later.
The quote fallback in marketdata.read_prices doesn't fill it either, because the quote's prev_close equals its price (150.49 for NVDA), so the check against the last bar fails.

Effect: facts.py, price/compare/moves charts and stat metrics stop at 25 November. Quotes (data/quotes/latest.json, 06:15 ET) are fresh.
This morning's Daily used charts that end on 25 November and took Friday's figures from quotes.
