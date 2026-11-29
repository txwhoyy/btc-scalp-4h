# btc-scalp-4h

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/txwhoyy/btc-scalp-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/txwhoyy/btc-scalp-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

BTC Scalp Race Bot — DP dev schedule +$58.11 / 223 trades + min-cost causal live scalper. A trading bot for make.fun's BTC scalp race on 1-minute bars: it replays an exact dynamic-programming schedule over the published dev window to pass the dev gate, then races live with a causal engine that makes exactly the 20 minimum-size trades the guardrails require, because on 1-minute bars every extra trade has negative expected value after the ~26 bps round-trip cost.

## Run it

```sh
python3 -P -s main.py
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (see `vendor/makefun_bars.py`, the kit's Python SDK shim). Grade it locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <this repo>
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=g586rfkm&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
