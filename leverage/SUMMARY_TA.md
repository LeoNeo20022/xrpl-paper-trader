<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-22T16:11:38+00:00 at $0.7428. 1h trend now: **down**, RSI(14) 43.21 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 50 (16) | **-10.06** | -20.05 (33.6%), low -10.47 | 0 | **-20.11** | -40.09 (33.6%), low -20.95 | 0 | **-100.55** | -200.46 (33.6%), low -104.73 | 0 |
| `lev_ta_5x` (5x) | SHORT | 50 (16) | **-26.53** | -48.22 (67.8%), low -27.15 | 0 | **-53.06** | -96.45 (67.8%), low -54.31 | 0 | **-265.29** | -482.24 (67.8%), low -271.53 | 0 |

Keep $50 / $100 / $500 in XRP: -21.31 / -42.62 / -213.08.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$79.89** | -20.11 | **+22.51** | SHORT (0.73893 / 0.74811 / 0.72057 / 1.10289) | 50 (16) | 6 / 45 | $9.05 ($9.12 + $-0.07) | **0** ($0.00) | 33.6% |
| `lev_ta_5x` (5x) | **$46.94** | -53.06 | **-10.44** | SHORT (0.73893 / 0.74811 / 0.72057 / 0.88231) | 50 (16) | 6 / 45 | $20.67 ($20.80 + $-0.13) | **0** ($0.00) | 67.8% |
| Baseline: keep $100 in XRP | $57.38 | -42.62 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
