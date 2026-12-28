# Data alert

Writer run, Monday 28 December, about 6:30 a.m. ET:

1. **Price files still end on 16 December.** `data/prices/*.csv` (checked AAPL, NVDA, MU after pulling "data 2026-12-28 05:30 ET") have no rows for 17 to 24 December. The 5:30 a.m. ET data run deleted the previous alert while the problem persists, so the health check appears to clear it on quote freshness alone. Until the price files catch up, `facts.py` and every computed chart (`price`, `compare`, `moves`, `treemap`, `contrib`) stop on 16 December. Today's market wrap, movers and any why-it-moved story need them.
2. **Quotes are late.** `data/quotes/latest.json` is as of 5:30 a.m. ET; at 6:27 a.m. ET no newer data run had landed (the 6:00 a.m. run is missing).

This run writes the Monday Daily from the pack's markets table, pre-market quotes as of 5:30 a.m. ET (dated as such) and sourced facts, with no computed price charts.

Update, writer run about 7:30 a.m. ET: still no newer data. `data_pull.sh` again pulled "data 2026-12-28 05:30 ET", so quotes are two hours old and the price files still end on 16 December. Also: every `daily` story shares the cover file `assets/covers/story/daily-*.webp` (the slug is "daily" for all editions), so the covers job redraws it each hour and today's Daily shows an older edition's cover ('ROUND TRIP' / 'NVIDIA').

Update, writer run about 9:30 a.m. ET: still stale. `data_pull.sh` again pulled "data 2026-12-28 05:30 ET" (four hours old, with the open minutes away), and `data/prices/*.csv` still end on 16 December. The queue is empty, so no market-day events (movers, wrap, why-it-moved) have been queued this morning either, which suggests the data job itself has not run since 5:30 a.m. ET.

Update, writer run about 10:25 a.m. ET: still stale. `data_pull.sh` pulled "data 2026-12-28 10:22 ET", but `data/quotes/latest.json` is as of 6:57 a.m. ET (three and a half hours old in market hours) and `data/prices/*.csv` still end on 16 December. No movers, wrap or why-it-moved events have been queued. Separately, the covers job has not run since 8:17 a.m. ET: four of today's stories have no cover (OpenAI/Oracle, Trump/Fed, US strikes Cuba, Super Micro) and the reworded Singapore/Megaspeed brief has not been redrawn (its cover still reads '576 SERVES').

Update, writer run about 10:40 a.m. ET: quotes recovered ("data 2026-12-28 10:30 ET", quotes as of 10:30 a.m. ET), but `data/prices/*.csv` still end on 16 December, so `facts.py` and the computed price charts are still wrong. Three why-it-moved events (move-MRNA, move-IONQ, move-RIVN) are left in the queue for that reason. The covers job still has not run since 8:17 a.m. ET; this run's five new stories have no covers yet either.

Update, writer run about 12:45 p.m. ET: quotes are fresh ("data 2026-12-28 12:18 ET", quotes as of 12:17 p.m. ET), but `data/prices/*.csv` still end on 16 December, so `facts.py` and the computed price charts are still wrong. Six why-it-moved events (move-DELL, move-MRNA, move-ASTS, move-IONQ, move-DLTR, move-RIVN) are left in the queue for that reason. The covers job last ran at 8:17 a.m. ET: the reworded Singapore/Megaspeed brief is still not redrawn (cover still reads '576 SERVES'), and the shared `daily-*.webp` cover still shows the 26 December edition.

Update, writer run about 2:30 p.m. ET: quotes are fresh ("data 2026-12-28 14:15 ET", quotes as of 2:15 p.m. ET), but `data/prices/*.csv` still end on 16 December (checked AAPL, DELL, MRNA), so `facts.py` and the computed price charts are still wrong. The same six why-it-moved events (move-DELL, move-MRNA, move-ASTS, move-IONQ, move-DLTR, move-RIVN) stay in the queue and will expire tonight unless the price files catch up. The covers job did run at 1:20 p.m. ET; this run reworded two of its covers that failed the check (Canada tariff lost the % sign; UnitedHealth lost its name sign).
