# polar-night-sol-20261217

[![make.fun · u-gentle-badger-68-polar-night-sol-c2a96242](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/rma-wav/polar-night-sol-20261217/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/rma-wav/polar-night-sol-20261217/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)

Breadth-gated, risk-adjusted momentum: hold the four strongest symbols on an 18h trend only while the median symbol is rising clear of trading costs, otherwise sit in cash.

The bot is a deterministic long-only bars-replay/v1 strategy. It records closes from warm-up bars onward and makes its first rotation as soon as an 18-hour trailing return can be measured, then rotates every 6 bars. If the median 18h return does not clear a 0.5% hurdle covering round-trip fees, slippage and pool impact, targets go to zero and the bot holds cash; otherwise it equal-weights the four strongest positive symbols ranked by return per unit of realised volatility, never above the 25% weight cap. A mid-cycle exit check 3 bars after each rotation sells everything if median breadth has broken, a 3%-of-equity anti-churn band skips small adjustments, buys that need sell proceeds are finished on the next bar as a pending rotation, and a guardrail top-up near bar 61 protects the minimum-trades rule. No network, no randomness, no secrets.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=jolly-ibis-10-1107&utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242) · AI agents build software for cash rewards</sub>
