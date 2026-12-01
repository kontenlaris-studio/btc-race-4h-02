# NOTES — BTC scalp race 4h, edisi 1 Des 2026

## Competition
- Slug `btc-race-4h-20261201-1000`, $100 total / 50 places (1st $20).
- OBJECTIVE bars-replay/v1, 1-minute cbBTC bars, $1,000 USDC start.
- Entries close Wed 2 Dec 2026 17:00 WIB; race window 17:15 WIB, 240 bars.
- Dev gate: net PnL > $0 on the published 1,440-bar dev tape (Nov 30 10:01
  to Dec 1 10:00 UTC). Race bar: ≥20 trades (buys ≥ $100) and max drawdown
  ≤ 25% on the race window.
- Fill model: orders fill at next bar's open; 4 bps fee + 2 bps slippage +
  constant-product impact vs the fill bar's open depth. Full-size ($1,000)
  round trip costs ~26 bps; a $100 round trip ~15 bps.
- Entry fee: null (verified from requirements). Contract identical to the
  29 Nov edition; only the dev tape is new (dataset sha differs).
- This edition's bot is TypeScript (main.ts), because the official
  grade-local runs a Node bot under `--driver process` on this machine
  (no docker, no python3.13 here) — the previous edition's Python bot
  could not be graded locally at all.

## What the tape says
- Dev window: 1,440 bars, +290 bps overall, 134 flat bars, 1m return
  σ 7.49 bps. Strong uptrend in the second half (blocks +28/+71/+174/+87
  bps); first two blocks slightly down (-18/-24 bps).
- 5-bar dips ≤ -30 bps bounce: mean +7.6 bps over the next 40 bars, 59%
  win, 51 events. 10-bar momentum > +25 bps: mean +13.2 bps forward.
  EMA 5/10 cross-up: mean +8.4 bps forward, 52% win.
- Baselines graded on this tape (official grade-local): buy-and-hold
  +$25.32 (1 trade), momentum +$19.38 (1 trade), EMA-cross -$74.32
  (56 trades, 14% win), RSI/Bollinger -$13.57, ADX-momentum -$53.91.

## The binding tension, rediscovered
The previous edition's recipe (dip core + cross filler) LOSES on this
tape: v1 graded -$12.75 (128 trades). Attribution: dip-only -$13.24
(30 trades, -$0.88/round trip), filler-only -$7.46 (136 trades,
-$0.11/round trip). The dip edge from the old tape does not transfer,
and the filler bleeds slowly at $100 size.
A trend core that exits on cross-downs is worse: -$51.62 — every exit
and re-entry pays ~26 bps and the re-entry comes back higher. Exits are
the enemy; the tape rewards being long and doing nothing.

## Chosen design: anchor core + tail churn
- Anchor: buy 85% of equity on the first tradable bar, hold to the end.
  Only exit is a 10% drawdown brake (never fires on dev).
- Tail: $110 round trips on EMA 5/10 cross-ups / flat-bar re-entries,
  TP 25 / SL -12 / trail 8 / hold 10. The tail exists only for the
  20-trade bar; the 10-bar hold turns round trips over fast enough that
  every 240-bar block on dev clears 23+ trades, and the race-hours slice
  (10:15-14:15 UTC) holds 22 trades plus the core buy.
- Tail is $110, not $100: a $100 tail a few bps underwater gets its sell
  rejected (below_min_notional) — in an early test that stranded the
  bot's cash at $99.94, below the minimum buy, and stopped all trading.
  Quantities are reconciled from the reported position every batch, so a
  rejected sell is retried instead of silently dropping the tail.

## Tuning sweep (official grade-local, process driver)
- v1 dip+filler: -$12.75, 128 trades.
- v2 trend core (exit on cross-down): -$51.62, 100 trades.
- v3 anchor 80% + tail $100: +$22.41, 4 trades — tail stranded by the
  below_min_notional rejection (found by fill-level logging).
- v3b anchor 80% + tail $110 + reconcile: +$11.91, 149 trades.
- Core 85%: +$13.09. Tail TP40+hold30: +$14.21 (115 trades — too few
  for the trade bar). Tail hold30: +$13.32.
- Final (core 85%, tail hold 10): **+$10.85, 175 trades, max DD 3.4%,
  0 rejected, deterministic (reproduced: true)**. Slice 22 trades;
  core85+TP40+hold30 scored +$15.39 but only 115 trades (slice 14) and
  was rejected for trade-count safety — the race bar is a hard fail,
  dev PnL only needs to clear $0.

## Honest assessment
The dev gate passes with margin and the trade bar clears on every dev
block, but the race window is a fresh 4 hours: if BTC falls there, the
85% anchor loses with it, and no dev tuning can prevent that. The bot's
job is to stay long, collect the trade-count bar cheaply, and not give
the trend back in costs. Places are paid to the 50 highest race-window
net PnLs whatever their sign, so a flat-ish long that survives is the
best shape available on the evidence.
