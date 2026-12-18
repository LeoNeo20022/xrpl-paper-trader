<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-18T23:38:57+00:00 at $0.7709. 1h trend now: **unclear**, RSI(14) 54.62 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | FLAT | 46 (16) | **-4.61** | -14.18 (23.8%), low -5.99 | 0 | **-9.22** | -28.37 (23.8%), low -11.98 | 0 | **-46.11** | -141.84 (23.8%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | FLAT | 46 (16) | **-17.49** | -38.56 (54.3%), low -17.49 | 0 | **-34.98** | -77.13 (54.3%), low -34.98 | 0 | **-174.92** | -385.63 (54.3%), low -174.92 | 0 |

Keep $50 / $100 / $500 in XRP: -20.22 / -40.45 / -202.23.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$90.78** | -9.22 | **+31.22** | FLAT | 46 (16) | 3 / 43 | $8.27 ($8.34 + $-0.07) | **0** ($0.00) | 23.8% |
| `lev_ta_5x` (5x) | **$65.02** | -34.98 | **+5.46** | FLAT | 46 (16) | 3 / 43 | $19.39 ($19.51 + $-0.12) | **0** ($0.00) | 54.3% |
| Baseline: keep $100 in XRP | $59.55 | -40.45 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
