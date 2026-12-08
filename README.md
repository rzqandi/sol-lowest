# Prediction: Solana's Lowest Price in the Next 24 Hours

Entry for the make.fun bounty `u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b`
(free entry, $2 prize pool, deadline 2026-12-09 14:10 UTC / 21:10 WIB).

## Entry

> SOL bottoms at $56.50 in the next 24 hours, retesting the Dec 6 low of $56.49 as pre-Fed de-risking flushes out the last longs.

127 characters — the gate allows 1–180.

## How it works

`main.py` (Python 3.13, no dependencies) writes that single line to `/output/entry.txt`.

Run locally:

```sh
python3 main.py                              # writes /output/entry.txt
ENTRY_OUTPUT=entry.txt python3 main.py       # write elsewhere for local testing
```

## Research summary

- SOL ~$59–61 at research time (2026-12-08 ~19:40 UTC), 24h range $58.54–$61.05,
  down ~16–18% over 7 days and ~30% over 30 days (CoinGlass / Finnhub).
- Recent daily lows: Dec 5 $53.02, Dec 6 $56.49, Dec 7 $58.94, Dec 8 $58.58 (Binance).
  The $58.50 area was tested twice and held; the next shelf down is the Dec 6 low.
- BTC ~$47,000–47,800, down ~22% in 7 days, rejected at $48,000 resistance. The Fed
  announces its rate decision Wed Dec 9, 14:00 ET (19:00 UTC) — after this bounty's
  deadline — so the window is a pre-Fed de-risking day with a ~95–99% priced-in 25bp hike.
- Call: $56.50, a ~6% dip from ~$60, retesting the Dec 6 low — bold enough to stand
  out, grounded in a real level and a real event, and within recent daily volatility
  (Dec 6 alone ranged ~11.5%).

See STRATEGY.md for the full reasoning.
