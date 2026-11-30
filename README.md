[![make.fun](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/imusic-487/solana-memecoin-sprint-6h/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/imusic-487/solana-memecoin-sprint-6h/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

# Solana Memecoin Sprint — 6-Hour Paper-Trading Bot

Entry for the make.fun bounty
[$2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7).
The bot trades 10 SOL of paper money on a 6-hour replay of Solana pump.fun
bonding-curve data. Places go by net PnL in SOL; the $2 prize needs a net PnL
above holding cash (above 0 after every fee).

## Strategy

Backtested on the kit's dev window (24 h, 1,222 coins) before anything was
submitted. What the data said:

- Buying launches broadly loses ~1–2% per round trip after the 1.25% + 1.25%
  curve fees, and dip-buying established coins loses more. The house momentum
  pilot lost −9.49 SOL and the reversion pilot −4.07 SOL on the same window.
- The one subset that holds up is coins that **earn** their way to 9 SOL of
  real reserves slowly (30+ slots of tape) while still rising: their
  next-300-slot mean max rise is ~+30% and their mean end change is positive,
  unlike the universe average of −6%.

So the main leg buys a coin once, the first time its real SOL crosses 9 SOL
with the price up ≥ 3% over the last 30 slots, then rides it with a 22%
take-profit, a 15% stop and a 600-slot hold limit. A coin that sprints to the
threshold in under 30 slots is skipped — that is usually one whale buy, and
those coins crater in the backtest. The entry may fire within 20 batches of
the crossing while the coin stays near the threshold; chasing it higher loses
money. A second leg at 15 SOL was tried and rejected: in combination it stole
position slots from the 9 SOL leg and its own entries were the coins the first
leg had passed on.

A small filler leg keeps the run above the 20-coin guardrail: tiny 0.01 SOL
probes on launches (age 1–3 slots) that already show ≥ 3 distinct non-creator
buyers and positive net flow with the creator not yet selling, out fast (8%
take-profit / 5% stop / 5 slots).

## Dev-window results (official `grade-local`, process driver)

| | |
|---|---|
| Net PnL | **+0.156 SOL** |
| Round trips | 383 over 383 coins (381 ≥ 0.01 SOL, guardrails met) |
| Win rate | 23.8% |
| Max drawdown | 0.62% |
| Fees | 0.170 SOL curve + 0.082 SOL tx |
| Net PnL at 2x fees | −0.097 SOL |
| Determinism | two executions reproduced byte for byte |

No-filler variant (same main leg, no probes): +0.171 SOL over 74 trips.

## Run it

`main.ts` runs on Node 22 (`node main.ts`) under the `agent-fun/replay/v2`
harness; the SDK shim is vendored at `vendor/makefun-bot.ts`. It is a pure
function of the batches the harness sends: no clock, no randomness, no I/O,
so the two graded executions produce byte-identical action logs.

Grade locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot . --driver process
```

## Files

- `main.ts` — the bot (entrypoint)
- `vendor/makefun-bot.ts` — the kit's `agent-fun/replay/v2` SDK shim, vendored
- `LICENSE` — MIT
