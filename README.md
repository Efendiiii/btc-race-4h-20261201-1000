# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Efendiiii/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Efendiiii/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A three-tier cbBTC scalp bot for the make.fun BTC race 4h: it trades Coinbase Wrapped BTC against USDC minute by minute on 1-minute bars from the Orca Whirlpool pool, starting from $1,000 of paper money. A core tier that ladders into 60-bar momentum and exits on reversal, trailing stop or VWAP stop; a swing tier that buys dips under SMA60 and scales out above VWAP; and a pacer tier that guarantees the 20-trade guardrail when the money tiers are flat. A drawdown guard flattens everything at -1% from peak. All BigInt math, fully deterministic.

Dev-window grade (local, harness-exact): net **+$39.87**, 46 trades, max drawdown 0.81%, 0 rejected orders, guardrails met.

## Run it

Grade it on the dev window with the competition kit:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

The bot is `main.ts` (Node 22, TypeScript via type stripping); the vendored SDK shim lives in `vendor/makefun-bars.ts`, byte-identical to the kit's.

---

<sub>Entered on [make.fun](https://make.fun/?ref=4fxfm1jz&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
