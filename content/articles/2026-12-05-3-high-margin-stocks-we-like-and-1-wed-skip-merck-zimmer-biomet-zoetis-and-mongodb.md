+++
title = "3 High-Margin Stocks We Like and 1 We'd Skip: Merck, Zimmer Biomet, Zoetis and MongoDB"
dek = "Four companies that keep about 70 cents of every sales dollar after making the product. Three turn it into profit and cash at a fair price; one doesn't yet."
type = "list"
published = 2026-12-05T15:39:13-05:00
author = "theo-park"
tickers = ["MRK", "ZBH", "ZTS", "MDB"]
event = "list-2026-12-05-3"
moves = [
  { ticker = "MRK", price = 144.56, change_pct = 1.27, session = "close", asof = 2026-12-04T16:00:00-05:00 },
  { ticker = "ZBH", price = 109.18, change_pct = 2.91, session = "close", asof = 2026-12-04T16:00:00-05:00 },
  { ticker = "ZTS", price = 81.5, change_pct = 3.7, session = "close", asof = 2026-12-04T16:00:00-05:00 },
  { ticker = "MDB", price = 260.09, change_pct = 0.03, session = "close", asof = 2026-12-04T16:00:00-05:00 },
]
sources = [
  "https://www.sec.gov/Archives/edgar/data/0001136869/000119312526446145/zbh-ex99_1.htm",
  "https://www.mddionline.com/orthopedic/zimmer-biomet-lifts-2026-guidance-amid-post-layoff-restructuring",
  "https://247wallst.com/cards/zimmer-biomet-q3-2026-earnings-zbh-01m6k5e7j5m66ze2601a09dd7x",
  "https://www.defenseworld.net/?p=6598871",
  "https://www.thepharmaletter.com/insights/mercks-subcutaneous-defense-of-keytruda-takes-shape-ahead-of-2028",
  "https://fiercepharma.com/pharma/merck-scores-fda-approval-subcutaneous-keytruda",
  "https://www.tradingview.com/news/urn:summary_document_transcript:quartr.com:4975698:0-zts-apoquel-share-losses-eased-as-innovation-efficiency-and-new-therapies-shape-growth-plans/",
  "https://news.google.com/rss/articles/CBMiywFBVV95cUxPUUQzMjNJZllZWU93UVhCVi1sQl9yejdQQ0RFTGpKSnY1Z0xSNGozLW9aZjdBQlhPSHVraWF2YmNlVkdCVVBGazBtaVp6ZTFGN1h3dDJnMzg5ZUZ1dXFJcTZleGtTWFBZd2tyYmdRdDVocXlmWjlpeHh2T1c0bVEtQndRb1NlSXRvYVE1OU1ld1ZPRXBIcXFHeEJwc3hJd3hHVHRVYXl2V2pPR21HbnVJUWJDTEd3Rng4VTJ5VXpmOG1IU0NCNEYzYU1aMA?oc=5",
]
cover_brief = "A busy maximalist cartoon of a crowded old country dairy barn, packed edge to edge with grey-haired dairymen in aprons: in the centre a giant shiny steel milk churn overflows with thick cream into buckets and stands on a low wooden stage whose whole front is a huge flat white board half the frame wide, facing the viewer, reading in plain black block capitals 'MERCK', while high above the churn, hung straight across the barn rafters in the middle of the frame, one huge flat blue cloth banner reads in plain thick white block capitals 'HIGH MARGINS', while balding dairymen cheer and skim the cream with ladles, a smaller plain churn at the side leaks thin milk as a worried bearded man plugs it with his thumb, a middle-aged vet in a white coat checks a calm sheepdog, a grey-haired surgeon carries a giant plain artificial knee joint, a cat laps spilled cream, a farmer weighs a plain sack on old scales, a pigeon sits on a hay bale and a news crew films from the hayloft; every other surface is blank and unmarked"
cover_alt = "A cartoon of a cream-filled milk churn on a MERCK stage under a HIGH MARGINS banner while a smaller churn leaks"
cover_text = ["MERCK", "HIGH MARGINS"]
+++

A high gross margin only says a company keeps most of each sales dollar after paying for the product. MongoDB's results on Tuesday, 1 December showed why that isn't enough: it keeps about 73 cents, yet its stock has **fallen 20.8% in a month** after a forecast that implied growth slowing to about 17% ([our recap](/news/2026-12-01/mongodb-mdb-beats-q3-estimates-but-its-forecast-implies-slower-growth/)). The test that matters is what reaches the bottom line, and at what price.

Our screen ranked the stocks we haven't listed in the past 14 days by gross margin over the 12 months to September or October 2026, from SEC filings. We then judged each with `analyse.py` against its own peer group: operating margin and its five-year trend, free cash flow, share count and the forward price-to-earnings ratio, all as of Friday's close.

```picks
like: MRK, ZBH, ZTS
skip: MDB
```

## 3 stocks we like

### 1. Merck ($MRK)
**Gross margin: 71.8%, 12 months to September 2026.** The drugmaker behind Keytruda, the cancer immunotherapy that brings in almost half its sales.

1. **Earnings per share grew 21.2% a year over five fiscal years**, in the top quarter of 18 drugmakers in our data, against a 13.4% median. Merck also cut its share count 2.5% in two years.
2. **The quarter was strong.** Third-quarter sales rose 5% to $18.09 billion, ahead of the LSEG consensus, and Merck raised its 2026 profit forecast ([our recap](/news/2026-10-29/merck-mrk-tops-q3-estimates-as-keytruda-and-gardasil-outperform/)). Its trailing P/E of 149 is distorted by charges for buying Cidara and Terns this year.
3. **It is already moving patients off the drug that loses its patent.** Keytruda's core US patent expires in December 2028, The Pharma Letter and Fierce Pharma reported; the under-the-skin version, Keytruda Qlex, has its own patents and sold **$830 million** in the third quarter.

**The price:** 17.2 times forward earnings, exactly the drugmaker median, for five-year earnings growth well above it.

**What would change our mind:** more trials like Summit's, whose drug beat Keytruda in lung cancer on 30 November ([our story](/news/2026-11-30/summits-lung-cancer-drug-beats-mercks-mrk-keytruda-in-a-global-trial/)), would shrink the Keytruda franchise before 2028.

### 2. Zimmer Biomet ($ZBH)
**Gross margin: 69.7%, 12 months to September 2026.** A leading maker of artificial hips and knees.

1. **Its operating margin rose 12.0 points over five years** to 13.6%, in the top tenth of 18 device makers for improvement, though still below the 18.7% median. That gap is the opportunity.
2. **Cash backs it up.** Free cash flow was 19.2% of sales over the past year against a 16.7% median, and shares outstanding fell 5.7% in two years. Third-quarter adjusted EPS was **$1.90**, flat, and Zimmer raised its 2026 sales growth range and narrowed adjusted EPS to $8.50 to $8.60, its release and MD+DI showed.
3. **Knees are the soft spot.** Knee sales fell 2.6% in constant currency in the quarter while hips, sports medicine and technology grew, the release and 24/7 Wall St. showed.

**The price:** 12.4 times forward earnings against a 17.8 median for its peers, the cheapest tenth of the group.

**What would change our mind:** Wolfe Research cut the stock to Underperform this week, MarketBeat and TradingView reported. Net debt is 6.1 years of operating profit; another quarter of falling knee sales would make that harder to carry.

### 3. Zoetis ($ZTS)
**Gross margin: 71.6%, 12 months to September 2026.** The biggest maker of medicines and vaccines for pets and farm animals.

1. **Returns are exceptional.** Return on equity is 75.9%, the highest among 14 drugmakers in our data, partly because buybacks have cut the share count **9.2% in two years**, the most in the group.
2. **The cash is intact even as sales shrink.** Free cash flow was 23.5% of sales over the past year, above the 21.9% median. But revenue fell 1% in the third quarter and US pet medicine sales fell 8% on cheaper rivals in dermatology ([our recap](/news/2026-11-06/zoetis-zts-beats-q3-estimates-but-sinks-8-on-a-cautious-2027-view/)).
3. **The first sign of a floor.** At the Piper Sandler health care conference on 1 December, management said share losses for Apoquel, its anti-itch drug, had eased, according to Investing.com and Quartr's transcript summary.

**The price:** 13.7 times trailing earnings against a 21.6 median for its own past two years, and 13.1 times forward against a 17.2 peer median.

**What would change our mind:** a 2027 forecast with its fourth-quarter results early next year that has pet medicines still shrinking. The stock is down 35.2% this year, and $1,000 invested five years ago is worth $365, so this is a bet on the price, not the trend.

## 1 stock we'd skip

### MongoDB ($MDB)
**Gross margin: 72.9%, 12 months to October 2026.** Database software, sold mostly as Atlas, its cloud service.

1. **The margin stops at the gross line.** Its operating margin was 1.3% over the past year against a 9.7% software median, and its gross margin is below the 76.8% median of 32 software companies.
2. **Shareholders pay for growth.** Diluted shares rose 11.3% in two years, in the bottom fifth of its peers, and free cash flow of 19.7% of sales over two years is in the bottom fifth too.
3. **Growth is slowing.** Revenue grew 24% in the quarter to October, but the forecast implies about 17.5% next quarter, and new customers roughly halved from the quarter before.

**The price:** 34 times forward earnings against a 22.9 software median, even after falling 38.0% this year.

**What could go wrong:** for our skip, a fourth quarter that beats the top of its range again, as the third did, with customer additions back near 2,900.

```chart
{"kind": "compare", "tickers": ["MRK", "ZBH", "ZTS", "MDB"], "range": "1y", "end": "2026-12-04",
 "title": "Merck and Zimmer rose this year while Zoetis and MongoDB fell by a third",
 "subtitle": "Share price, % change over one year"}
```

We'll revisit these four after their next results, from late January to early March.
