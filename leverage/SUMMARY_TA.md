<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-13T16:43:34+00:00 at $0.7801. 1h trend now: **down**, RSI(14) 49.6 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 40 (14) | **-1.27** | -13.76 (23.1%), low -5.99 | 0 | **-2.54** | -27.53 (23.1%), low -11.98 | 0 | **-12.72** | -137.63 (23.1%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 40 (14) | **-10.60** | -36.87 (51.9%), low -15.80 | 0 | **-21.21** | -73.74 (51.9%), low -31.60 | 0 | **-106.05** | -368.71 (51.9%), low -158.01 | 0 |

Keep $50 / $100 / $500 in XRP: -19.87 / -39.73 / -198.67.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$97.46** | -2.54 | **+37.19** | SHORT (0.7902 / 0.79722 / 0.77618 / 1.17949) | 40 (14) | 3 / 38 | $7.34 ($7.37 + $-0.03) | **0** ($0.00) | 23.1% |
| `lev_ta_5x` (5x) | **$78.79** | -21.21 | **+18.53** | SHORT (0.7902 / 0.79722 / 0.77618 / 0.9436) | 40 (14) | 3 / 38 | $17.46 ($17.51 + $-0.05) | **0** ($0.00) | 51.9% |
| Baseline: keep $100 in XRP | $60.27 | -39.73 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
