# ALERT: SNDK price history is not adjusted for Sandisk's 8-for-1 split

Found by the writer on Friday 11 December 2026, 4:35 p.m. ET.

- `data/prices/SNDK.csv` drops from 835.06 (2026-11-06) to 110.81 (2026-11-09) with no adjustment. Sandisk did an 8-for-1 forward split (record date 9 November, split-adjusted trading from 20 November 2026; Sandisk 8-K of 29 October 2026).
- So `python3 pipeline/facts.py SNDK` reports wrong figures: "96.3% below its 52-week closing high of $2,335.00", "down 63.9% this year", and a wrong 5-year return. Price charts, `compare`/`moves` charts and the pack's 52-week figures for SNDK are wrong too.
- `analyse.py SNDK` also looks off (EPS of $124.47 against an $85.59 price, "-70.9% from its 52-week high").
- Fix needed: an entry for SNDK in the corporate-action `ADJUSTMENTS` (factor 0.125 before the split date) or a re-pull of the adjusted history. Until then the writer leaves SNDK out of lists and moves.
