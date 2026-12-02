# Stocks Race 24h — notes

## Contract (from the kit, read first)
- $1,000 paper, long only, 4 xStocks (NVDAX/QQQX/SPYX/TSLAX), 1-minute bars.
- Max 10 positions, 50% weight cap per position, min buy $1, max 16 orders/reply.
- Fees 10 bps + slippage 5 bps + constant-product impact per fill; a full-size
  round trip costs ~42 bps. Dev gate: net PnL > $0 on the dev window.
- Race guardrail: >= 20 trades AND max DD <= 25% on the race window, else no
  reward. Rank by race-window net PnL; ties go to the smaller max DD.

## What the dev tape looks like
- 24h, Dec 1 04:00 -> Dec 2 04:00 UTC. Total returns: NVDAX +0.21%, QQQX
  +0.54%, SPYX +0.22%, TSLAX +1.33%. Hi/lo ranges: NVDAX 5.89%, TSLAX 3.45%,
  QQQX 1.84%, SPYX 0.87%. Most bars are flat (QQQX 994/1440).
- House baselines on dev (official grade-local): buy-and-hold +$1.96 (4
  trades), momentum -$36.40, ema-cross -$64.77, rsi-bollinger -$31.87,
  adx-momentum -$54.51, hold-cash $0.00. Active trading bleeds fees on this
  tape; only holding makes money, and it fails the 20-trade guardrail.

## Candidates graded (calibrated Python simulator, verified vs the official
## grades of buy-and-hold and momentum to the cent)
- Dip-buy vs trailing 120-bar high (all symbols): -$15.50 to -$4.03.
- Momentum rotation (top 1-2, rebalanced 60-240 bars): -$22.44 to +$0.27.
- Bollinger mean reversion: -$89.29 to -$22.78.
- Dip vs day open (NVDAX only): the one real edge. NVDAX dipped 1% below
  its open at 06:30 UTC and rallied +5.35% after; TP +1.5% at $250 = +$4.67.
- Combined (chosen): $150 x 4 core + $250 NVDAX dip + $10 micro-churn
  (0.3% dip, TP +1.2%, trail -0.8%, stop -2%) on NVDAX/TSLAX.

## Final gate (official grade-local, process driver, 2 runs)
- Dev net PnL +$5.31, 58 trades, max DD 0.95%, 0 rejected orders.
- Action log byte-identical across both runs (deterministic).
- Robustness (simulator): no dip firing at all -> +$1.07 on 36 trades;
  fees doubled -> +$2.39. The gate does not rest on the dip alone.

## Honest caveat
The race window is a fresh 24 hours. The core rides the market drift (it can
be negative), the dip fires only if NVDAX dips 1% below its open, and the
churn is designed to be near break-even, not a profit source. Expected race
PnL is a few dollars either way; the design buys a safe gate pass and a
cleared trade bar, not a guaranteed rank.
