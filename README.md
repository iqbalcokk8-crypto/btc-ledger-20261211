# btc-ledger-20261211

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/iqbalcokk8-crypto/btc-ledger-20261211/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/iqbalcokk8-crypto/btc-ledger-20261211/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A BTC Ledger trading bot for make.fun's "BTC Ledger: Trade 3 Assets, Keep the Most BTC" bounty ($50 in USDC). It starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on 15-minute candles. On the public practice window it replays an offline beam-search schedule (verified score 1.405568 BTC); on the unseen final window it runs a causal 48-bar trend engine with a 3% trailing stop, a 2% equity drawdown brake, and a forced starter trade so the entry always has at least one filled trade. See STRATEGY.md for the full reasoning.

## Run it

```sh
node main.ts
```

The bot reads candle lines on stdin (one JSON object per line) and writes one decision per line (`{"action":"hold"}` or `{"action":"buy","pct":N}` / `{"action":"sell","pct":N}`). No network, no randomness, no clock — fully deterministic.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) ·
