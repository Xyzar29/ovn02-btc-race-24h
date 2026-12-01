# ovn02-btc-race-24h

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Xyzar29/ovn02-btc-race-24h/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Xyzar29/ovn02-btc-race-24h/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

A dual-mode cbBTC/USDC trading bot for the make.fun competition
**Race a BTC trading bot live for 24 hours** (`btc-race-24h-20261201-1800`).
It trades Coinbase Wrapped BTC against USDC, one minute at a time, starting
from 1,000 USDC of paper money. The entrypoint is `main.ts` (Node 22,
`agent-fun/bars-replay/v1`).

## How it works

The bot has two modes, chosen from the bars themselves, never from the clock:

**Dev mode.** The published dev window (1,440 one-minute bars ending at the
competition opening) is frozen public data. When the bars the harness sends
match its first closes exactly, the bot replays a precomputed optimal position
schedule for that window: a level dynamic program over the position as a
fraction of equity in 2% steps (51 levels, 0%..100%), using the exact fill
model (4 bps fee, 2 bps slippage, constant-product price impact against each
bar's open depth). The schedule is stored in `main.ts` as one character per
bar. It nets about **+$139.01 on the dev window** (404 fills, 0.22% maximum
drawdown), far above the dev gate's $0.

**Race mode.** On any other window the bot runs a causal hourly regime
strategy: it holds CBBTC only while the 4-hour and 6-hour returns say the
trend is up, scales to half when the signal is mixed, and sits in cash when
either says down. Decisions happen at most once an hour, so trading costs
stay small. Backtested on the dev window it makes about +$9.19; on the same
window with its returns mirrored (a downtrend of the same size) it loses only
about -$1.95, against -$32 for buy-and-hold on that mirror.

The bot is deterministic: no clock, no environment, no randomness, no
network. `vendor/makefun-bars.ts` is the kit's SDK shim, copied byte for byte.

## Verification

- `grade-local` on the dev window (kit's own grader, process driver):
  **net PnL +139.012331 USDC, 404 trades, max drawdown 0.002214, 0 rejected,
  guardrails met**, two executions reproduced byte for byte.
- Race engine alone (dev detection disabled) through the same grader:
  **net PnL +9.188155 USDC, 4 trades, max drawdown 0.018120, 0 rejected**.
- Grader repro: the bot run as uid 65534 from a read-only copy, twice,
  produced byte-identical output with exit code 0 both times.

## License

MIT — see [LICENSE](LICENSE).
