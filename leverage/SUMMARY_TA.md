<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-11-30T22:02:37+00:00 at $0.9344. 1h trend now: **down**, RSI(14) 49.67 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 32 (12) | **+1.24** | -9.84 (17.4%), low -5.99 | 0 | **+2.49** | -19.67 (17.4%), low -11.98 | 0 | **+12.44** | -98.36 (17.4%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 32 (12) | **-2.99** | -27.05 (38.6%), low -14.07 | 0 | **-5.98** | -54.09 (38.6%), low -28.13 | 0 | **-29.91** | -270.46 (38.6%), low -140.66 | 0 |

Keep $50 / $100 / $500 in XRP: -13.91 / -27.81 / -139.07.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$102.49** | +2.49 | **+30.30** | SHORT (0.93383 / 0.94689 / 0.90771 / 1.39383) | 32 (12) | 3 / 30 | $5.85 ($5.87 + $-0.02) | **0** ($0.00) | 17.4% |
| `lev_ta_5x` (5x) | **$94.02** | -5.98 | **+21.83** | SHORT (0.93383 / 0.94689 / 0.90771 / 1.11508) | 32 (12) | 3 / 30 | $14.20 ($14.25 + $-0.05) | **0** ($0.00) | 38.6% |
| Baseline: keep $100 in XRP | $72.19 | -27.81 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
