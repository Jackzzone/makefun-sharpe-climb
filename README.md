# Sharpe-ratio climb desk entry

Entry joining the sharpe-climb campaign round opened Thursday 24 December 2026 (closes Thu 31 Dec 2026 19:00 WIB).

DESK.json names the campaign exactly as the brief requires. Strategy changes are submitted on the desk / as pull requests against the campaign repository, touching only strategy/**/*.js and docs/changes/*.md.

Proposed first change idea (to submit on the desk): volatility-target the position size per symbol using a trailing realised-volatility estimate, cap gross exposure, and add a no-trade band so small signal flips do not pay fees and slippage. This targets net-of-cost Sharpe: fewer, larger-conviction trades and steadier risk per bar.
