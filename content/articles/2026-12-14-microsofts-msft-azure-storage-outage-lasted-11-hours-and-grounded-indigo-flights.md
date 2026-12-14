+++
title = "Microsoft's (MSFT) Azure Storage Outage Lasted 11 Hours and Grounded IndiGo Flights"
dek = "A software fault took down Azure storage for about 11 hours on Sunday, Microsoft said, with no sign of a cyberattack. India's IndiGo cancelled more than 260 flights."
type = "brief"
published = 2026-12-14T06:41:00-05:00
author = "dev-malhotra"
tickers = ["MSFT"]
event = "news-MSFT-2026-12-14-microsoft-on-azure-storage-issue-says-in"
themes = ["software-ai"]
moves = [
  { ticker = "MSFT", price = 439.0, change_pct = -0.21, session = "pre-market", asof = 2026-12-14T06:14:00-05:00 },
]
sources = [
  "https://www.geekwire.com/2026/microsoft-restores-azure-storage-after-outage-disrupts-flights-school-software-and-business-apps/",
  "https://finance.yahoo.com/technology/articles/microsoft-fixes-azure-outage-disrupted-091321997.html",
  "https://www.tribuneindia.com/news/india/chaos-at-airports-as-microsoft-outage-grounds-over-280-flights-641364",
  "https://coincentral.com/microsoft-restores-azure-after-weekend-outage-hits-airline-check-in-systems/",
  "https://internationalfinance.com/technology/meta-outage-hits-instagram-facebook-whatsapp-as-microsoft-azure-reports-disruptions/",
  "https://www.nacionale.com/en/articles/what-caused-meta-outage-azure-hack-whatsapp-instagram-december-14",
]
cover_brief = "A busy maximalist cartoon of a crowded old airport check-in hall on a winter night, packed edge to edge with stranded grey-haired travellers on suitcases and frustrated middle-aged airline staff: in the centre a giant grey storage cabinet the size of a wardrobe has toppled onto the check-in desks with its doors hanging open and plain blank discs rolling out across the floor, with a big flat white board fixed straight across its front, facing the viewer, reading in plain black block capitals 'AZURE', while directly above it hangs a big flat red departures board reading in plain white block capitals '11 HOURS', while a bald technician in overalls crawls inside the cabinet with a torch, a grey-haired pilot naps on a luggage trolley, a woman in a blazer writes boarding passes by hand, a bearded security guard shrugs beside an empty scanner, a cleaner sweeps up rolling discs, a middle-aged teacher stares at a blank laptop, a queue snakes past a closed coffee stand, a plain unbadged plane waits outside the window, a news crew films from the balcony and a pigeon sleeps on a suitcase"
cover_alt = "A cartoon of a toppled AZURE storage cabinet in an airport check-in hall under an 11 HOURS departures board"
cover_text = ["AZURE", "11 HOURS"]
+++

Microsoft ($MSFT) said a fault in its Host Agent software, which runs the servers behind Azure Storage, knocked out parts of its cloud for about **11 hours** on Sunday, from about 12:20 p.m. to 11:30 p.m. ET, GeekWire and Yahoo Finance reported. It found signs of memory corruption, no evidence of a cyberattack, and said customer data was not at risk of being lost. Microsoft shares were down 0.2% before the bell at 6:14 a.m. ET.

```stat
[{"value": "260+", "label": "IndiGo flights cancelled on Monday", "note": "As check-in systems on Azure failed", "tone": "down"},
 {"ticker": "MSFT", "metric": "ytd", "date": "2026-12-11", "label": "Microsoft this year", "note": "20.9% below its 4 November high"}]
```

The outage spread from storage to virtual machines and databases, and India's IndiGo cancelled more than 260 Monday flights, the Tribune and GeekWire reported. Meta's apps also went down on Sunday, but neither company has linked the two outages.

For businesses choosing a cloud, uptime is a buying criterion, and the outage came six days after the EU [named Azure and Amazon's AWS its first cloud gatekeepers](/news/2026-12-08/eu-names-amazons-aws-and-microsofts-azure-its-first-cloud-gatekeepers/). Microsoft has not yet published a full root-cause report or said whether customers will get service credits.
