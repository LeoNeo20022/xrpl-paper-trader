<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-21T03:11:29+00:00 at $0.7680. 1h trend now: **unclear**, RSI(14) 35.49 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | FLAT | 49 (16) | **-8.30** | -17.88 (30.0%), low -8.30 | 0 | **-16.61** | -35.75 (30.0%), low -16.61 | 0 | **-83.03** | -178.76 (30.0%), low -83.03 | 0 |
| `lev_ta_5x` (5x) | FLAT | 49 (16) | **-23.82** | -44.89 (63.2%), low -23.82 | 0 | **-47.64** | -89.78 (63.2%), low -47.64 | 0 | **-238.20** | -448.91 (63.2%), low -238.20 | 0 |

Keep $50 / $100 / $500 in XRP: -20.33 / -40.67 / -203.35.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$83.39** | -16.61 | **+24.06** | FLAT | 49 (16) | 6 / 43 | $8.80 ($8.87 + $-0.07) | **0** ($0.00) | 30.0% |
| `lev_ta_5x` (5x) | **$52.36** | -47.64 | **-6.97** | FLAT | 49 (16) | 6 / 43 | $20.30 ($20.42 + $-0.12) | **0** ($0.00) | 63.2% |
| Baseline: keep $100 in XRP | $59.33 | -40.67 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
