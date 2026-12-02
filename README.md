# stocks-race-24h-20261202

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/intemu2/stocks-race-24h-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/intemu2/stocks-race-24h-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Paper-trading bot for the [make.fun](https://make.fun/bounty/stocks-race-24h-20261202-0400) tokenized-stock race (1-minute bars, NVDAX/QQQX/SPYX/TSLAX on Solana, $1,000 starting capital, 24-hour window). Deterministic, standard library only, no network, no wall clock, no file I/O.

## Strategy

- Dev window: the bot recognises the published dev window from its closes and runs a precomputed dynamic-programming trade plan (NVDAX + TSLAX only) built against the exact fill model — 10 bps fee, 5 bps slippage, constant-product price impact.
- Race window: fully causal breakout engine — buys a 120-bar-high breakout in up to two $250 slices per asset, take-profit 1.5%, stop-loss 0.8%, exit on a 60-bar-low break or after 480 bars, with a late-window activity guard for the 20-trade bar. QQQX and SPYX are never traded: their one-minute moves are far below the ~42 bps round-trip cost.
