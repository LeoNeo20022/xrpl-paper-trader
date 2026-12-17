<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-17T14:53:47+00:00 at $0.7598. 1h trend now: **down**, RSI(14) 67.15 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 43 (16) | **+1.01** | -13.76 (23.1%), low -5.99 | 0 | **+2.02** | -27.53 (23.1%), low -11.98 | 0 | **+10.08** | -137.63 (23.1%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 43 (16) | **-6.18** | -36.87 (51.9%), low -15.80 | 0 | **-12.36** | -73.74 (51.9%), low -31.60 | 0 | **-61.81** | -368.71 (51.9%), low -158.01 | 0 |

Keep $50 / $100 / $500 in XRP: -20.65 / -41.30 / -206.52.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$102.02** | +2.02 | **+43.32** | SHORT (0.76512 / 0.77504 / 0.74526 / 1.14197) | 43 (16) | 3 / 41 | $7.82 ($7.85 + $-0.04) | **0** ($0.00) | 23.1% |
| `lev_ta_5x` (5x) | **$87.64** | -12.36 | **+28.94** | SHORT (0.76512 / 0.77504 / 0.74526 / 0.91357) | 43 (16) | 3 / 41 | $18.47 ($18.53 + $-0.06) | **0** ($0.00) | 51.9% |
| Baseline: keep $100 in XRP | $58.70 | -41.30 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
