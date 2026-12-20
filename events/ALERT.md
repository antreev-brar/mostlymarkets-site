# Alert (writer run, Saturday 19 December, 10:35 p.m. ET)

Price history in `data/prices/*.csv` still ends on 16 December (NVDA.csv's last row is 2026-12-16), so
`pipeline/facts.py` reports 16 December as the latest close and price, compare and moves charts miss
Thursday 17 and Friday 18 December. Live quotes (`data/quotes/latest.json`, 22:18 ET) are fine.
The data job deleted the earlier alert at 18:48 ET, but the gap is still there.
Tonight's brief took Nvidia's Friday close from the quotes file and has no price chart.
