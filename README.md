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
Documentation and specifications only. No broker integration, automated order placement, or actual platform settings are changed by this repository. Verify the correct account and its active limits before trading, especially after account promotion. Use simulation to validate controls and bracket behavior.

## Evaluation
Prioritize ten disciplined sessions over ten profitable sessions. Track rule adherence separately from P&L. No scenario accuracy or trading edge is assumed without measured evidence.
