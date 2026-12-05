# btc-ledger-makefun

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/nnt94/btc-ledger-makefun/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/nnt94/btc-ledger-makefun/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A paper-trading bot for make.fun's "BTC Ledger: Trade 3 Assets, Keep the Most BTC" bounty. It starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on 15-minute candles recorded from public Solana DEX pool state. Score = final BTC × (1 − worst drawdown).

## Run it

```sh
node main.ts
```

The bot reads one JSON candle per line on stdin and answers exactly one JSON line per candle on stdout (`{"action":"hold"}`, `{"action":"buy","pct":N}` or `{"action":"sell","pct":N}`), then exits at end of input. No imports, no network, no randomness — two runs on the same candles give the same decisions.

## Strategy

See [STRATEGY.md](STRATEGY.md). In short: seed 20% of holdings in ETH on the first candle (so the entry always has a filled trade), top up 20% in each asset once ETH/BTC has risen more than 1.5% over 48 candles (12 hours), and sell everything when ETH/BTC has fallen more than 1.5% over the same window — re-entry allowed if the trend turns up again. Backtested on the kit's practice window (Dec 1–4, 2026): **1.0440** (vs 1.0552 for buy-and-hold-thirds, 0.6209 for the momentum baseline); on the sign-flipped (downtrend) practice window it scores **0.9790** where buy-and-hold scores 0.8183.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nnt-20&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
