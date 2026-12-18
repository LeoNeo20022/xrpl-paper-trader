<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-18T02:03:08+00:00 at $0.7718. 1h trend now: **unclear**, RSI(14) 55.63 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 45 (16) | **-4.06** | -14.03 (23.6%), low -5.99 | 0 | **-8.12** | -28.06 (23.6%), low -11.98 | 0 | **-40.61** | -140.32 (23.6%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 45 (16) | **-16.44** | -38.27 (53.9%), low -17.20 | 0 | **-32.89** | -76.55 (53.9%), low -34.40 | 0 | **-164.44** | -382.73 (53.9%), low -172.02 | 0 |

Keep $50 / $100 / $500 in XRP: -20.19 / -40.38 / -201.88.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$91.88** | -8.12 | **+32.25** | SHORT (0.76202 / 0.77635 / 0.73336 / 1.13734) | 45 (16) | 3 / 43 | $8.21 ($8.25 + $-0.04) | **0** ($0.00) | 23.6% |
| `lev_ta_5x` (5x) | **$67.11** | -32.89 | **+7.49** | SHORT (0.76202 / 0.77635 / 0.73336 / 0.90987) | 45 (16) | 3 / 43 | $19.27 ($19.33 + $-0.06) | **0** ($0.00) | 53.9% |
| Baseline: keep $100 in XRP | $59.62 | -40.38 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
