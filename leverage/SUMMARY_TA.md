<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-23T08:07:37+00:00 at $0.7750. 1h trend now: **unclear**, RSI(14) 59.95 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | FLAT | 51 (16) | **-10.64** | -20.21 (33.9%), low -10.64 | 0 | **-21.27** | -40.42 (33.9%), low -21.27 | 0 | **-106.37** | -202.10 (33.9%), low -106.37 | 0 |
| `lev_ta_5x` (5x) | FLAT | 51 (16) | **-27.40** | -48.47 (68.2%), low -27.40 | 0 | **-54.80** | -96.94 (68.2%), low -54.80 | 0 | **-274.00** | -484.70 (68.2%), low -274.00 | 0 |

Keep $50 / $100 / $500 in XRP: -20.06 / -40.13 / -200.64.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$78.73** | -21.27 | **+18.85** | FLAT | 51 (16) | 6 / 45 | $9.13 ($9.20 + $-0.07) | **0** ($0.00) | 33.9% |
| `lev_ta_5x` (5x) | **$45.20** | -54.80 | **-14.67** | FLAT | 51 (16) | 6 / 45 | $20.80 ($20.92 + $-0.13) | **0** ($0.00) | 68.2% |
| Baseline: keep $100 in XRP | $59.87 | -40.13 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
