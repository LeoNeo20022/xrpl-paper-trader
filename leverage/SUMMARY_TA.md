<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-26T00:36:07+00:00 at $0.8184. 1h trend now: **up**, RSI(14) 57.3 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | LONG | 52 (16) | **-11.92** | -22.67 (38.1%), low -13.10 | 0 | **-23.84** | -45.35 (38.1%), low -26.20 | 0 | **-119.20** | -226.74 (38.1%), low -131.01 | 0 |
| `lev_ta_5x` (5x) | LONG | 52 (16) | **-29.24** | -51.92 (73.0%), low -30.85 | 0 | **-58.48** | -103.83 (73.0%), low -61.69 | 0 | **-292.40** | -519.16 (73.0%), low -308.46 | 0 |

Keep $50 / $100 / $500 in XRP: -18.39 / -36.78 / -183.88.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$76.16** | -23.84 | **+12.94** | LONG (0.81681 / 0.80386 / 0.84271 / 0.41064) | 52 (16) | 7 / 46 | $9.38 ($9.43 + $-0.05) | **0** ($0.00) | 38.1% |
| `lev_ta_5x` (5x) | **$41.52** | -58.48 | **-21.70** | LONG (0.81681 / 0.80386 / 0.84271 / 0.65692) | 52 (16) | 7 / 46 | $21.15 ($21.25 + $-0.10) | **0** ($0.00) | 73.0% |
| Baseline: keep $100 in XRP | $63.22 | -36.78 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
