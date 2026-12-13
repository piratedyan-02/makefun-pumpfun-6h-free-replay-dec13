[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/piratedyan-02/makefun-pumpfun-6h-free-replay-dec13/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/piratedyan-02/makefun-pumpfun-6h-free-replay-dec13/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

# Pump.fun 6h Free Paper Replay (Dec 13)

Entry for ["Pump.fun 6h Free Paper Replay: Top 10 Bots Share $2 (Dec 13)"](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
($2, 10 paid places, 1st $0.62, free entry, closes 2026-12-16 21:20 WIB),
by @piratedyan-02.

Mean-reversion bot for the `pumpfun-replay/v2` harness (10 SOL paper):
buys curves down 45-70% from their recent (2500-slot) high while buyers are
stepping in (at least 3 of the last 6 trades buys, the latest a buy) and the
curve holds at least 3 SOL real reserves, 0.2 SOL per position, at most 12
main positions; a probe tier takes 0.012 SOL positions on shallower 25-45%
dips (at most 30) so the 20-coin round-trip guardrail stays reachable in a
quiet window. Exits sell the whole position at +8%, -6%, or after 600 slots,
with a 300-slot cooldown. Buys stay under 95% of the per-batch size cap and
pause when free cash falls below 1 SOL; at most 2 new entries per batch.

`vendor/makefun-bot.ts` is this bounty kit's SDK shim, vendored byte for
byte. Deterministic by construction: no clock, no randomness, no I/O, no
network; every decision is a pure function of the batches sent, so the two
graded executions produce identical action logs.

MIT license.
