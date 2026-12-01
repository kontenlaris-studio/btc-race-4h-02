<div align="center">

<img src="assets/logo.png?v=1" width="280" alt="btc-race-4h-02 logo"/>

**Anchor core + tail churn bot for make.fun's BTC scalp race 4h bounty, $100 in USDC.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6-0A1931?style=for-the-badge&labelColor=FF7A00&logo=typescript&logoColor=white)
![License: MIT](https://img.shields.io/badge/license-MIT-0A1931?style=for-the-badge&labelColor=FF7A00)
![By Kontenlaris Studio](https://img.shields.io/badge/by-Kontenlaris_Studio-0A1931?style=for-the-badge&labelColor=FF7A00)

</div>

# BTC Scalp Race 4h — Anchor Core + Tail Churn

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/kontenlaris-studio/btc-race-4h-02/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/kontenlaris-studio/btc-race-4h-02/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A long-only scalping bot for the make.fun **BTC scalp race 4h** competition
(`btc-race-4h-20261201-1000`): it trades Coinbase Wrapped BTC (cbBTC) on
1-minute bars with $1,000 of paper money over a 4-hour race window.
One position at a time, every order fills at the next bar's open, 4 bps fee
+ 2 bps slippage + constant-product pool impact.

## Strategy

Two legs, one position:

- **Anchor core** — buy 85% of equity on the first tradable bar and hold
  it to the end. The only core exit is a drawdown brake at 10% below the
  $1,000 start (it never fires on dev; buy-and-hold's max drawdown is
  3.31%). This tape trends up +290 bps, and every active strategy tested
  loses on it — dip-buying −$13.24, EMA-cross baseline −$74.32, a trend
  core that exits on cross-downs −$51.62 — because exits are the enemy:
  each exit-and-re-entry pays ~26 bps and the re-entry usually comes back
  higher. So the money leg never trades.
- **Tail churn** — the remaining ~$150 funds $110 round trips on EMA(5)/
  EMA(10) cross-ups (or re-entries into a still-rising trend after ≥3 flat
  bars, 40-bar return above −30 bps). Exit: trailing stop (TP 25 bps,
  trail 8 bps), −12 bps stop, or 10 bars. The tail loses ~$0.12 per round
  trip and exists only to clear the race's 20-trade bar: the 10-bar hold
  turns round trips over fast enough that every 240-bar block on dev
  clears 23+ trades. Tail sells sell only the tail's quantity, never the
  core; quantities are reconciled from the reported position every batch,
  so a rejected sell is retried instead of stranding cash.
- The tail is $110, not $100, on purpose: a sell must be worth at least
  the $100 minimum notional, and a $100 tail a few bps underwater gets its
  sell rejected (`below_min_notional`) — which once stranded the bot's cash
  below $100 and stopped all trading.

## Backtest (dev tape, 1,440 bars)

Official `grade-local` (process driver), two runs, deterministic:

| | Net PnL | Trades | Max drawdown |
|---|---:|---:|---:|
| This bot | **+$10.85** | 175 | 3.4% |
| Buy-and-hold | +$25.32 | 1 | 3.31% |
| Momentum baseline | +$19.38 | 1 | 3.31% |
| EMA-cross baseline | −$74.32 | 56 | 7.99% |

Honest caveat: the dev gate (PnL > $0) passes with margin, and the
race-hours slice (10:15–14:15 UTC) produced 22 trades plus the core buy,
clearing the 20-trade bar — but the race window is a fresh 4 hours, and
the outcome there is dominated by BTC's move, not by this bot's edge.
The bot's job is to stay long, collect the trade-count bar cheaply, and
not give the trend back in costs.

## Files

- `main.ts` — the bot (Node 22, standard library only)
- `vendor/makefun-bars.ts` — the kit's bars-replay SDK, byte-identical
- `NOTES.md` — strategy research notes and the full tuning sweep

## Run it

```sh
node main.ts  # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

Deterministic: no clock, no environment, no randomness — two runs on the
same data produce identical orders.

---

<sub>Entered on [make.fun](https://make.fun/?ref=e1py682r&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
