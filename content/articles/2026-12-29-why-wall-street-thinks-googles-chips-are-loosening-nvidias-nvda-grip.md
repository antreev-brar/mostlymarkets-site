+++
title = "Why Wall Street Thinks Google's Chips Are Loosening Nvidia's (NVDA) Grip"
dek = "Forecasts have Google's TPUs at 8 million units in 2027 against Nvidia's 9.9 million, and Meta is renting Google chips. But Nvidia's gross margin has held near 75% for four quarters."
type = "narrative"
published = 2026-12-29T15:20:00-05:00
author = "dev-malhotra"
tickers = ["NVDA", "GOOGL", "AVGO", "META", "AMD", "TSM"]
themes = ["nvidia-leadership", "ai-capex"]
event = "narrative-2026-12-29"
moves = [
  { ticker = "NVDA", price = 139.56, change_pct = -1.61, session = "regular", asof = 2026-12-29T14:15:00-05:00 },
  { ticker = "GOOGL", price = 285.12, change_pct = -1.74, session = "regular", asof = 2026-12-29T14:15:00-05:00 },
]
cover_brief = "A busy maximalist cartoon of a crowded old harbour tug-of-war, packed edge to edge with grey-haired dock workers and middle-aged buyers in suits: in the centre a giant plain green rope, half the frame high, is wound around a huge plain black graphics card the size of a lorry that is sliding across the wet cobbles toward a rival team of cheering engineers, with one big flat white board fixed straight across the front of the card, facing the viewer, in plain block capitals reading 'NVIDIA', while directly above the card hangs one big flat yellow banner a third of the frame wide in plain block capitals reading 'GRIP SLIPPING', while a bearded foreman on the losing side digs in his heels, a balding buyer with a clipboard haggles at a table, a crane lowers crates of plain blue chips onto a ship, a forklift carries a stack of plain server racks, a grey-haired lawyer waves a thick folder, gulls circle a lighthouse, and a dog chases a dropped glove, with no other signs or writing anywhere"
cover_alt = "A cartoon of a tug-of-war over a giant NVIDIA graphics card sliding toward rival engineers under a GRIP SLIPPING banner"
cover_text = ["NVIDIA", "GRIP SLIPPING"]
sources = [
  "https://www.usnews.com/news/top-news/articles/2026-12-29/nvidias-grip-on-ai-market-loosens-as-huangs-troubles-persist",
  "https://finance.yahoo.com/technology/ai/articles/nvidias-grip-ai-market-loosens-170325560.html",
  "https://www.datacenterdynamics.com/en/news/meta-negotiating-deal-with-blackstone-backed-neocloud-crux-ai-to-lease-375mw-of-tpu-capacity-report/",
  "https://winbuzzer.com/2026/12/03/meta-reportedly-nears-two-deals-to-rent-googles-ai-chips-xcxwbn/",
  "https://www.fool.com/investing/2026/12/21/nvidia-stock-s-biggest-risk-in-2027-its-top-customers-are-building-their-own-ai-chips/",
  "https://chipdispatch.com/articles/jpmorgan-s-8-million-tpu-forecast-puts-nvidia-s-pricing-power-at-risk",
  "https://www.digitimes.com/reports/item.php?id=20261013RS400",
  "https://finance.biggo.com/news/fc88455b-8899-4a8f-b01b-70715901c3b4",
  "https://longbridge.com/en/news/309757724",
  "https://www.techspot.com/news/113307-google-plans-produce-up-15-million-ai-chips.html",
  "https://www.tomshardware.com/tech-industry/artificial-intelligence/google-could-build-more-ai-accelerators-than-nvidia-sells-in-2028-analyst-claims-could-push-the-company-to-use-intel-foundry-to-meet-its-goals",
]
+++

The story investors are now telling about Nvidia ($NVDA) is no longer only about its chief executive. It is that its biggest customers have found a second supplier, and Google's tensor processing units (TPUs, the AI chips Alphabet designs for itself and now rents to others) are the one that matters. Reuters put it in a headline on Tuesday, 29 December: "Nvidia's grip on AI market loosens as Huang's troubles persist."

The peg is Meta ($META). Reuters reported on Tuesday that Meta has agreed to lease most of the 2027 TPU capacity held by Crux AI, a Blackstone-backed venture that rents out Google's chips; Bloomberg had reported on 2 December, as Data Center Dynamics and WinBuzzer relayed, that the talks covered about 375 megawatts, roughly three-quarters of the 500 megawatts Crux plans to bring online next year. Nvidia stock is **down 25.2% this year**, by our prices and quotes, while Broadcom ($AVGO), which helps Google design the TPU, is up 15.0%.

```stat
[{"value": "8 million", "label": "Google TPUs JPMorgan expects in 2027", "note": "Against 9.9 million Nvidia GPUs, per Motley Fool and Chip Dispatch"},
 {"value": "74.8%", "label": "Nvidia's gross margin, quarter to October", "note": "Within 0.2 points of 75% for four quarters (company filings)"},
 {"value": "-25.2%", "label": "Nvidia stock this year", "note": "To $139.56 at 2:15 p.m. ET on 29 December", "tone": "down"}]
```

```highlights
The short version
- **What's happening:** Forecasts now have Google's TPUs at about 8 million units in 2027, close to Nvidia's 9.9 million, and Meta is renting Google chips by the hundreds of megawatts.
- **Why it matters:** Nvidia earns a gross margin near 75% because buyers had no real alternative; a credible second source gives every big buyer a lever on price.
- **Our read:** Partly supported. The unit shift is in the forecasts, but Nvidia's margins and revenue show no sign of it yet, and at under 10 times forward earnings the stock already prices a lot of erosion.
```

## The story in one sentence

> "Growing competition and Huang's personal controversies are testing that advantage, potentially giving customers greater bargaining power even as demand for Nvidia's products remains strong." (Reuters, 29 December)

The chain runs like this. If Google can make TPUs in Nvidia-like volumes and rent them outside its own data centres, then Meta, Amazon and the AI labs can split orders between suppliers, which means Nvidia has to choose between price and share for the first time since the AI build-out began. Google, Broadcom and Taiwan Semiconductor ($TSM), which makes both companies' chips, gain either way.

## The evidence for it

### 1. Forecasts put Google's chip volume close to Nvidia's in 2027

JPMorgan expects Alphabet to ship about 8 million TPUs in 2027 against roughly 9.9 million Nvidia GPUs, according to the Motley Fool and Chip Dispatch, which cited the bank's estimates in December.

### 2. Custom chips are forecast to outship GPUs for the first time

DIGITIMES Research forecasts that custom chips (ASICs, built for one customer's workloads) will make up 60.7% of high-end cloud AI accelerator shipments in 2027, with Nvidia's unit share falling from **48.8% this year to 33.1%**. Mizuho expects the custom-chip share of shipments to rise from about 41% in 2026 to 54% in 2027, Longbridge reported.

### 3. The biggest buyers are signing up for the alternative

Meta's Crux lease would be the first time a top Nvidia customer committed a year of forward capacity to a rival's silicon at this scale, as Chip Dispatch noted. Google is also selling TPUs beyond its own data centres, Reuters reported on Tuesday.

```chart
{"kind": "bars", "labels": ["Q2 FY26", "Q3 FY26", "Q4 FY26", "Q1 FY27", "Q2 FY27", "Q3 FY27"], "values": [72.4, 73.4, 75.0, 74.9, 75.0, 74.8], "unit": "%", "highlight": -1,
 "title": "Nvidia's pricing power hasn't cracked yet", "subtitle": "Gross margin by fiscal quarter, %", "source": "Nvidia 10-Q and 10-K filings via SEC"}
```

| Signal | Latest | A year ago | Source and date |
|---|---|---|---|
| Nvidia gross margin | 74.8% (quarter to 25 October 2026) | 73.4% | Company filings |
| Nvidia revenue, latest quarter | $115.8 billion, up 103% | $57.0 billion | Company filings |
| Custom-chip share of AI accelerator units | 60.7% forecast for 2027 | Nvidia 48.8% of units in 2026 | DIGITIMES Research, October 2026 |
| Google TPUs vs Nvidia GPUs, 2027 | 8 million vs 9.9 million (forecast) | n/a | JPMorgan, December 2026 |
| Nvidia forward P/E | 9.7x | Chipmaker median 18.4x | Our data, 29 December |

## The case against it

The doubters' case rests on Nvidia's own numbers, and on what the forecasts measure. Reuters itself noted that demand for Nvidia's products remains strong. Three counter-points, strongest first:

1. **No sign in the margins.** If customers had real leverage, it would show first in price. Nvidia's gross margin has sat between 74.8% and 75.0% for four straight quarters, by its filings, while revenue doubled year on year to $115.8 billion in the quarter to October.
2. **Units are not dollars.** A TPU and an Nvidia rack-scale system are not the same unit of sale, and Nvidia's systems carry far higher prices, so a unit share of a third can still mean most of the industry's revenue. None of the forecasts above is a revenue share.
3. **The market hasn't paid for the winner.** If Google were taking Nvidia's place, Alphabet ($GOOGL) stock would show it; it is **down 8.9% this year**, by our data, and fell 1.7% on Tuesday after disclosing a [hack of two Gemini models](/news/2026-12-29/alphabet-googl-says-a-hacker-copied-code-from-two-gemini-models/).

The first is the strongest. Forecasts of 2027 volumes have been revised often; margins are reported every quarter.

## What would change minds

- **Nvidia's fourth-quarter report, due in late February.** A gross margin below the 74.8% to 75.0% range it has held for four quarters would be the first hard evidence that buyers are using their new lever.
- **Meta's and Alphabet's fourth-quarter reports in late January or early February.** A signed Crux lease, or Alphabet saying how many TPUs it sells to outside customers, would turn the forecasts into contracts.
- **Google's supply.** Analysts at Fubon have questioned whether TSMC alone can make the TPU volumes Google plans, Tom's Hardware reported; a confirmed second foundry or a 2027 capacity figure would settle it.

## The stocks exposed

| Company | How it's exposed | Stock this year |
|---|---|---|
| Nvidia ($NVDA) | Most exposed if the story holds: price and share | -25.2% |
| Alphabet ($GOOGL) | Gains if it sells TPUs at scale outside Google | -8.9% |
| Broadcom ($AVGO) | Designs the TPU with Google; gains on volume | +15.0% |
| Meta ($META) | A buyer with a second source and more bargaining power | +9.4% |
| AMD ($AMD) | The other GPU supplier; competes for the same buyers | +122.3% |
| Taiwan Semiconductor ($TSM) | Makes chips for both sides | +12.8% |

```chart
{"kind": "hbars", "labels": ["AMD", "Broadcom", "TSMC", "Meta", "Alphabet", "Nvidia"], "values": [122.3, 15.0, 12.8, 9.4, -8.9, -25.2], "unit": "%",
 "title": "Nvidia is this group's worst stock of 2026", "subtitle": "Change since 31 December 2025 close, to 2:15 p.m. ET on 29 December, %", "source": "Mostly Markets prices and quotes"}
```

## Our read

**Partly supported.** The shift in units is real in every forecast we found, and Meta's lease shows buyers acting on it. The weakest link is that none of it has touched Nvidia's reported price yet: a 75% gross margin and doubling revenue are not what a supplier losing its grip looks like. At 9.7 times forward earnings, half the chipmaker median, the stock already prices in much of the story ([our breakdown](/news/2026-12-06/nvidia-nvda-trades-at-9-6-times-earnings-after-a-month-of-scandal-is-the-business-broken/), and the [Broadcom debate](/news/2026-12-25/bulls-vs-bears-on-broadcom-avgo-after-burrys-bet-heir-to-nvidia-or-fully-priced/)). The number we'll watch is Nvidia's gross margin in late February.
