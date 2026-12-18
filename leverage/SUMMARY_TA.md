<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-18T15:28:08+00:00 at $0.7648. 1h trend now: **down**, RSI(14) 49.74 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 45 (16) | **-3.18** | -14.03 (23.6%), low -5.99 | 0 | **-6.37** | -28.06 (23.6%), low -11.98 | 0 | **-31.83** | -140.32 (23.6%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 45 (16) | **-14.77** | -38.27 (53.9%), low -17.20 | 0 | **-29.54** | -76.55 (53.9%), low -34.40 | 0 | **-147.69** | -382.73 (53.9%), low -172.02 | 0 |

Keep $50 / $100 / $500 in XRP: -20.46 / -40.92 / -204.58.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$93.63** | -6.37 | **+34.55** | SHORT (0.76202 / 0.77635 / 0.73336 / 1.13742) | 45 (16) | 3 / 43 | $8.19 ($8.25 + $-0.06) | **0** ($0.00) | 23.6% |
| `lev_ta_5x` (5x) | **$70.46** | -29.54 | **+11.38** | SHORT (0.76202 / 0.77635 / 0.73336 / 0.90995) | 45 (16) | 3 / 43 | $19.23 ($19.33 + $-0.10) | **0** ($0.00) | 53.9% |
| Baseline: keep $100 in XRP | $59.08 | -40.92 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
