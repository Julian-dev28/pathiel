# pathiel 0.9.1

Released 2026-12-09. A small release: fewer false wake-ups from thin
prediction markets, and every new thesis can be replayed later. The full
list is in [CHANGELOG.md](../CHANGELOG.md). pathiel stays free: no builder
fee.

## Thin prediction markets no longer wake a desk

An odds jump now alerts a desk only when the market has at least $5,000 of
volume. Two Polymarket markets with under $400 of volume had each forced a
thesis rewrite on a single small trade. The thesis still reads every market.

## Every new thesis is replayable

When a desk writes a thesis, pathiel saves the analytics and intel it read
under `strategies/<desk>/snapshots/` in your state directory. The new
thesis replay eval can feed those saved inputs to two models and grade both
from public candles. A failed snapshot write never blocks the thesis.

## Upgrade

`claude plugin update pathiel@pathiel` (and `pathiel-research@pathiel`, now
0.2.1, if you use it). Docker: `ghcr.io/julian-dev28/pathiel-mcp:0.9.1`.

Not financial advice.
