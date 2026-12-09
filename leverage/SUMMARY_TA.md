<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-09T22:09:08+00:00 at $0.8146. 1h trend now: **down**, RSI(14) 57.04 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 37 (13) | **-3.71** | -13.72 (23.0%), low -5.99 | 0 | **-7.41** | -27.43 (23.0%), low -11.98 | 0 | **-37.06** | -137.17 (23.0%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 37 (13) | **-14.87** | -36.78 (51.8%), low -15.71 | 0 | **-29.74** | -73.56 (51.8%), low -31.42 | 0 | **-148.69** | -367.83 (51.8%), low -157.12 | 0 |

Keep $50 / $100 / $500 in XRP: -18.53 / -37.07 / -185.35.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$92.59** | -7.41 | **+29.66** | SHORT (0.81159 / 0.82753 / 0.77973 / 1.21133) | 37 (13) | 3 / 35 | $6.87 ($6.84 + $0.04) | **0** ($0.00) | 23.0% |
| `lev_ta_5x` (5x) | **$70.26** | -29.74 | **+7.33** | SHORT (0.81159 / 0.82753 / 0.77973 / 0.96907) | 37 (13) | 3 / 35 | $16.51 ($16.42 + $0.08) | **0** ($0.00) | 51.8% |
| Baseline: keep $100 in XRP | $62.93 | -37.07 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
