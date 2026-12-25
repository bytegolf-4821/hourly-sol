# hourly-sol

[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/bytegolf-4821/hourly-sol/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/bytegolf-4821/hourly-sol/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

Hourly SOL/USDC Paper Trading Challenge entry for [make.fun](https://make.fun).

Deterministic momentum-rotation bot over hourly bars: equal-weight
opening, then 12-hourly rotation into the top-2 positive-momentum
symbols (EMA-filtered), cash when momentum is negative everywhere.
No randomness or wall-clock reads.

Run: `node main.ts` (reads the bars-replay protocol on stdin).
