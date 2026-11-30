# Trading Command Centre roadmap

Companion tool first; platform remains authoritative for risk and execution.
1. Restore and test TopstepX restrictions.
2. Establish permanent rules and premarket checklist.
3. Test brackets and partial exits in simulation.
4. Upgrade daily analysis JSON (two scenarios, confirmations, invalidations, transitions, management).
5. TradingView level generator: import validated JSON, output Pine overlay for Asia/PM/PD levels, entry zones, SL and targets; alerts at decision zones; timestamp and instrument mapping (NQ continuous vs MNQ contract price differences). No automatic entry on alert.
6. Dashboard: rules checklist, risk calculator, scenario cards, remaining trade budget, partial-exit tracker and manual account verification. Unknown/stale account state must be explicit; no false claims of enforcement.
7. Telegram alerts: send structured plan and level notifications; deduplicate by session/symbol/scenario/event; keep bot token and chat identifiers out of Git. Alert text includes timestamp, instrument, direction, level, required confirmation and invalidation; not an execution instruction.
8. Journal: import CSV, deduplicate by trade ID, calculate net P&L, equity curve, drawdown, peak giveback, win rate, exposure and rule adherence. Preserve raw timestamps and fees; group overlapping positions as setups separately.

Future API synchronization requires verification of access, platform terms, permissions, account identification, event latency and reconciliation. No automated order routing in MVP. Test in simulation before any live use. Never store account secrets or personal trade records in public repo.


## Implementation status
Risk setup reported complete by user; exact values and OCO behavior unverified. Phases 4–5 initial standalone MVP implemented in index.html: JSON import, Pine generator, scenario cards, risk calculator, checklist. TradingView compilation and user acceptance testing pending. Telegram, persistence, journal and direct integration remain future work.
