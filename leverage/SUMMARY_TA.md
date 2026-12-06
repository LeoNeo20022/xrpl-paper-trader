<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-06T19:43:56+00:00 at $0.7689. 1h trend now: **down**, RSI(14) 57.72 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 34 (13) | **+5.08** | -12.32 (20.7%), low -5.99 | 0 | **+10.16** | -24.64 (20.7%), low -11.98 | 0 | **+50.80** | -123.22 (20.7%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 34 (13) | **+5.24** | -32.97 (46.4%), low -14.07 | 0 | **+10.49** | -65.95 (46.4%), low -28.13 | 0 | **+52.44** | -329.75 (46.4%), low -140.66 | 0 |

Keep $50 / $100 / $500 in XRP: -20.30 / -40.60 / -203.00.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$110.16** | +10.16 | **+50.76** | SHORT (0.76942 / 0.79242 / 0.72341 / 1.14833) | 34 (13) | 3 / 32 | $6.21 ($6.22 + $-0.02) | **0** ($0.00) | 20.7% |
| `lev_ta_5x` (5x) | **$110.49** | +10.49 | **+51.09** | SHORT (0.76942 / 0.79242 / 0.72341 / 0.91865) | 34 (13) | 3 / 32 | $15.04 ($15.07 + $-0.03) | **0** ($0.00) | 46.4% |
| Baseline: keep $100 in XRP | $59.40 | -40.60 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
