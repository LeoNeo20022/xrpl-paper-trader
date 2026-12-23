<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-23T21:24:50+00:00 at $0.7697. 1h trend now: **unclear**, RSI(14) 58.38 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 51 (16) | **-11.22** | -21.41 (35.9%), low -11.84 | 0 | **-22.44** | -42.82 (35.9%), low -23.67 | 0 | **-112.19** | -214.09 (35.9%), low -118.36 | 0 |
| `lev_ta_5x` (5x) | SHORT | 51 (16) | **-28.23** | -50.19 (70.6%), low -29.12 | 0 | **-56.47** | -100.38 (70.6%), low -58.24 | 0 | **-282.33** | -501.89 (70.6%), low -291.18 | 0 |

Keep $50 / $100 / $500 in XRP: -20.27 / -40.54 / -202.69.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$77.56** | -22.44 | **+18.10** | SHORT (0.76512 / 0.77668 / 0.742 / 1.14204) | 51 (16) | 6 / 46 | $9.19 ($9.28 + $-0.09) | **0** ($0.00) | 35.9% |
| `lev_ta_5x` (5x) | **$43.53** | -56.47 | **-15.93** | SHORT (0.76512 / 0.77668 / 0.742 / 0.91365) | 51 (16) | 6 / 46 | $20.89 ($21.04 + $-0.15) | **0** ($0.00) | 70.6% |
| Baseline: keep $100 in XRP | $59.46 | -40.54 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
