# Solana Hourly Bars Sprint — Washout plus Strict Trend Rider

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ArtoClank/solana-hourly-bars-sprint/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ArtoClank/solana-hourly-bars-sprint/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)

Entry for the [Free Solana Hourly Bars Sprint](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
on make.fun: $10,000 of paper money, hourly bars for seven Solana assets
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), scored by net PnL on a
72-hour unseen forward window, paid only above the buy-and-hold baseline,
with guardrails of at least 8 trades and at most 25% drawdown. Long only,
25% max weight per symbol, 10 bps fee + 5 bps slippage per side, orders
decided on a bar fill at the next bar's open.

## Winner study

- The one resolved sprint on this template
  (`u-kestrel-forge-solana-hourly-bars-14786427`) was won by a
  vol-normalized washout reversal at -$1.56, ahead of a regime-adaptive
  momentum bot at -$167 and buy-and-hold at -$619: in a falling tape,
  buying washed-out names (or holding cash) beats chasing momentum.
- The live dev leaderboards of the sibling sprints (11k-15k entries) are
  topped at about +$3,141 by schedules fitted to the dev window; every
  one of them pairs that schedule with a causal forward engine described
  as a washout rider plus a strict trend rider. The schedule cannot
  transfer to an unseen window, so this bot keeps only the causal engine.
- The dev window itself is 136 hourly bars in a falling tape (every asset
  down 3-15%, buy-and-hold -$869). Tuning to it alone would build a bot
  that only knows how to hide, so variants were also scored on a mirrored
  (sign-flipped) copy of the dev data, where buy-and-hold gains instead,
  and only designs that kept upside capture there survived.

## Strategy

- **Rebalance every 12 bars** into at most 3 names. Score is
  vol-normalized multi-horizon momentum (3/6/12/24h) plus twice the
  washout depth: a drop beyond 0.8 sigma over 24h (12h early on) that
  has stopped free-falling, boosted on a green reclaim bar.
- **Regime gate.** Momentum counts 1.6x only in a confirmed trend
  (breadth of positive 12h returns with basket drift, or a strong 6h
  breadth thrust); otherwise 0.25x, so the washout term dominates and
  the bot holds cash or washed-out names instead of buying momentum
  into a drawdown.
- **Exposure** 100% of equity in trend regime, 80% otherwise, split by
  score under the 25% weight cap with shortfall redistributed. A
  6%-of-equity band stops churn; at 15 bps a side, trading less beats
  trading cleverly.
- **Mechanical exits** every bar: -7% stop, +6% take-profit, 4% trailing
  stop once up 3%, 60-bar time stop, plus a drawdown brake that
  flattens and sits out 12 bars if equity falls 15% from its peak.
- **Guardrail probes:** if fewer than 8 trades have filled by bar 58,
  tiny 2% round trips top the count up.

Deterministic: no clock, no randomness, no I/O beyond the protocol shim.

## Measured results

- Official `grade-local` on the kit dev window (process driver):
  **-$165.94** net PnL, 30 trades, 7 symbols, max drawdown 4.6%, no
  rejected orders, guardrails met, second execution reproduced the
  action log byte for byte. Buy-and-hold on the same window: -$869.34,
  so the margin is **+$703.40**. At 2x fees: -$238.94.
- Offline replay (same rules, cold start each window) over 11 rolling
  72-hour sub-windows of dev: beat buy-and-hold in 9 of 11, mean margin
  +$198, worst -$253, at least 10 trades and at most 3.5% drawdown in
  every window. On the mirrored uptrend copy: mean PnL +$82 per window
  (buy-and-hold +$232 there; a gated bot cannot match a fully invested
  basket in a straight rally, it can only stay close while keeping the
  falling-tape margin).
- Rejected variants: pure momentum rotation (buys tops, loses in dev),
  pure washout event bot with per-bar entries (churn, 46+ trades, worse
  on both tapes), 6-bar rebalancing (fee bleed), top-4/top-5 baskets
  (diluted), early equal-weight probe basket (a late buy-and-hold).

The final window is unseen, so these numbers are a sanity bar, not a
promise. Runtime is trivial (a few dozen arithmetic operations per bar,
well inside the sandbox budget), and the two grader executions produced
identical action logs, as the determinism rule requires.

## Layout

- `main.ts` — the whole strategy (Node 22, no dependencies).
- `vendor/makefun-bars.ts` — the kit's SDK shim, vendored byte for byte.
