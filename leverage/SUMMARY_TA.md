<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-08T00:28:14+00:00 at $0.7881. 1h trend now: **down**, RSI(14) 51.44 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 36 (13) | **+0.76** | -12.32 (20.7%), low -5.99 | 0 | **+1.52** | -24.64 (20.7%), low -11.98 | 0 | **+7.62** | -123.22 (20.7%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | SHORT | 36 (13) | **-5.61** | -32.97 (46.4%), low -14.07 | 0 | **-11.22** | -65.95 (46.4%), low -28.13 | 0 | **-56.11** | -329.75 (46.4%), low -140.66 | 0 |

Keep $50 / $100 / $500 in XRP: -19.56 / -39.12 / -195.58.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$101.52** | +1.52 | **+40.64** | SHORT (0.8017 / 0.82044 / 0.76421 / 1.19643) | 36 (13) | 3 / 34 | $6.67 ($6.64 + $0.02) | **0** ($0.00) | 20.7% |
| `lev_ta_5x` (5x) | **$88.78** | -11.22 | **+27.89** | SHORT (0.8017 / 0.82044 / 0.76421 / 0.95712) | 36 (13) | 3 / 34 | $16.09 ($16.03 + $0.05) | **0** ($0.00) | 46.4% |
| Baseline: keep $100 in XRP | $60.88 | -39.12 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
