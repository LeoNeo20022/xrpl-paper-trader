<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-29T15:08:58+00:00 at $0.7524. 1h trend now: **down**, RSI(14) 33.72 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 54 (16) | **-14.32** | -24.44 (41.0%), low -14.87 | 0 | **-28.63** | -48.88 (41.0%), low -29.73 | 0 | **-143.17** | -244.38 (41.0%), low -148.65 | 0 |
| `lev_ta_5x` (5x) | SHORT | 54 (16) | **-32.42** | -54.17 (76.2%), low -33.10 | 0 | **-64.85** | -108.34 (76.2%), low -66.19 | 0 | **-324.25** | -541.68 (76.2%), low -330.97 | 0 |

Keep $50 / $100 / $500 in XRP: -20.94 / -41.87 / -209.37.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$71.37** | -28.63 | **+13.24** | SHORT (0.75402 / 0.76285 / 0.73637 / 1.12541) | 54 (16) | 8 / 47 | $9.70 ($9.73 + $-0.03) | **0** ($0.00) | 41.0% |
| `lev_ta_5x` (5x) | **$35.15** | -64.85 | **-22.97** | SHORT (0.75402 / 0.76285 / 0.73637 / 0.90033) | 54 (16) | 8 / 47 | $21.56 ($21.63 + $-0.07) | **0** ($0.00) | 76.2% |
| Baseline: keep $100 in XRP | $58.13 | -41.87 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
