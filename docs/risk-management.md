# Risk management — funded account

## Hard controls (configure in TopstepX)
- Maximum 10 MNQ total open exposure, including overlapping entries; not 10 per order. Restrict other instruments if possible; 1 NQ equals 10 MNQ in point value.
- Restore the 10 daily trade limit used in the Combine. Verify how the platform counts entries, exits, partial fills and scale-outs; cancel stale entry orders and ensure protective exits remain available.
- Default size proposed: 2–5 MNQ, or smaller based on risk budget; 10 is a ceiling, never a target. No size increases to recover losses. During discipline reset, consider 1–2 MNQ in simulation.
- Set account-specific daily loss limit, profit lockout and profit giveback protection before trading. Dollar values remain unset until remaining maximum-loss-limit buffer, account type and balance are known.
- Enable Daily Risk Lock for supported settings, order confirmations and automatic protective brackets; consider disabling trading hotkeys. Verify available controls and their exact behavior in the platform.
- No mid-session loosening or resetting restrictions. Verify settings after every account change/promotion.
- Use platform-native enforcement, not a dashboard promise. If limits cannot be verified, do not trade live.

## Behavioral controls
- Soft cap: 2–3 independent setups; during a 10-session discipline reset, cap at 2.
- End session after 2 consecutive losing setups; cooldown 5–10 minutes after a loss (10 minutes after every closed setup during reset).
- Proposed peak net profit giveback ceiling: 20%, subject to account calibration and platform support. Establish a meaningful activation threshold before use; do not treat this as a verified native feature.
- Stop when predetermined daily profit threshold or hard trade limit is reached; 10 trades is not an allowance to use.
- No immediate reentry, chasing, averaging down, revenge trading or discretionary size escalation.

## Risk sizing
MNQ is $2 per point per contract. Gross risk = contracts × stop distance × $2. Estimated round-trip cost from the observed log is $1.22 per MNQ; verify actual fees and allow for slippage. Size = floor(risk budget / (stop points × 2 + fees + slippage allowance per contract)), capped at remaining allowed exposure. Skip if size is below one or structural stop exceeds planned 25 points. Never tighten a stop artificially to fit a larger size.

| MNQ | 20-point stop | 25-point stop |
|---:|---:|---:|
|1|$40|$50|
|2|$80|$100|
|3|$120|$150|
|5|$200|$250|
|10|$400|$500|
|20|$800|$1,000|

Before fees/slippage. Stops and lockouts do not guarantee a maximum realized loss.

## Platform verification
Consult https://help.topstep.com/ and test trade counting, total exposure cap, partial exits, OCO stop quantity, pending orders, lockouts and settings persistence in simulation. Exact menu paths and current availability are not verified in this repository.


## Latest user preferences (not verified platform settings)
User reports configuration complete. Preferred order size 5 MNQ, up to two entries totaling 10 MNQ; absolute preferred setup risk ceiling $500, not a default or authorization to risk this amount. Risk budget must also fit remaining drawdown and daily loss capacity. Smaller size or simulation remains recommended when buffer is thin. User retains B/S market hotkeys; test active panel and bracket selection. Proposed brackets: 80 ticks SL with 80/160/200 ticks TP; 100 ticks SL = 25 points. Select preset per entry, not automatic allocation; practice partial exits and verify protective stops. Exact final dollar limits and actual settings remain unverified.
