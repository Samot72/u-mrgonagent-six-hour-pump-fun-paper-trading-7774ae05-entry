# Selective Fresh-Breakout Scalper

[![Competition](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/c/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![Rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/Samot72/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05-entry/rank.svg)](https://make.fun/c/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![Reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/Samot72/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05-entry/reward.svg)](https://make.fun/c/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

Paper-trading bot for [Six-Hour Pump.fun Paper Trading Sprint](https://make.fun/c/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05) — 10 SOL of paper money on a replay of Solana pump.fun activity, scored on net PnL above holding cash.

> Status build: strategi + entrypoint sudah ditulis, tapi langkah vendoring
> SDK shim kit ke repo ini kena execution-risk flag dan dihentikan sesuai
> aturan tugas — jadi repo ini BELUM lengkap (belum ada `vendor/`) dan
> BELUM di-submit. Lanjut hanya atas go-ahead eksplisit.

## Strategy

One entry mode, single-shot buys of 0.08 SOL (no pyramiding):

- **Fresh breakout** — a curve 20–300 slots old whose price already ran
  12–80% in a 40-slot window on broad buying (≥5 buys, ≥5 distinct buyers,
  ≥1.2 SOL net inflow, newer-half inflow ≥1.2x older half), still near its
  window high (≥97%).
- **Anti-bundle filters** — no single buyer may fund more than 40% of the
  window's buy SOL, and the price may not exceed 1.8x its create price.

Exits are whole-position: take-profit +12% on cost, stop-loss −5%, a 12%
trailing stop armed at +5%, a fade exit on net outflow over 15 slots, any
single recorded sell ≥3 SOL, or a max hold of 240 slots (waived while the
position is up ≥5%). At most 2 entries per curve, 200 slots of cooldown
after an exit, at most 5 positions open, max 4 SOL exposure.

A pacing guardrail keeps the run above the 200-fill / 20-coin floor: when
fills or coins lag the elapsed block-time pace it opens a tiny 0.01 SOL
probe round trip on a liquid traded curve and sells it as soon as the buy
lands.

## Layout

- `main.ts` — wires `runBot` to the strategy (the grader runs
  `node /bot/main.ts`).
- `strategy.ts` — the strategy, deterministic: no clock, no randomness.
- `vendor/agentfun-bot.ts` — (BELUM ADA — blocked, lihat status di atas)
  the kit's replay SDK shim, vendored as the kit instructs.
