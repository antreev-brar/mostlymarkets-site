+++
title = "The S&P 500 Ended a Wild Week 0.42 Point Lower as Money Left AI for Security Stocks"
dek = "The S&P 500 closed Friday at 7,297.07, a hair below last Friday, while security stocks rose 20% to 30% and bitcoin lost a quarter. The week in eight charts."
type = "daily"
edition = "weekend"
published = 2026-12-05T06:37:34-05:00
author = "nora-whitfield"
tickers = ["NVDA", "ORCL", "PANW", "NET", "MSTR", "BE", "MSFT", "CRWV"]
event = "daily-2026-12-05"
themes = ["ai-capex", "quantum-encryption", "nvidia-leadership", "fed-rates"]
logos = ["NVDA", "PANW", "@crypto"]
moves = [
  { ticker = "NVDA", price = 138.81, change_pct = -7.81, session = "close", asof = 2026-12-04T16:00:00-05:00 },
  { ticker = "PANW", price = 466.61, change_pct = 27.22, session = "close", asof = 2026-12-04T16:00:00-05:00 },
  { ticker = "MSTR", price = 64.4, change_pct = -21.1, session = "close", asof = 2026-12-04T16:00:00-05:00 },
]
cover_brief = "A busy maximalist cartoon of a crowded snowy city-park playground on a winter morning, packed edge to edge with grey-haired traders in overcoats: in the exact centre a giant old wooden seesaw balances perfectly level, and standing upright on the middle of the seesaw plank, facing the viewer, is a huge flat white wooden billboard a third of the frame wide reading in plain thick black block capitals 'S&P 500', while high above it, stretched between two tall poles at the top centre of the frame, hangs a huge flat yellow cloth banner reading in plain thick black block capitals 'FLAT WEEK', while on the left end of the seesaw a heap of shiny steel padlocks piles up as bearded locksmiths cheer, on the right end a plain grey computer chip tips over and gold coins roll off into a snowdrift as a middle-aged crypto trader dives after them, a grey-haired engineer wheels a plain fuel-cell cabinet past the swings, a balding accountant in a suit holds a blank form, a grey-haired economist pins a blank calendar to a lamppost, a bond trader climbs the slide, a news crew films from a plain unbadged van roof and a pigeon steals a coin; every other surface is blank and unmarked"
cover_alt = "A cartoon of a level seesaw carrying an S&P 500 billboard under a FLAT WEEK banner, padlocks on one end and coins rolling off"
cover_text = ["S&P 500", "FLAT WEEK"]
sources = [
  "https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html",
  "https://www.investing.com/news/stock-market-news/why-is-coreweave-stock-sliding-today-93CH-5066809",
  "https://cointelegraph.com/news/crypto-stocks-plunge-cybersecurity-shares-rally-ai-security-fears",
  "https://www.coindesk.com/markets/2026/12/03/live-updates-bitcoin-nosedives-below-usd53-000-as-quantum-fears-grip-crypto",
  "https://www.bls.gov/schedule/news_release/cpi.htm",
  "https://www.bls.gov/schedule/2026/12_sched_list.htm",
]
+++

A week ago one piece of news lifted everything. This week the news pulled the market in two directions, and the two cancelled out almost exactly: the S&P 500 closed Friday at 7,297.07, **0.42 point below** where it ended the week before. Inside that flat line, security stocks had their best week in years after the National Security Agency urged a faster switch to quantum-proof encryption, and the same warning helped send bitcoin down a quarter.

Then Friday took the AI trade apart. Nvidia ($NVDA) sank 7.8% on a report that it would delay its quarterly filing, and after the close it [told the SEC it had found material weaknesses](/news/2026-12-04/nvidia-nvda-delays-its-10-q-and-says-it-found-material-weaknesses-in-its-controls/) in its controls. A Wall Street Journal report that OpenAI's revenue had stalled sent the companies that sell it computing power down as much as 12%, and employers cut 6,000 jobs in November four days before the Fed decides on rates.

## The week in eight charts

### The S&P 500 ended the week where it started

```stat
[{"value": "-0.01%", "label": "S&P 500 this week", "note": "7,297.49 to 7,297.07, after a 1.5% fall on Friday", "tone": "down"},
 {"value": "+0.24%", "label": "Nasdaq Composite this week", "note": "To 24,186.78, after a 2.4% fall on Friday", "tone": "up"},
 {"value": "325 of 578", "label": "Stocks we track that rose", "note": "27 November close to 4 December close", "tone": "up"}]
```

The Nasdaq was up for the week until Friday, when it **fell 2.37%** and gave back nearly all of the gain ([Friday's wrap](/news/2026-12-04/stock-market-today-ai-stocks-sink-the-nasdaq-2-4-while-most-stocks-rise/)). The breadth was still positive: 325 of the 578 stocks in our price files rose, against 560 the week before. The VIX, Wall Street's fear gauge, fell 9% for the week to 21.67.

### Security stocks had their best week in years

```chart
{"kind": "moves", "tickers": ["NET", "FTNT", "PANW", "ZS", "CRWD", "FFIV", "AKAM", "IONQ"], "from": "2026-11-27", "to": "2026-12-04", "names": true,
 "title": "Eight security and quantum stocks rose 20% or more",
 "subtitle": "Share price change, 27 November close to 4 December close, %"}
```

Palo Alto Networks ($PANW) **rose 27.2%** and CrowdStrike ($CRWD) 23.1%, both their best weeks in our prices, which go back to October 2021. The rally started on Monday as Cloudflare ($NET) and other security stocks [jumped on encryption worries](/news/2026-11-30/anthropic-plans-to-disclose-a-flaw-in-post-quantum-encryption-as-cloudflare-net-and-cyber-stocks-jump/), and it accelerated on Thursday after the NSA and eight tech companies [urged a faster switch](/news/2026-12-03/nsa-and-eight-tech-companies-urge-a-faster-switch-to-quantum-proof-encryption/) to quantum-resistant encryption. Our [narrative](/news/2026-12-03/wall-street-is-betting-ai-will-force-an-encryption-overhaul-what-the-evidence-says/) tests how much spending the warning really forces.

### Bitcoin lost a quarter of its value in a week

```stat
[{"value": "-25.3%", "label": "Bitcoin this week", "note": "To $44,183 at 6 a.m. ET Saturday, from $59,184", "tone": "down"},
 {"ticker": "MSTR", "metric": "week", "date": "2026-12-04", "label": "Strategy this week", "note": "Bitcoin's biggest corporate holder"},
 {"ticker": "COIN", "metric": "week", "date": "2026-12-04", "label": "Coinbase this week", "note": "The biggest US crypto exchange"}]
```

Bitcoin's transactions are signed with the kind of encryption the NSA wants retired sooner, which is why a memo on network security hit it hardest: it fell 11% on Thursday alone, CoinDesk and Cointelegraph reported. It went [below $50,000](/news/2026-12-04/bitcoin-falls-below-50000-for-the-first-time-since-2024-and-strategy-sinks-8/) on Friday for the first time since August 2024 and **kept falling overnight** to $44,183 by our data, another 8.5%. Strategy ($MSTR) fell 21.1% for the week.

### Nvidia's whole weekly loss came on Friday

```chart
{"kind": "price", "ticker": "NVDA", "range": "1m", "end": "2026-12-04", "mark": "last",
 "notes": [{"date": "2026-12-01", "label": "Huang's House interview"}, {"date": "2026-12-04", "label": "10-Q delay report"}],
 "title": "Nvidia held up through Huang's testimony, then sank",
 "subtitle": "Nvidia, daily close, $"}
```

Nvidia rose on Tuesday as Jensen Huang [told House lawmakers](/news/2026-12-01/huang-tells-house-panels-nvidia-nvda-sold-no-restricted-chips-it-thought-would-reach-china/) it had sold no restricted chips it believed would reach China, and was still up for the week on Thursday. Friday's **7.8% fall** to $138.81 left it down 7.8% on the week and 42.0% below its October closing high. The 10-Q itself, now due within five calendar days, will show whether the control problems reach the accounts.

### OpenAI's stall hit Oracle hardest

```chart
{"kind": "moves", "tickers": ["ORCL", "MSFT", "NVDA", "ARM", "AVGO", "AMD", "CRWV", "NBIS"], "from": "2026-11-27", "to": "2026-12-04", "names": true,
 "title": "Oracle and Microsoft fell more than Nvidia this week",
 "subtitle": "Share price change, 27 November close to 4 December close, %"}
```

The Journal reported that OpenAI ended November with about $50 billion of annualized revenue, flat for two months and nearly 20% below its target, CNBC and Investing.com relayed, and Oracle ($ORCL) **fell 9.0%** for the week to a 52-week closing low of $97.52. Microsoft ($MSFT) fell 8.7%, its worst week in our prices. CoreWeave ($CRWV) dropped 12.2% on Friday but still ended the week up 8.6%, after it [started selling a Meta-backed loan](/news/2026-11-30/coreweave-crwv-shares-jump-after-it-starts-selling-a-4-3-billion-meta-backed-loan/) on Monday.

### Bloom Energy was the week's best stock

```chart
{"kind": "price", "ticker": "BE", "range": "3m", "end": "2026-12-04", "mark": "last",
 "notes": [{"date": "2026-11-30", "label": "SpaceX fuel-cell filing"}],
 "title": "Bloom Energy rose 32% in a week on a SpaceX filing",
 "subtitle": "Bloom Energy, daily close, $"}
```

Bloom Energy ($BE) **rose 32.2%**, the most of the 578 stocks we track, after Bloomberg reported that SpaceX plans about [4.3 gigawatts of its fuel cells](/news/2026-11-30/spacex-plans-4-3-gigawatts-of-bloom-energy-be-fuel-cells-for-a-texas-data-center/) for a Texas data center, on the same day UBS called the stock's slide an entry point. Power was the one AI trade that held: our [narrative](/news/2026-12-02/wall-street-is-betting-power-leads-the-ai-rebound-congress-just-cleared-the-way/) lays out why Wall Street thinks it leads the rebound.

### Software beat estimates and still sank

```chart
{"kind": "moves", "tickers": ["AI", "MDB", "PATH", "CRDO", "CRM", "NTAP", "VEEV", "SNOW", "MRVL"], "from": "2026-11-27", "to": "2026-12-04", "names": true,
 "title": "Six of these nine reporters fell in their earnings week",
 "subtitle": "Share price change, 27 November close to 4 December close, %"}
```

C3.ai ($AI) **fell 34.2%** after it [withdrew its forecast](/news/2026-12-02/c3-ai-ai-withdraws-its-full-year-forecast-as-revenue-falls-29/), and MongoDB ($MDB) 18.8% though it [beat estimates](/news/2026-12-01/mongodb-mdb-beats-q3-estimates-but-its-forecast-implies-slower-growth/). Salesforce ($CRM) fell 9.1% on a [weak fourth-quarter forecast](/news/2026-12-02/salesforce-crm-beats-q3-estimates-but-a-weak-q4-forecast-sinks-shares-11/), while Snowflake ($SNOW) rose 6.1% as [product revenue growth sped up](/news/2026-12-02/snowflake-snow-jumps-8-as-product-revenue-growth-speeds-up-to-45/) to 45%. The bar was the guidance, not the quarter.

### Payrolls fell, but the 10-year yield still rose this week

```stat
[{"value": "-6,000", "label": "US payrolls, November", "note": "Against a forecast gain of about 90,000", "tone": "down"},
 {"value": "5.02%", "label": "10-year Treasury yield", "note": "Up 0.08 point on the week, down 0.06 on Friday", "tone": "up"},
 {"value": "+4.7%", "label": "Gold this week", "note": "To $3,820.10 an ounce", "tone": "up"}]
```

Employers [cut 6,000 jobs](/news/2026-12-04/employers-cut-6000-jobs-in-november-missing-forecasts-days-before-a-fed-decision/) in November and earlier months were revised down by 78,000, yet the 10-year yield ended the week higher after [topping 5% on Tuesday](/news/2026-12-01/stock-market-today-chip-stocks-lift-the-nasdaq-as-the-10-year-yield-tops-5/). We think the payrolls miss changes the Fed's second move, not its first: core inflation of 3.3% still argues for a hike on Wednesday, but a shrinking job count makes January's [harder to justify](/news/2026-12-04/the-debate-over-fed-hikes-waller-says-keep-going-slok-says-its-no-longer-obvious/).

## What's next

All times ET.

- **By about Wednesday, 9 December:** Nvidia's delayed 10-Q, the first filing to describe the probes.
- **Tuesday, 8 December:** AutoZone ($AZO) before the open; Synopsys ($SNPS) and Lululemon ($LULU) after the close.
- **Wednesday, 9 December, 2 p.m.:** the Fed's rate decision and new projections. Broadcom ($AVGO) and Adobe ($ADBE) report after the close.
- **Thursday, 10 December, 8:30 a.m.:** November consumer prices. Costco ($COST) reports after the close.
- **Monday, 14 December:** Oracle's results, the first company numbers since the OpenAI report.

## The numbers

| Market | Friday close | Change on Friday | Change on the week |
|---|---|---|---|
| S&P 500 | 7,297.07 | -1.47% | -0.01% |
| Nasdaq Composite | 24,186.78 | -2.37% | +0.24% |
| Dow Jones Industrial Average | 50,760.79 | -0.77% | -0.03% |
| Russell 2000 | 2,772.91 | -0.21% | +0.82% |
| VIX | 21.67 | +17.39% | -8.99% |
| 10-year Treasury yield | 5.02% | -0.06 point | +0.08 point |
| 2-year Treasury yield | 4.81% | -0.06 point | +0.10 point |
| WTI crude oil | $83.07 | -1.53% | -0.31% |
| Gold | $3,820.10 | +1.30% | +4.66% |
| Bitcoin (6 a.m. ET Saturday) | $44,183 | -8.49% | -25.35% |
