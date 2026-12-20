<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-20T20:06:46+00:00 at $0.7878. 1h trend now: **up**, RSI(14) 52.62 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | LONG | 47 (16) | **-6.17** | -15.77 (26.5%), low -6.20 | 0 | **-12.35** | -31.54 (26.5%), low -12.39 | 0 | **-61.74** | -157.70 (26.5%), low -61.97 | 0 |
| `lev_ta_5x` (5x) | LONG | 47 (16) | **-20.26** | -41.37 (58.2%), low -20.30 | 0 | **-40.52** | -82.73 (58.2%), low -40.59 | 0 | **-202.58** | -413.67 (58.2%), low -202.97 | 0 |

Keep $50 / $100 / $500 in XRP: -19.57 / -39.14 / -195.70.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$87.65** | -12.35 | **+26.79** | LONG (0.7905 / 0.78056 / 0.81037 / 0.39723) | 47 (16) | 5 / 43 | $8.54 ($8.61 + $-0.07) | **0** ($0.00) | 26.5% |
| `lev_ta_5x` (5x) | **$59.48** | -40.52 | **-1.38** | LONG (0.7905 / 0.78056 / 0.81037 / 0.63557) | 47 (16) | 5 / 43 | $19.86 ($19.99 + $-0.12) | **0** ($0.00) | 58.2% |
| Baseline: keep $100 in XRP | $60.86 | -39.14 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
