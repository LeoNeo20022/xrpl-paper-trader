<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-22T08:32:58+00:00 at $0.7453. 1h trend now: **down**, RSI(14) 34.72 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 49 (16) | **-9.19** | -18.83 (31.6%), low -9.26 | 0 | **-18.38** | -37.66 (31.6%), low -18.52 | 0 | **-91.91** | -188.32 (31.6%), low -92.59 | 0 |
| `lev_ta_5x` (5x) | SHORT | 49 (16) | **-25.21** | -46.39 (65.3%), low -25.32 | 0 | **-50.43** | -92.78 (65.3%), low -50.64 | 0 | **-252.13** | -463.89 (65.3%), low -253.19 | 0 |

Keep $50 / $100 / $500 in XRP: -21.21 / -42.42 / -212.12.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$81.62** | -18.38 | **+24.04** | SHORT (0.73853 / 0.74813 / 0.71934 / 1.10229) | 49 (16) | 6 / 44 | $8.88 ($8.95 + $-0.07) | **0** ($0.00) | 31.6% |
| `lev_ta_5x` (5x) | **$49.57** | -50.43 | **-8.00** | SHORT (0.73853 / 0.74813 / 0.71934 / 0.88184) | 49 (16) | 6 / 44 | $20.42 ($20.55 + $-0.13) | **0** ($0.00) | 65.3% |
| Baseline: keep $100 in XRP | $57.58 | -42.42 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
