<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-26T13:47:01+00:00 at $0.8058. 1h trend now: **up**, RSI(14) 43.44 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | LONG | 53 (16) | **-13.17** | -23.43 (39.3%), low -13.86 | 0 | **-26.34** | -46.87 (39.3%), low -27.72 | 0 | **-131.68** | -234.34 (39.3%), low -138.61 | 0 |
| `lev_ta_5x` (5x) | LONG | 53 (16) | **-30.94** | -52.91 (74.4%), low -31.84 | 0 | **-61.89** | -105.81 (74.4%), low -63.67 | 0 | **-309.44** | -529.07 (74.4%), low -318.36 | 0 |

Keep $50 / $100 / $500 in XRP: -18.87 / -37.75 / -188.75.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$73.66** | -26.34 | **+11.41** | LONG (0.8034 / 0.79279 / 0.82462 / 0.40376) | 53 (16) | 8 / 46 | $9.54 ($9.58 + $-0.05) | **0** ($0.00) | 39.3% |
| `lev_ta_5x` (5x) | **$38.11** | -61.89 | **-24.14** | LONG (0.8034 / 0.79279 / 0.82462 / 0.64599) | 53 (16) | 8 / 46 | $21.36 ($21.45 + $-0.09) | **0** ($0.00) | 74.4% |
| Baseline: keep $100 in XRP | $62.25 | -37.75 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
