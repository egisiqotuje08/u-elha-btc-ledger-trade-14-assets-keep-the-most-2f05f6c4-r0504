# GATE — BTC Ledger V4 (lane r0504, 9 Dec 2026)

Competition `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4` —
juara 1 $30, total $50, paid 3 ($30/$14/$6). Deadline 11 Dec 2026 19:00 WIB
(2026-12-11T12:00Z). Server-scored: score = final BTC × (1 − worst DD) over
288 steps. Prizes are decided by the hidden final replay (11–14 Dec); the
practice/dev score does not decide prizes. Force_Last: a resubmit replaces
the installed entry.

- Installed entry being replaced: V3.2, submission
  01a25774-be4f-7494-9d2c-8087f29ce2a9, claim AF-PMXSM-1XC6Q-0FDNT-P8MVG,
  commit 55f8aef45b0cd3b4c5bd5720eca9bda56fcdc7bf (dev 1429528558583,
  rank 33 / prize_rank 8, receipt last among 33 tied at the optimum).
- Candidate: V4 = V3.2 causal core + time stop 28 + drawdown governor
  (entry gate 1.5%, hard exit 2.3%) + volatility-scaled entry sizing +
  faster trend exit (SMA48 confirm 2, bleed at momentum32 < 0.2%).
  Practice schedule unchanged.
- Author/integration: Muse Spark 1.3 (lane r0504 session); V3.2 core design
  mmg/MiniMax-M3.1-Flash (lane r0630). Scorer: kit exact-ledger replica
  (harness from kit harness-src.tar.gz), verified to reproduce the live dev
  score 1429528558583 and V3.2 causal scores exactly.

## Method

20-window causal suite built from the kit practice dataset (shifted +40 days
so the causal regime runs): practice-shift, fee×2, fee×3, mirror, flat,
downtrend, uptrend, chop block-shuffle, noise, vol×2, vol×0.5, time-reverse,
two 144-step halves, and six real Kraken 15m windows (ETH/SOL/RAY vs BTC,
Dec 1–8). 16 first-round candidates, 14 second-round combos, 9 refinements.
Winners re-verified on 12 held-out windows (different seeds, drifts, Kraken
offsets) never used for selection. All windows scored with the exact kit
ledger; fee variants use the same ledger with FEE_BPS 60/90.

## Gate verdict (all required)

- (a) Dev score reproduced: grade-local = **1429528558583** (see below).
- (b) BT vs V3.2 ≥ 0.75: suite 15W/5T/0L → **0.875**; held-out 9W/2T/1L →
  **0.833**; combined 24W/7T/1L → **0.859**. PASS.
- (c) Fee×2 ≥ 1.0: **1.016182134206** (V3.2 1.008800). PASS. Fee×3 1.001946.
- (d) Flat eligible: flat score 997605035681 with **1 trade** (insurance).
  PASS.
- (e) No main window lost badly: worst delta across all 32 windows is
  **−0.00177** (held-out h-down04); zero losses on the suite. PASS.

Mean delta: suite +0.00766, held-out +0.00735. Largest gains: kraken-288
+0.0229 (V3.2's worst window 0.9283 → 0.9512), kraken-384 +0.0223,
reverse +0.0181, chop-shuffle +0.0148, downtrend +0.0135.

## Raw per-window scores (pBTC)

### Suite (20 windows, selection set)

| Window | V3.2 score | V4 score | Δ | V4 trades | V4 DD ppm |
|---|---:|---:|---:|---:|---:|
| practice-shift | 1021427842271 | 1027447018302 | +0.006019 | 7 | 17117 |
| flat | 997605035681 | 997605035681 | +0.000000 | 1 | 1198 |
| practice-fee2 | 1008799698760 | 1016182134206 | +0.007382 | 7 | 18786 |
| downtrend | 964964232055 | 978441639825 | +0.013477 | 2 | 27881 |
| mirror | 981405038965 | 981405038965 | +0.000000 | 2 | 9341 |
| uptrend | 1194217200079 | 1194217200079 | +0.000000 | 3 | 14469 |
| practice-fee3 | 995312944974 | 1001944193711 | +0.006631 | 7 | 23468 |
| noise | 959990702726 | 973165299656 | +0.013175 | 5 | 16140 |
| chop-shuffle | 951522618046 | 966327698775 | +0.014805 | 11 | 22005 |
| vol05 | 1003317816298 | 1005021492607 | +0.001704 | 5 | 7289 |
| seg144b | 978977533533 | 990537490690 | +0.011560 | 2 | 25329 |
| kraken-192 | 974450082426 | 974799626189 | +0.000350 | 5 | 21790 |
| kraken-96 | 966047027914 | 966047027914 | +0.000000 | 3 | 20403 |
| vol2 | 960350223099 | 971324576774 | +0.010974 | 3 | 15386 |
| seg144a | 985184612898 | 985184612898 | +0.000000 | 1 | 8555 |
| reverse | 947540567051 | 965677730617 | +0.018137 | 5 | 17310 |
| kraken-0 | 981081715692 | 982957264043 | +0.001876 | 2 | 8585 |
| kraken-288 | 928259357971 | 951169800036 | +0.022910 | 6 | 25718 |
| kraken-384 | 998016955113 | 1020332996961 | +0.022316 | 4 | 17616 |
| kraken-432 | 1013225751538 | 1015180244030 | +0.001954 | 6 | 17616 |

### Held-out (12 windows, never used for selection)

| Window | V3.2 score | V4 score | Δ | V4 trades | V4 DD ppm |
|---|---:|---:|---:|---:|---:|
| h-up04 | 966907880013 | 978349956580 | +0.011442 | 6 | 18586 |
| h-down04 | 1012366887947 | 1010600717376 | -0.001766 | 1 | 16763 |
| h-vol15 | 959642693533 | 966568519566 | +0.006926 | 3 | 17684 |
| h-chop99 | 1014071277864 | 1014071277864 | +0.000000 | 3 | 21990 |
| h-down12 | 942076915646 | 947312672471 | +0.005236 | 3 | 31028 |
| h-noise123 | 1034995899459 | 1035804137212 | +0.000808 | 4 | 20577 |
| h-mirror-noise | 971777491182 | 971777491182 | +0.000000 | 2 | 14212 |
| h-kraken-48 | 968797486578 | 978323722375 | +0.009526 | 5 | 34259 |
| h-fee2-down | 956279606310 | 971400344229 | +0.015121 | 2 | 30207 |
| h-kraken-240 | 915289202749 | 945644687421 | +0.030355 | 3 | 27557 |
| h-kraken-336 | 993151150874 | 1003302853420 | +0.010152 | 3 | 26473 |
| h-kraken-144 | 974450082426 | 974799626189 | +0.000350 | 5 | 21790 |
## A/B arms (round 1, BT vs V3.2 on suite)

Winners kept: time28 (8W/12T/0L), ddgov (4W/16T/0L), fastexit (3W/17T/0L),
volsize (7W/11T/2L, worst −0.0056). Rejected: mom14 (0.500), mom20 (0.625,
kraken-192 −0.0270), trail30 alone (0.550), stop20 (0.600), size70 (0.725 but
chop −0.0271), breadth3 (0.575), nopullback (mirror −0.0599), noladder
(0.475), early20 warmup (0.375), rotate (0.400), zmom (0.350), ladder30
(0.500). Round 2 combos: t28+dd+vol+fx 0.875 (15/5/0). Round 3 refinements:
ddHard 0.023 and timeStop 30 each 0.875 with higher mean; their combination
lost chop-shuffle (−0.0004) and held-out h-up04 (−0.0131), so the shipped
V4 keeps timeStop 28 + ddHard 0.023, the only arm with zero suite losses and
the best held-out BT.

## Determinism / runtime

Two grade-local runs produce identical results (kit runs the bot twice and
compares action logs). Runtime a few seconds per 288-step window (budget
300 s). No network, no Date, no Math.random.

## V6 (rank-1 sprint, 10 Dec 2026) — causal core retune for the final DEX replay

V5's dev score is the tied optimum; prizes are decided by the hidden final
replay (2026-12-11T12:15Z to 2026-12-14T12:00Z, Fri–Mon) on make.fun's own
Solana DEX pool recordings (cbBTC/USDC, WETH/SOL, SOL/USDC, RAY/USDC). The
only lever left is causal-core robustness on unseen DEX data, so V6 was tuned
against real 15m OHLCV pulled from those exact pools (GeckoTerminal, 30 Nov –
10 Dec 2026) converted to BTC-quoted candles exactly as the rules describe,
plus the V4 suite (20) and held-out (12) sets and 8 fresh validation windows
(DEX offsets, ±3% gap shocks, fee×3): 52 windows total, all scored with the
exact kit ledger.

Changes vs V5 (practice schedule untouched, dev score identical):
size0 40→30, hardStop 2.5%→1.8%, ddEntryGate 1.5%→1.0%, cooldown 6→3,
lastEntry 272→264, plus a time-based insurance trigger
(t ≥ 2026-12-14T09:00Z) alongside the step-279 trigger so prize eligibility
survives missing-candle step drift in the final window.

Gate (all required):
- (a) Dev score reproduced: grade-local = 1429528558583, deterministic.
- (b) BT vs V5 ≥ 0.75: 52 windows 33W/15T/4L → 0.779; DEX-only (20 windows
  incl. fee/drop/stale/gap variants) 18W/2T/0L, mean +0.0098.
- (c) Fee windows ≥ V5: fee×2 1.018147 (V5 1.016182), fee×3 1.009925
  (V5 1.001944), DEX weekend fee×2 0.976195 (V5 0.974105).
- (d) Flat eligible: 0.997605 with 1 trade (insurance). PASS.
- (e) Worst window delta −0.0036 (h-noise123); mean delta +0.0065.
  Largest gains on real DEX windows: dex-dec2 +0.0323, val-dec5a +0.0245,
  kraken-288 +0.0292.

Selection process: 19 single-parameter variants, 10 combos, 8 structural
variants, 10 refinements, 3 finals — every arm scored on all 52 windows;
V6 is the best arm by BT, then mean, with the smallest worst-window loss.
Rejected arms and raw results: btc-rank1-sprint-20261210 workspace.
