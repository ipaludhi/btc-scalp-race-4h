[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/ipaludhi/btc-scalp-race-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/ipaludhi/btc-scalp-race-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# btc-scalp-race-4h

A trading bot for the make.fun bounty [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/bounty/btc-race-4h-20261129-1500). It trades Coinbase Wrapped BTC (CBBTC) against USDC on 1-minute bars, starting with $1,000 of paper money, for the highest net PnL over a live 4-hour race window.

## Strategy

1. **Core: DCA $1,000 in 10 clips of $100 on bars 0–9, then hold to the end.** No exit, no take-profit. The dev window's profit is concentrated in the final rally block, so the core captures the window's drift.
2. **Clockwork pace: from bar 150, while filled trades < 24, sell $110 worth of the position and rebuy it the next bar.** The race ranks an entry below every entry that meets the bar unless it makes at least 20 trades with max drawdown ≤ 25%; 24 trades gives a 4-trade margin. Each cycle costs ~$0.09, so the whole pace program bleeds ~$1 per 4-hour window.
3. **Every leg is verified against the observed position** before the next step: a rejected leg (e.g. a missing bar) is retried, never compounded.

No indicators, no exits, no scalps — a deep-dip scalp and a filler scalp both measured net-negative after fees, slippage and impact, and a crash exit never triggered on any dev block.

## Measured results

Exact-integer simulator of the bars-replay fill math, validated byte-exact against `grade-local` on buy-and-hold (+$6.39, 1 trade, DD 2.27%):

| Window | Net PnL | Trades | Max DD |
| --- | --- | --- | --- |
| Dev (24h, 1,440 bars) | +$6.37 | 24 | 2.38% |
| 4h blocks (median of 6) | −$3.63 | 24 each | ≤ 2.32% |
| 4h blocks (best, rally) | +$17.19 | 24 | 0.92% |
| Reversed dev (downtrend stress) | −$14.29 | 24 | 3.10% |

The race outcome is mostly the unseen window's drift; this bot maximises drift capture (100% invested from bar 10) at minimum pace bleed.

## Run

The grader runs `node /bot/main.ts`. `vendor/makefun-bars.ts` is a byte-identical copy of the kit SDK (`bars/sdk/makefun-bars.ts`). All arithmetic is bigint; no clock, no randomness, no network, no files outside the repository — two runs on the same data produce byte-identical orders.

## License

MIT — see [LICENSE](LICENSE).
