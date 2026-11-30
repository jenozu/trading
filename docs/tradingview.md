# TradingView integration

Open index.html locally. Load demo or paste the daily JSON. Numeric prices must be positive quarter points; entry zones use {low,high} or a legacy hyphen-separated string. Both scenarios are required; unused targets may be null. Stops must be structurally valid and within 25 points at either zone edge. Extra levels use {label,price}; confirmation_levels is a numeric array. No-trade zone uses {low,high}. Date is Toronto calendar date; symbol must match chart ticker or tickerid. Verify NQ1! vs actual MNQ contract basis; no automatic price translation.

Click Validate & generate Pine, copy output to TradingView Pine Editor, save and add/update indicator. Primary, alternative and context visibility toggles are available. The indicator plots only on matching symbol and date. Demo date/prices are illustrative; change date for testing on matching historical chart. Use Any alert() function call to create an alert; zone touch evaluated on bar close, not a trade signal. Recreate alerts after updates. No webhook or broker connection yet.

Acceptance checklist:
- Load demo and generate; compile in TradingView Pine v6.
- Verify both entry bands, targets, stops, context and no-trade band.
- Check symbol/date mismatch hides levels; verify matching session.
- Test invalid JSON, wrong-side stops, reversed targets, over-wide stops and empty zones.
- Test risk calculator (5 MNQ x 25 points = $250 gross) and checklist.
- Test alert on zone entry in supported live/replay context; verify alert snapshot behavior.
- Test actual OCO and risk limits independently in simulation.

Official docs: https://www.tradingview.com/pine-script-docs/faq/alerts/ and https://www.tradingview.com/mcp/docs. Direct MCP integration is a future possibility, not connected or validated. No orders are placed.
