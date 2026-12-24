<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-24T07:43:26+00:00 at $0.7891. 1h trend now: **unclear**, RSI(14) 67.45 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | FLAT | 52 (16) | **-11.94** | -21.51 (36.1%), low -11.94 | 0 | **-23.87** | -43.02 (36.1%), low -23.87 | 0 | **-119.37** | -215.10 (36.1%), low -119.37 | 0 |
| `lev_ta_5x` (5x) | FLAT | 52 (16) | **-29.26** | -50.33 (70.8%), low -29.26 | 0 | **-58.52** | -100.67 (70.8%), low -58.52 | 0 | **-292.62** | -503.33 (70.8%), low -292.62 | 0 |

Keep $50 / $100 / $500 in XRP: -19.52 / -39.04 / -195.20.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$76.13** | -23.87 | **+15.17** | FLAT | 52 (16) | 6 / 46 | $9.27 ($9.36 + $-0.09) | **0** ($0.00) | 36.1% |
| `lev_ta_5x` (5x) | **$41.48** | -58.52 | **-19.48** | FLAT | 52 (16) | 6 / 46 | $21.00 ($21.15 + $-0.15) | **0** ($0.00) | 70.8% |
| Baseline: keep $100 in XRP | $60.96 | -39.04 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
