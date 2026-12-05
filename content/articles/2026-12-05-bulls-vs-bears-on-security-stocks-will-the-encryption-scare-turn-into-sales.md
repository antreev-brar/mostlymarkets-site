+++
title = "Bulls vs Bears on Security Stocks: Will the Encryption Scare Turn Into Sales?"
dek = "Palo Alto, Cloudflare and Fortinet rose 27% to 29% this week on the NSA's encryption call. TD Cowen sees a multi-year upgrade cycle; Bernstein says most vendors won't see much revenue."
type = "viewpoints"
published = 2026-12-05T12:40:12-05:00
author = "dev-malhotra"
tickers = ["PANW", "NET", "FTNT", "CRWD", "ZS"]
themes = ["quantum-encryption"]
event = "viewpoints-2026-12-05"
moves = [
  { ticker = "PANW", price = 466.61, change_pct = 1.02, session = "close", asof = 2026-12-04T16:00:00-05:00 },
  { ticker = "FTNT", price = 178.25, change_pct = 8.31, session = "close", asof = 2026-12-04T16:00:00-05:00 },
  { ticker = "NET", price = 384.01, change_pct = 2.77, session = "close", asof = 2026-12-04T16:00:00-05:00 },
]
sources = [
  "https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance",
  "https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html",
  "https://finance.yahoo.com/markets/stocks/articles/cloudflare-soars-13-nsa-urges-153536092.html",
  "https://www.benzinga.com/markets/tech/26/12/63820918/this-is-no-longer-a-drill-cloudflare-ceo-rings-the-alarm-bells-over-potential-ai-threat-to-encryption-calls-for-shift-to-post-ai-standards",
  "https://stocktwits.com/news-articles/markets/equity/encryption-migration-points-to-multi-year-security-upgrade-cycle-says-td-cowen-says-net-ftnt-have-strong-product-fit/cN55vjuR9Ag",
  "https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/fortinet-shares-jump-as-nsa-quantum-encryption-push-lifts-cybersecurity-sector/70616781",
  "https://www.kucoin.com/news/flash/ibm-surges-8-7-amid-u-s-post-quantum-cryptography-push",
  "https://www.cnbc.com/2026/12/04/long-cybersecurity-stocks-short-bitcoin-becomes-winning-trade-as-encryption-security-fears-grow.html",
  "https://api.finexus.net/api/news/events/5d0517c8-d6fb-469e-a33a-fe7b7d84ab59/html",
  "https://en.oninvest.com/article/quantum-fears-have-driven-up-cybersecurity-stocks-why-doesn-t-bernstein-believe-in-revenue-growth",
  "https://longbridge.com/en/news/307744673",
  "https://finance.yahoo.com/markets/stocks/articles/palo-alto-networks-crowdstrike-fall-141237729.html",
  "https://stocktwits.com/news-articles/markets/equity/michael-burry-short-panw-today-waiting-better-entry-insiders-share-sales/cN5T7SnR9Yp",
  "https://finance.yahoo.com/markets/stocks/articles/michael-burry-says-short-panw-062233759.html",
  "https://www.techtimes.com/articles/332239/20261205/post-quantum-encryption-ionq-jumps-20-bitcoin-sinks-11-nsa-warns-then-sees-no-immediate-threat.htm",
]
cover_brief = "A busy maximalist cartoon of a crowded muddy county-fair tug-of-war field, packed edge to edge: in the centre a giant shiny steel padlock on a wooden cart is pulled both ways by two long ropes, and fixed straight across the front of the padlock, facing the viewer, is a big flat white signboard reading in plain black block capitals 'PALO ALTO', while directly above it hangs a big flat green banner reading in plain white block capitals 'ENCRYPTION SCARE', while on the left a team of cheering grey-haired analysts in suits heave the rope, on the right a team of frowning bearded middle-aged skeptics in tweed lean back and slip in the mud, a balding referee in a striped shirt blows a whistle, a grey-haired official waves a blank government letter, a crate of plain new firewall boxes is unloaded from a plain unbadged truck, a grey-haired man in a hoodie runs off clutching gold coins, a news crew films from a hay bale and a pigeon sits on the padlock; every other surface is blank and unmarked"
cover_alt = "A cartoon tug-of-war over a giant PALO ALTO padlock under an ENCRYPTION SCARE banner, analysts against skeptics in the mud"
cover_text = ["PALO ALTO", "ENCRYPTION SCARE"]
+++

On Wednesday 2 December, the National Security Agency told the operators of America's most sensitive networks to "immediately accelerate" their move to quantum-resistant encryption, and eight of the biggest technology companies said they "strongly support" it, The Record and CNBC reported. By Friday's close, Palo Alto Networks ($PANW), Fortinet ($FTNT) and Cloudflare ($NET) had each risen 27% to 29% on the week, by our prices. The question now is whether security vendors will actually sell more because of it.

The number at the center is the price investors now pay for that hope. Palo Alto ended Friday at **106.6 times** forward earnings and Cloudflare at 219.6 times, against a median of 22.9 times for the software companies in our data. Bulls say a government deadline makes the spending certain; bears say the upgrade is mostly done, and mostly free.

```stat
[{"ticker": "PANW", "metric": "week", "date": "2026-12-04", "label": "Palo Alto this week", "note": "To $466.61, a 52-week closing high"},
 {"ticker": "FTNT", "metric": "week", "date": "2026-12-04", "label": "Fortinet this week", "note": "Including 8.3% on Friday alone"},
 {"value": "106.6x", "label": "Palo Alto's forward P/E", "note": "Software peers' median: 22.9x, our data", "tone": "down"}]
```

```highlights
The short version
- **What's happening:** Five big security stocks rose 28% to 36% from 25 November to Friday's close on fears that AI-assisted research will break today's encryption sooner than planned.
- **Why it matters:** The rally adds hope to stocks already priced at 47 to 220 times forward earnings; if the orders don't come, the multiples carry the risk.
- **Our read:** The bears have the better evidence on revenue today. The bulls' strongest case is a hardware refresh at firewall makers, and Fortinet's next report is the first test.
```

## The bull case

### Matthew Prince, chief executive, Cloudflare

**The threat is urgent enough that Cloudflare moved up its own deadline.** Prince said this week that "this is no longer a drill," calling for a switch to what he called post-AI standards, Benzinga and Yahoo Finance reported. Cloudflare said it now aims to be fully post-quantum by 2027 rather than 2029. Prince signed the industry statement, so his view is also his company's sales pitch.

### Shaul Eyal, analyst, TD Cowen

**A multi-year upgrade cycle, not a one-quarter spike.** Eyal argued in a note this week that every network and device will need its cryptography replaced, and named Cloudflare and Fortinet as having the "strong product fit," Stocktwits and Ad-hoc News reported. He was careful about timing: the joint statement "is a call to accelerate cryptographic modernization, not a declaration that encryption has been broken," he wrote.

### Gabriela Borges, analyst, Goldman Sachs

**It's a network problem, so firewall makers win.** Borges argued that post-quantum cryptography is mostly about network encryption and key exchange, which favors firewall hardware, and named Palo Alto, Fortinet and Check Point as the "firewall leaders" in her coverage, CNBC and Finexus reported on Thursday. Old firewalls that can't run the new math have to be replaced, and replacement is a sale.

## The bear case

### Peter Weed, analyst, Bernstein

**The upgrade is already built in and won't be billed.** In a note on Friday 4 December, Bernstein's analysts wrote that they "don't believe most cybersecurity vendors will see large benefit" from the quantum worries, Oninvest and Longbridge News reported. Their reason: Palo Alto, Fortinet and Zscaler ($ZS) have already added post-quantum encryption to their products, and customers are unlikely to pay extra for a feature they consider part of the product.

### Michael Burry, investor, author of the Cassandra Unchained newsletter

**Palo Alto's profit and growth are flattered by deals.** Burry wrote on 30 November that he planned to short Palo Alto and CrowdStrike ($CRWD), and on Tuesday that he would short Palo Alto "today," Stocktwits and Yahoo Finance reported. He argued that Palo Alto turned **$96 million** of operating income into $1.06 billion of adjusted profit last quarter by adding back stock pay, deal amortization and deal costs. He also put its organic growth near 18%, against the reported 39%. Our filings data agree on the direction: its operating margin over the last 12 months is 3.9%, against a software median of 9.7%.

## Where they agree

Nobody on either side says encryption is broken today. The agencies themselves said the AI-found weaknesses are not "an immediate and widespread threat," Tech Times and The Record reported, and even Eyal expects a slow cycle. The split is over who gets paid: the bulls see hardware and services sales over years, while the bears see a feature most leaders already ship at no extra charge.

```chart
{"kind": "moves", "tickers": ["PANW", "NET", "FTNT", "CRWD", "ZS"], "from": "2026-11-25", "to": "2026-12-04", "names": true,
 "title": "Security stocks gained 28% to 36% before a single new order",
 "subtitle": "Change from the 25 November close to the 4 December close, %"}
```

## The number that decides it

Product revenue at the firewall makers, the hardware line Borges's case rests on. From **1 January 2027**, new purchases for national security systems must meet the NSA's quantum-resistant suite, so the next quarterly reports, the first of them early next year, are where a refresh would show up in orders and guidance. If product revenue and forecasts don't move, Bernstein's view wins.

| Who | Side | Their key number | Said where, when |
|---|---|---|---|
| Matthew Prince, Cloudflare | Bull | Fully post-quantum by 2027, not 2029 | Public remarks and company statement, this week |
| Shaul Eyal, TD Cowen | Bull | A multi-year cycle | Note, this week |
| Gabriela Borges, Goldman Sachs | Bull | Firewall leaders: PANW, FTNT, Check Point | Note, reported 4 December |
| Peter Weed, Bernstein | Bear | Most vendors see no "large benefit" | Note, 4 December |
| Michael Burry | Bear | $96 million of operating income at Palo Alto | Substack, 30 November and 1 December |

## Our read

The evidence favors the bears on revenue today. The deadline is real, but it was set in 2022 and sat in vendors' plans already, as we noted in [our look at the encryption story](/news/2026-12-03/wall-street-is-betting-ai-will-force-an-encryption-overhaul-what-the-evidence-says/), and nothing in this week's news raised a single forecast. The bulls' best argument is the narrowest one: firewall replacement, where Fortinet earns a 33% operating margin and trades at 47.4 times forward earnings, the least stretched of the five. For Palo Alto at 106.6 times and Cloudflare at 219.6 times, the price already assumes the cycle arrives; the first quarterly reports of 2027 will show whether it has.

For the day the rally started, see [our story on Palo Alto, CrowdStrike and F5](/news/2026-12-03/palo-alto-networks-crowdstrike-and-f5-shares-jump-what-happened/), and for the first big buyers acting on the warning, [Google and Mozilla dropping the P-256 curve](/news/2026-12-05/google-googl-and-mozilla-will-drop-the-p-256-encryption-curve-after-the-nsa-warning/).
