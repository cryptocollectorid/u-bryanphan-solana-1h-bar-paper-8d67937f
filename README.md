# Solana 1H Bar Paper Sprint — breadth-adaptive momentum bot

[![make.fun · u-bryanphan-solana-1h-bar-paper-8d67937f](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/cryptocollectorid/u-bryanphan-solana-1h-bar-paper-8d67937f/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/cryptocollectorid/u-bryanphan-solana-1h-bar-paper-8d67937f/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)

A deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`bars-replay/v1`, `bars-forward-72h`, ranked by net PnL). Paper money only.
It speaks the line protocol on stdin/stdout via the vendored SDK shim
(`vendor/makefun-bars.ts`); the strategy is entirely in `main.ts`. No network,
no clock, no randomness — the same bars always produce the same orders.

## Strategy: starter basket + breadth-adaptive 18h momentum rotation

The final window is only 72 hourly bars with no warm-up, so the bot cannot
wait for a long history before taking exposure; but short-lookback (3–12h)
hourly momentum is mostly noise and churns the 10 bps fee + 5 bps slippage
charged per side. The design balances both:

1. **Starter (first tradable bar).** Buy an equal-weight basket of the whole
   universe (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) sized at 35% of
   equity. This keeps meaningful upside capture if the window rallies from
   the open — the buy-and-hold baseline is fully invested from bar 1 — while
   capping the damage if it dumps before the first signal exists.
2. **Checkpoints every 6 bars from bar 18.** Score every symbol by its
   trailing 18h return; count breadth (symbols positive over 18h):
   - **Breadth ≥ 5 (broad uptrend):** hold the top 6 by 18h return with a
     positive score, equal weight (~16.7% each, ~100% invested). Broad
     strength is when being under-invested loses to buy-and-hold, so
     exposure goes full while the weakest names are still dropped.
   - **Breadth 3–4 (mixed):** hold the top 4, only names up > 2% over 18h,
     25% each (the per-symbol weight cap).
   - **Breadth ≤ 2 (weak tape):** hold at most the top 3 names up > 2%, 25%
     each; if none qualify, hold cash. Sitting in cash while the universe
     falls is what beats buy-and-hold in down windows.

   The 2% hurdle outside a broad uptrend demands a trend worth paying
   ~30 bps round-trip costs for (raised from 1%, which churned fees on
   trends barely above noise; broad-uptrend exposure is unchanged).
3. **Execution.** A checkpoint sets target weights; orders move the book
   toward them with a no-trade band (buy only if > 3% of equity below
   target, trim only if > 4% above; non-target positions are always sold in
   full). A sell's proceeds cannot fund a buy in the same reply, so buys are
   capped by cash on hand and topped up on the next bar against the same
   stored target. `max_slippage_bps = 500` refuses fills that gap more than
   5% from the decision close.
4. If the harness supplies ≥ 18 warm-up bars, history already exists at the
   first tradable bar, so the bot skips the starter and goes straight to the
   checkpoint target.

Parameters were chosen for robustness across regimes rather than fitted to
the dev window: in an approximate local simulator (harness fee/slippage
model), short-lookback momentum and EMA-cross variants lost money in almost
every rolling 72h sub-window of dev, while this design beat buy-and-hold in
9 of 11 rolling 72h dev windows (mean +$69 vs buy-and-hold's −$273) and
captured ~98% of buy-and-hold's gain on a sign-mirrored (up-trend) copy of
dev (+$866 vs +$886 over the full 136 bars), so it is not simply a
cash-in-a-downtrend artifact.

## Local grade (dev window, kit `grade-local --driver process`)

136 hourly bars, $10,000 paper capital. Guardrails: ≥ 8 trades, max
drawdown ≤ 25% — both satisfied (39 trades, 1.44% max drawdown).

| Bot | Net PnL (USDC) | Return | Max DD | Trades |
| --- | ---: | ---: | ---: | ---: |
| **This bot** | **+170.49** | **+1.70%** | **1.44%** | 39 |
| buy-and-hold (house baseline) | −869.34 | −8.69% | 10.92% | 7 |
| momentum (house baseline) | −268.23 | −2.68% | 5.66% | 19 |
| ema-cross (house baseline) | −173.04 | −1.73% | 2.51% | 28 |

Net PnL at 2× fees: +112.82 USDC (still positive; fees paid on dev: 57.60
USDC). The dev window was a broad downtrend, so these numbers mainly show
downside control; the forward 72h final window is unseen and the starter
basket + broad-uptrend full exposure are there for the opposite regime.

## Run

Requires Node ≥ 22.18 (the grader runs Node 22.23.4):

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

## License

MIT — see [LICENSE](LICENSE).
