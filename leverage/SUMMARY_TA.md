<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-27T15:32:31+00:00 at $0.8053. 1h trend now: **up**, RSI(14) 47.66 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | LONG | 53 (16) | **-13.22** | -23.88 (40.1%), low -14.31 | 0 | **-26.45** | -47.76 (40.1%), low -28.62 | 0 | **-132.23** | -238.81 (40.1%), low -143.08 | 0 |
| `lev_ta_5x` (5x) | LONG | 53 (16) | **-31.01** | -53.48 (75.2%), low -32.41 | 0 | **-62.03** | -106.96 (75.2%), low -64.82 | 0 | **-310.15** | -534.82 (75.2%), low -324.11 | 0 |

Keep $50 / $100 / $500 in XRP: -18.89 / -37.79 / -188.94.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$73.56** | -26.45 | **+11.34** | LONG (0.8034 / 0.79279 / 0.82462 / 0.40386) | 53 (16) | 8 / 46 | $9.56 ($9.58 + $-0.03) | **0** ($0.00) | 40.1% |
| `lev_ta_5x` (5x) | **$37.97** | -62.03 | **-24.24** | LONG (0.8034 / 0.79279 / 0.82462 / 0.64609) | 53 (16) | 8 / 46 | $21.38 ($21.45 + $-0.07) | **0** ($0.00) | 75.2% |
| Baseline: keep $100 in XRP | $62.21 | -37.79 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
