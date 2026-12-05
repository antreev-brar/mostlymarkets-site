+++
title = "Google (GOOGL) and Mozilla Will Drop the P-256 Encryption Curve After the NSA Warning"
dek = "Chrome will show a full-page warning on sites using P-256 certificates after 15 March 2027, Google said, and Mozilla is moving too. More than 60 certificate authorities use the curve."
type = "brief"
published = 2026-12-05T09:42:58-05:00
author = "dev-malhotra"
tickers = ["GOOGL"]
themes = ["quantum-encryption"]
moves = [
  { ticker = "GOOGL", price = 285.39, change_pct = -2.17, session = "close", asof = 2026-12-04T16:00:00-05:00 },
]
sources = [
  "https://www.investing.com/news/company-news/google-mozilla-to-abandon-widely-used-encryption-standard-after-nsa-warning-5068455",
  "https://lufkindailynews.com/news_reuters/business/google-mozilla-move-to-ditch-widely-used-cryptographic-standard-after-nsa-warning/article_8e5800b7-96ec-5575-aeea-59659f2c4788.html",
  "https://www.thedailystar.net/news/technology/news/google-and-mozilla-move-away-key-encryption-standard-4353211",
  "https://cryptobriefing.com/google-mozilla-phase-out-p256-nsa-warning/",
  "https://www.globalbankingandfinance.com/google-mozilla-move-ditch-widely-used-cryptographic-standard/",
]
cover_brief = "A busy maximalist cartoon of a crowded old locksmith's shop on a winter evening, packed edge to edge with anxious balding middle-aged shopkeepers and grey-haired locksmiths in aprons: in the exact centre a giant old brass padlock cracks down the middle and springs open, spilling plain brass keys across the counter, and fixed straight across the padlock's front, facing the viewer, is a huge flat white signboard reading in plain thick black block capitals 'GOOGLE', while directly above it hangs a huge flat red cloth banner reading in plain thick white block capitals '15 MARCH', while a grey-haired locksmith cuts a shiny new key on a grinding wheel throwing sparks, a bearded apprentice carries a tray of plain new padlocks, a line of middle-aged shop owners queues at the counter holding broken locks, a fox in a plain orange scarf hangs up a blank warning notice, a balding inspector in a trench coat peers through a magnifying glass, a wall of plain unlabelled key hooks swings, a cat bats a key across the floor, a kettle steams on a stove, and a pigeon carries off a key; every other surface is blank and unmarked"
cover_alt = "A cartoon of a cracked GOOGLE padlock spilling keys in a locksmith's shop under a 15 MARCH banner"
cover_text = ["GOOGLE", "15 MARCH"]
+++

Google said in a blog post that from 15 March 2027, Chrome will show a full-page warning to anyone visiting a site whose digital certificate was made with P-256, a widely used elliptic curve, Reuters and Investing.com reported on Friday evening. Mozilla said it is also moving Firefox away from P-256 certificates and replacing parts of the browser built on algorithms derived from the curve, though it gave no timetable.

```stat
[{"value": "60+", "label": "Certificate authorities using P-256", "note": "Per Reuters, potentially exposing millions of websites"},
 {"value": "15 March 2027", "label": "Chrome's cutoff", "note": "After it, P-256 sites get a full-page warning"}]
```

The move follows the National Security Agency's warning on Wednesday that unspecified AI-driven discoveries pose a "significant threat" to encryption ([our brief](/news/2026-12-03/nsa-and-eight-tech-companies-urge-a-faster-switch-to-quantum-proof-encryption/)). The NSA has not said which algorithm is at risk, but several cryptographers point to P-256, which the agency dropped from its own recommendations in 2015, Reuters and the Daily Star reported. A browser deadline turns a warning into a deadline for every site owner, which is the demand the security stocks priced in this week, as our [narrative on the encryption overhaul](/news/2026-12-03/wall-street-is-betting-ai-will-force-an-encryption-overhaul-what-the-evidence-says/) sets out.

What's next: whether Apple and Microsoft set similar cutoffs for Safari and Edge, and whether the NSA names the weakness.
