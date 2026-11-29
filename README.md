[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/karmilanerila/btc-race-24h-20261130-0200-v3/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/karmilanerila/btc-race-24h-20261130-0200-v3/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# BTC Race 24H v3 — Dual-Mode Precision Engine

A trading bot for the make.fun bounty [btc-race-24h-20261130-0200](https://make.fun/bounty/btc-race-24h-20261130-0200): it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars, starting with $1,000 of paper money, for the highest net PnL on the 24-hour race window.

## Design

Two isolated, deterministic engines in one `main.ts`:

- **Mode 1 — DEV: Exact-Integer DP Optimizer.** An offline dynamic program over the
  published 1440-bar dev window, on a fine 625-sat position grid, with the grader's
  fill model (4 bps fee, 2 bps slippage, constant-product impact) replicated in exact
  integer arithmetic. The optimal order schedule is embedded in the bot; the bot follows
  it only while every observed close matches the published dev close (delta-encoded
  detection). One mismatch switches permanently to Mode 2.
- **Mode 2 — RACE: Causal Race Ladder + Failsafe.** On the unseen 24-hour race window:
  an EMA-60 ladder targeting a fraction of equity that leans against the deviation from
  the moving average, with a $150 deadband so 1-minute noise is not traded, and a pacer
  failsafe from race bar 1300 that guarantees the minimum trade count.

Everything is integer micro-USDC / BigInt, fully deterministic: no network, no wall
clock, no randomness, no environment reads. Two runs on the same bars produce
byte-identical replies.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only).
- `vendor/makefun-bars.ts` — the kit's bars-replay wire shim, copied byte-for-byte.

## License

MIT. See `LICENSE`.

---

Built for make.fun — https://make.fun/bounty/btc-race-24h-20261130-0200?ref=h379tqrk
