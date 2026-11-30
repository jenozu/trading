# Trading Command Centre

Personal MNQ/NQ trading playbook and companion-tool specification.

## Core principle
Enforce risk. Wait for confirmation. Trust the plan. Scale out rather than repeatedly reentering. Protect the account above everything else.

## Documents
- [Risk management](docs/risk-management.md) — account restrictions and daily lockout rules.
- [Trading strategy](docs/strategy.md) — market structure, liquidity and execution.
- [Premarket and trade management](docs/daily-workflow.md) — scenario planning, entry checklist and exits.
- [Tool roadmap](docs/tool-roadmap.md) — TradingView, Telegram, dashboard and journal.
- [Risk configuration](config/risk-management.json) — proposed machine-readable policy.
- [Daily plan template](templates/daily-plan.json) — structured analysis and alert format.

## Status
Standalone HTML MVP available; TradingView compilation and practice-account verification pending. No broker integration, automated order placement, or actual platform settings are changed by this repository. Verify the correct account and its active limits before trading, especially after account promotion. Use simulation to validate controls and bracket behavior.

## Evaluation
Prioritize ten disciplined sessions over ten profitable sessions. Track rule adherence separately from P&L. No scenario accuracy or trading edge is assumed without measured evidence.

## Run locally
Download or clone this repository, then double-click `index.html`. Load demo or paste daily JSON, validate and generate Pine v6, copy into TradingView Pine Editor, save and add/update the indicator on the matching chart. Demo prices are fictional. Create fresh alerts after changing the plan; existing alerts retain their prior script snapshot. No automatic account connection. See [integration guide](docs/tradingview.md).
