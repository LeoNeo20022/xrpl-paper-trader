<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-22T08:47:58+00:00 at $0.7469. 1h trend now: **down**, RSI(14) 34.72 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | FLAT | 50 (16) | **-9.51** | -19.08 (32.0%), low -9.51 | 0 | **-19.02** | -38.17 (32.0%), low -19.02 | 0 | **-95.11** | -190.84 (32.0%), low -95.11 | 0 |
| `lev_ta_5x` (5x) | FLAT | 50 (16) | **-25.71** | -46.78 (65.8%), low -25.71 | 0 | **-51.43** | -93.57 (65.8%), low -51.43 | 0 | **-257.13** | -467.84 (65.8%), low -257.13 | 0 |

Keep $50 / $100 / $500 in XRP: -21.15 / -42.30 / -211.50.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$80.98** | -19.02 | **+23.28** | FLAT | 50 (16) | 6 / 44 | $8.97 ($9.04 + $-0.07) | **0** ($0.00) | 32.0% |
| `lev_ta_5x` (5x) | **$48.57** | -51.43 | **-9.13** | FLAT | 50 (16) | 6 / 44 | $20.56 ($20.68 + $-0.13) | **0** ($0.00) | 65.8% |
| Baseline: keep $100 in XRP | $57.70 | -42.30 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
