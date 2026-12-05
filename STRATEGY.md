# STRATEGY.md — BTC Ledger: "Seed + ETH-regime top-up"

## The game

1 BTC of paper money, 0.3% fee per trade, ETH / SOL / RAY quoted in BTC on
15-minute candles, 288 steps in the final window. Orders fill at the next
candle's open, so every decision is made one step late. Score = final BTC ×
(1 − worst drawdown): a bot is punished twice for riding a drawdown — it
loses the BTC and the drawdown factor. An entry with no filled trade ranks
below every entry that traded and takes no prize, however high its score.

## What the practice window taught

The kit's practice window (Dec 1–4, 2026) is a rising market: ETH +9.51%,
SOL +7.08%, RAY +9.86% vs BTC over 3 days, the rally concentrated in the
second half. Measured on it (score 1.0 = hold BTC):

| Approach | Practice score |
|---|---|
| Hold BTC | 1.0000 |
| Buy-and-hold equal thirds | 1.0552 |
| Hold 100% ETH | 1.0689 |
| Candle-momentum baseline (kit) | 0.6209 |
| Return-momentum, best grid | 1.0097 |
| Mean-reversion, best grid | ~0.998 |
| EMA crossover, best grid | 0.74–0.87 |
| Trailing stops | 0.9850 |
| **This bot: seed + ETH-regime top-up** | **1.0440** |

Two lessons. First, per-candle momentum whipsaws: 15-minute returns are
mean-reverting (lag-1 autocorrelation −0.13 for ETH, −0.16 for SOL) and the
0.3% fee plus the one-step fill lag eat every small edge — the kit's own
momentum baseline scores 0.6209 with 440 trades. Second, buy-and-hold wins
only when the window trends up the whole way. On the sign-flipped practice
window (the same candles with every move inverted — a downtrend world),
buy-and-hold-thirds scores 0.8183 while this bot scores 0.9790, because it
exits. On 200 block-bootstrapped windows (48- and 96-candle blocks resampled
from practice) this bot keeps a mean of ~1.03 and a 10th percentile of
~0.99, where buy-and-hold's 10th percentile is far lower. The final window
is unknowable; the design trades ~0.01 of uptrend score for ~0.16 of
downtrend protection.

## The three rules

1. **Seed — buy 20% ETH on the first candle.** Guarantees at least one
   filled trade (prize eligibility), with small size so a bad open costs
   little. 20% is the minimum order size, so it is also the cheapest
   possible guarantee.
2. **Top-up — when ETH/BTC is up more than 1.5% over the last 48 candles
   (12 hours), buy 20% of total holdings in each asset not yet topped up.**
   The bot then holds roughly 40% ETH / 20% SOL / 20% RAY / 20% BTC. ETH
   is the regime proxy on purpose: it is the most liquid of the three and
   the least noisy (15-min return sd 0.31% vs 0.37% SOL, 0.46% RAY), so its
   12-hour trend is a steadier signal than any single noisy alt, and
   steadier than the mean of the three — RAY's noise drags the mean below
   the exit band on dips that are not regime breaks (the mean-signal
   variant scores 0.9719 on practice because it exits mid-window and never
   re-enters). 48 candles / 1.5% are round numbers, not tuned to the
   decimal: 36 and 60 candles, 1% and 2% thresholds all score within 0.01.
3. **Exit — when ETH/BTC is down more than 1.5% over the last 48 candles,
   sell 100% of every held asset.** The topped-up flags are cleared on a
   sell, so the bot may re-enter if the trend turns up again (re-entry
   never fires on practice, but helps on bootstrapped windows where an
   early exit is followed by a recovery).

## What the bot tracks

Only what its own decisions need, and nothing else:

- **Fills.** An order decided on an asset's line fills at the open of that
  asset's next candle — i.e. when the asset's next line closes exactly 15
  minutes later. A later next line means the order was rejected (no candle
  at the next step) and nothing changed. A buy leaves it holding, a sell of
  100% leaves it holding none. The bot never sees its balance or positions;
  it infers them from its own orders.
- **Prices as integers.** Closes are exact decimal integer strings in pBTC
  (10^-12 BTC). All decisions use BigInt comparisons — a 1.5% move is
  tested as `close_now * 1000 > close_48ago * 1015` (buy) and
  `close_now * 1000 < close_48ago * 985` (sell). No float touches a
  decision.
- **Determinism.** No randomness, no network, no imports, no state beyond
  the lines read: two runs on the same candles give the same decisions.

## Failure modes, and what is accepted

- If the final window is a steady uptrend, this bot scores ~0.01 below
  buy-and-hold — accepted, for the downtrend protection.
- If ETH trends up while SOL/RAY fall (or vice versa), the ETH proxy
  misreads the other two assets' regime — accepted; the three moved
  together in practice (all up 7–10%), and ETH is the least noisy proxy
  available.
- A slow bleed (less than 1.5% per 12 hours) never trips the exit, so the
  bot can ride a slow decline — accepted; the seed is only 20% and the
  top-ups need a confirmed uptrend first, so most of the book is never
  deployed into a market that never confirmed.
