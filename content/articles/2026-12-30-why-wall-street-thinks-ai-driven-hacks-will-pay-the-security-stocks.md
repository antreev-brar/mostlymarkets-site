+++
title = "Why Wall Street Thinks AI-Driven Hacks Will Pay the Security Stocks"
dek = "Four states declared cyber emergencies in December and Google lost Gemini code over Christmas. Six security stocks added about $55 billion on Wednesday. The open question: will breaches become orders?"
type = "narrative"
published = 2026-12-30T12:30:00-05:00
author = "dev-malhotra"
tickers = ["PANW", "CRWD", "NET", "FTNT", "ZS", "RBRK", "GOOGL"]
themes = ["cybersecurity", "quantum-encryption"]
event = "narrative-2026-12-30"
moves = [
  { ticker = "PANW", price = 530.76, change_pct = 4.54, session = "regular", asof = 2026-12-30T12:00:00-05:00 },
  { ticker = "CRWD", price = 276.74, change_pct = 5.17, session = "regular", asof = 2026-12-30T12:00:00-05:00 },
  { ticker = "NET", price = 423.74, change_pct = 6.59, session = "regular", asof = 2026-12-30T12:00:00-05:00 },
]
cover_brief = "A busy maximalist cartoon of a crowded old fire station on a snowy night, packed edge to edge with grey-haired firefighters and middle-aged office workers in suits: in the centre a giant plain red fire engine, half the frame high, roars out of the open station doors with its siren lights flashing and hoses flying loose, with one big flat white board fixed straight across its front bumper, facing the viewer, in plain block capitals reading 'SECURITY', while directly above it hangs one big flat yellow banner a third of the frame wide in plain block capitals reading 'FOUR STATES', while a balding fire chief rings a brass bell, bearded clerks in suits run alongside waving order forms, a grey-haired accountant counts plain coins at a desk by the door, a plain unbadged laptop smokes on a filing cabinet, a vault door stands open in the background, a middle-aged guard blows a whistle, a dog in a helmet barks, a snowplough clears the street, traders cheer from a balcony and a pigeon rides the ladder, with no other signs or writing anywhere"
cover_alt = "A cartoon of a SECURITY fire engine roaring out of a station under a FOUR STATES banner"
cover_text = ["SECURITY", "FOUR STATES"]
sources = [
  "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/",
  "https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html",
  "https://www.aljazeera.com/economy/2026/12/30/google-says-hackers-stole-code-from-gemini-ai-models",
  "https://www.tradingview.com/news/stocktwits:62ecd33fe094b:0-bill-ackman-flags-massive-global-cyber-security-problem-as-palantir-security-chief-posts-tips-after-google-gemini-ai-hack-crwd-panw-okta-inch-higher/",
  "https://www.tipranks.com/news/bill-ackman-warns-of-massive-cybersecurity-threat-as-crwd-panw-and-okta-stocks-rise",
  "https://marylandmatters.org/2026/12/11/moore-declares-state-of-emergency-following-ai-attack-on-unemployment-insurance-site/",
  "https://www.wbtv.com/2026/12/11/maryland-becomes-first-state-declare-emergency-over-cyberattacks-targeting-government-agencies/",
  "https://cybernews.com/security/cyberattack-state-emergency/",
  "https://en.sedaily.com/world/2026/12/30/four-us-states-declare-emergencies-over-ai-linked",
  "https://cowboystatedaily.com/2026/12/28/wyoming-declares-state-of-emergency-over-cyberattacks-puts-national-guard-on-call/",
  "https://securityboulevard.com/2026/12/wyoming-declares-state-of-emergency-after-series-of-ai-driven-cyberattacks/",
  "https://bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals",
  "https://techradar.com/pro/security/coinbase-confirms-attackers-hacked-its-systems-on-christmas-day",
  "https://finance.yahoo.com/markets/stocks/articles/zscaler-soars-6-palo-alto-152745955.html",
  "https://seekingalpha.com/news/4687422-cybersecurity-stocks-rise-after-google-ai-code-breach",
  "https://www.benzinga.com/markets/equities/26/12/63981236/michael-burry-shorts-palo-alto-crowdstrike-bitcoin-rat-poison-post-quantum",
  "https://finance.yahoo.com/markets/stocks/articles/michael-burry-calls-bitcoin-rat-014654048.html",
]
+++

The story investors are telling this week is simple: AI has made hacking cheaper and faster, the attacks have stopped being hypothetical, and the companies that sell protection will collect the bill. Investor Bill Ackman put it most bluntly in a post on X this week, as Stocktwits and TipRanks reported: AI agents, he argued, hand even poorly funded attackers the reach of a nation state.

The news peg came on Tuesday, when Google said an attacker used a flaw involving an employee's credential to copy code from two Gemini 4 models on 24 and 25 December. By noon ET on Wednesday, Palo Alto Networks ($PANW), CrowdStrike ($CRWD), Cloudflare ($NET), Fortinet ($FTNT), Zscaler ($ZS) and Rubrik ($RBRK) had added about **$55 billion** of market value in a day, by our quotes, while the S&P 500 fell 0.6% ([our story on the move](/news/2026-12-30/rubrik-cloudflare-zscaler-and-crowdstrike-shares-jump-what-happened/)).

```stat
[{"value": "4", "label": "US states in a cyber emergency", "note": "Maryland first, on 11 December; Wyoming fourth, on 28 December", "tone": "down"},
 {"value": "+188%", "label": "Palo Alto Networks this year", "note": "To noon ET Wednesday, by our data", "tone": "up"},
 {"value": "179x", "label": "CrowdStrike's forward P/E", "note": "Software median 22.6x, by our data", "tone": "down"}]
```

```highlights
The short version
- **What's happening:** after a month of real attacks, from four state emergencies to Google's Gemini code theft, security stocks are near records; Palo Alto is up 188% this year.
- **Why it matters:** the story has moved from a theoretical encryption threat in early December to breaches with victims, which is a stronger case for budgets.
- **Our read:** partly supported. The attacks are real and growth is speeding up, but no company has yet reported an order from this month's breaches, and the prices already assume plenty.
```

## The story in one sentence

> "To state the obvious, we have a massive global cyber security problem." Bill Ackman, Pershing Square, in a post on X this week, as reported by Stocktwits and TipRanks

If AI tools let small crews attack at the speed and scale of state hackers, then every company and government has to defend more systems, especially the logins and machine credentials that attackers now go after. That means bigger and earlier security budgets in 2027, and the platforms that sell identity, cloud and network protection grow faster for longer.

This is a different story from the one we tested on 3 December, when the trigger was a warning that AI-assisted research could break today's encryption ([that narrative](/news/2026-12-03/wall-street-is-betting-ai-will-force-an-encryption-overhaul-what-the-evidence-says/)). We called that one partly supported because the attack was still theoretical. This month's attacks have names, dates and victims.

## The evidence for it

### 1. Four states declared cyber emergencies in 18 days

Maryland Governor Wes Moore declared a state of emergency on 11 December after attacks his office called AI-driven took the state's unemployment portal offline, Maryland Matters and the AP reported; it was the first state to do so. Missouri and Kansas followed, and Wyoming became the fourth on 28 December, Cybernews and the Seoul Economic Daily reported. Wyoming officials said the attacks on 20 and 25 December were AI-assisted, judging by their speed and sophistication, Cowboy State Daily and Security Boulevard reported.

### 2. Google lost model code through one credential

Google said in a blog post that the intruder reached a standalone testing environment, not customer or training data, and that it found no sign the models were tampered with; it has told the FBI, CNBC and Al Jazeera reported. The route in, an employee's credential, is exactly what identity and cloud-security vendors sell protection for.

### 3. Crypto's biggest US exchange was hit on Christmas Day

Coinbase ($COIN) confirmed that attackers used a deposit-processing bug to take what it called a "small amount" of corporate cash on 25 December; blockchain trackers counted about $80 million of withdrawals, BleepingComputer and TechRadar reported ([our brief](/news/2026-12-25/coinbase-coin-says-a-deposit-bug-let-an-attacker-take-about-80-million-of-its-cash/)). Coinbase said customer funds were not affected.

### 4. Growth at the big platforms sped up before the latest attacks

CrowdStrike's revenue rose **28.3%** in the quarter to October from a year earlier, up from 22.2% a year before, and Cloudflare's rose 39.2% in the quarter to September, up from 30.7%, by our data from their filings. The software median we track grew 20.5%.

```chart
{"kind": "bars", "labels": ["CrowdStrike", "Cloudflare"], "values": [28.3, 39.2], "unit": "%",
 "compare": [22.2, 30.7], "compare_label": "Same quarter a year earlier",
 "title": "Growth at two security platforms sped up this year",
 "subtitle": "Revenue growth from a year earlier, latest reported quarter, %",
 "source": "SEC filings via Mostly Markets data"}
```

| Signal | Latest | A year ago | Source and date |
|---|---|---|---|
| US states in a declared cyber emergency | 4 | None until Maryland on 11 December | State orders, AP, Cybernews, 30 December |
| CrowdStrike revenue growth | 28.3% (quarter to October 2026) | 22.2% | SEC filings |
| Cloudflare revenue growth | 39.2% (quarter to September 2026) | 30.7% | SEC filings |
| Palo Alto Networks share price this year | +188% | n/a | Our data, noon ET 30 December |
| Orders companies tie to December's attacks | None reported | n/a | Company statements so far |

## The case against it

The doubters argue about price and proof, not about whether attacks are happening. Investor Michael Burry has said he is short Palo Alto and CrowdStrike on valuation, Benzinga and Yahoo Finance reported this month, and Bernstein argued that the encryption scare would bring vendors little extra revenue ([our bulls-vs-bears](/news/2026-12-05/bulls-vs-bears-on-security-stocks-will-the-encryption-scare-turn-into-sales/)).

1. **The prices already assume years of fast growth.** CrowdStrike trades at 179 times expected earnings and Cloudflare at 229, against a software median of 22.6, by our data. A breach that adds a few points of growth does not close a gap that wide.
2. **Most of the group still loses money on an operating basis.** Over the last 12 months CrowdStrike's operating margin was minus 1.2%, Zscaler's minus 3.7% and Cloudflare's minus 14.1%, by our data; the software median is plus 11.1%.
3. **No company has tied an order to December's attacks.** The stocks moved within hours of each headline, before any customer could have signed anything.

The strongest counter-point is the first. The demand story could be entirely right and buyers at today's prices still earn little, which is Burry's argument.

## What would change minds

- **Palo Alto's and CrowdStrike's next reports**, for quarters ending 31 January: guidance that lifts 2027 growth above this year's pace would be the first proof that breaches are turning into orders; flat guidance would undercut the rally.
- **Google's fuller account of the Gemini breach.** Google has not said whether the attacker also took model weights; if it did, the pressure on every AI lab to spend more on security rises.
- **More emergencies, or none.** A fifth state declaration in January would extend the story; a quiet month would leave the stocks priced for a threat that faded.

## The stocks exposed

| Company | How it's exposed | Stock this year |
|---|---|---|
| Palo Alto Networks ($PANW) | Most exposed if the story holds: firewalls, cloud and identity security across the biggest buyers | +188.1% |
| Fortinet ($FTNT) | Network security; the most profitable of the group (33% operating margin) | +174.4% |
| CrowdStrike ($CRWD) | Most exposed if it breaks: 179 times forward earnings | +136.1% |
| Rubrik ($RBRK) | Backup and recovery after attacks; minus 16% operating margin | +116.0% |
| Cloudflare ($NET) | Network and web security; 229 times forward earnings | +114.9% |
| Zscaler ($ZS) | Moves with CrowdStrike under its pending takeover | +37.5% |

```chart
{"kind": "hbars", "labels": ["Palo Alto Networks", "Fortinet", "CrowdStrike", "Rubrik", "Cloudflare", "Zscaler", "Alphabet", "Nvidia"],
 "values": [188.1, 174.4, 136.1, 116.0, 114.9, 37.5, -10.0, -26.5], "unit": "%",
 "title": "Security stocks have beaten the AI names they protect",
 "subtitle": "Change since the 31 December 2025 close, as of 12:00 p.m. ET Wednesday, %",
 "source": "Mostly Markets prices and quotes"}
```

## Our read

**Partly supported.** The attacks are real, dated and getting more frequent, and growth at CrowdStrike and Cloudflare was already speeding up before this month, so the demand half of the story stands on evidence. The weakest link is the step from headline to order: nothing yet shows December's breaches changing a 2027 budget, while the stocks have priced them in within hours. The number we'll watch is the 2027 growth guidance in the reports for quarters ending 31 January.
