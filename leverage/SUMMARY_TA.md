<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-13T02:21:37+00:00 at $0.7821. 1h trend now: **down**, RSI(14) 52.45 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 39 (14) | **-0.97** | -13.76 (23.1%), low -5.99 | 0 | **-1.94** | -27.53 (23.1%), low -11.98 | 0 | **-9.70** | -137.63 (23.1%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 39 (14) | **-9.92** | -36.87 (51.9%), low -15.80 | 0 | **-19.84** | -73.74 (51.9%), low -31.60 | 0 | **-99.20** | -368.71 (51.9%), low -158.01 | 0 |

Keep $50 / $100 / $500 in XRP: -19.79 / -39.58 / -197.90.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$98.06** | -1.94 | **+37.64** | SHORT (0.78581 / 0.79329 / 0.77085 / 1.17284) | 39 (14) | 3 / 37 | $7.16 ($7.17 + $-0.01) | **0** ($0.00) | 23.1% |
| `lev_ta_5x` (5x) | **$80.16** | -19.84 | **+19.74** | SHORT (0.78581 / 0.79329 / 0.77085 / 0.93827) | 39 (14) | 3 / 37 | $17.11 ($17.12 + $-0.01) | **0** ($0.00) | 51.9% |
| Baseline: keep $100 in XRP | $60.42 | -39.58 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
