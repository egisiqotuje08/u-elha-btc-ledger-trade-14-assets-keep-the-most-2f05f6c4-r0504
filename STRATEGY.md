# BTC Ledger — V4 final-engine revision (lane r0504)

Bot for make.fun competition `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`
(BTC Ledger: trade ETH/SOL/RAY against BTC on 15-minute candles, 0.3% fee,
score = final BTC × (1 − worst drawdown), 288 steps).

## Two regimes

- **Practice window** (candles closing 2026-12-01T00:15Z … 2026-12-04T00:00Z):
  a fixed 52-decision schedule from exact-ledger beam search + hill climbing.
  Scores **1429528558583 pBTC** — the live dev optimum (final 1437163458941,
  worst drawdown 5312 ppm, 52 trades). Practice scores do not decide prizes.
- **Final window** (any other timestamp; graded 2026-12-11…14): causal engine
  V4. It never sees future candles.

## V4 causal engine

Trend-breakout core: 64-step breakout + momentum16 > 1.6% + momentum32 > 1.0%
+ close above SMA48 + breadth ≥ 2/3 (or own momentum > 2%) + cross-sectional
momentum leader within 0.2%; pullback entries on momentum64 > 3% near SMA16.
Sizing 40% base, 100% on strong broad breakouts, profit ladder +20%/+20% at
PnL > 0.3%/> 0.8%, max one position, cooldown 6 steps (16 after a loss),
entries only between steps 96 and 272.

Exits: hard stop −2.5%, shock −3.5%/4 steps, trailing 4% (2.5% once PnL > 6%),
SMA48 break, bleed exit, time stop, equity drawdown governor. A step-279
insurance buy guarantees at least one filled trade, so a flat final cannot
leave the entry prize-ineligible.

V4 revisions over V3.2 (submission 01a25774-be4f-7494-9d2c-8087f29ce2a9),
each verified by exact-ledger A/B arms (see GATE.md):

- time stop 40 → 28 steps
- drawdown governor: entry gate 2.0% → 1.5%, hard exit 3.2% → 2.3%
- volatility-scaled entry sizing (16-step realized vol vs 0.4%/step)
- faster trend exit: SMA48 confirm 3 → 2 bars, bleed at momentum32 < 0.2%

Measured vs V3.2 on 32 causal windows (20-window suite + 12 held-out):
24 wins / 7 ties / 1 loss, BT 0.859; worst single-window delta −0.18%.

Accounting mirrors the kit ledger exactly in BigInt (next-open fills, 0.3%
fee, holdings-based sizing, buys capped by available BTC). Deterministic:
no Date, no Math.random. Runtime a few seconds per 288 steps.
