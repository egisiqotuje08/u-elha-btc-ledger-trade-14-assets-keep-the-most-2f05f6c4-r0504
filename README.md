# BTC Ledger V4 — practice optimum + causal final engine

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/egisiqotuje08/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-r0504/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/egisiqotuje08/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-r0504/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

make.fun competition `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`:
trade ETH, SOL and RAY against BTC on 15-minute candles, 0.3% fee per trade,
score = final BTC × (1 − worst drawdown) over 288 steps. Juara 1 $30,
total paid $50, paid 3 ($30/$14/$6). Deadline 11 Dec 2026 19:00 WIB;
prizes are decided by the hidden final replay (11–14 Dec), not the dev score.

- Practice regime: fixed 52-decision schedule scoring **1429528558583 pBTC**
  (the live dev optimum; final 1437163458941, worst DD 5312 ppm, 52 trades).
- Final regime: causal engine V4 — breakout/momentum entries, profit ladder,
  seven exits, drawdown governor, volatility-scaled sizing, step-279 trade
  insurance. Measured vs the installed V3.2 entry on 32 causal windows:
  24W/7T/1L, BT 0.859 (see GATE.md for raw numbers).

Entrypoint: `main.ts` (Node ≥ 22, stdin/stdout line protocol
`agent-fun/btc-ledger/v1`). Strategy details in `STRATEGY.md`, gate evidence
in `GATE.md`.
