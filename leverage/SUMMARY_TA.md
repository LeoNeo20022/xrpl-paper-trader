<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-23T15:33:58+00:00 at $0.7581. 1h trend now: **down**, RSI(14) 45.32 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 51 (16) | **-10.03** | -20.81 (34.9%), low -11.24 | 0 | **-20.07** | -41.62 (34.9%), low -22.47 | 0 | **-100.33** | -208.10 (34.9%), low -112.37 | 0 |
| `lev_ta_5x` (5x) | SHORT | 51 (16) | **-26.53** | -49.33 (69.4%), low -28.26 | 0 | **-53.07** | -98.66 (69.4%), low -56.52 | 0 | **-265.34** | -493.30 (69.4%), low -282.59 | 0 |

Keep $50 / $100 / $500 in XRP: -20.72 / -41.43 / -207.17.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$79.93** | -20.07 | **+21.37** | SHORT (0.76512 / 0.77668 / 0.742 / 1.14197) | 51 (16) | 6 / 46 | $9.21 ($9.28 + $-0.07) | **0** ($0.00) | 34.9% |
| `lev_ta_5x` (5x) | **$46.93** | -53.07 | **-11.63** | SHORT (0.76512 / 0.77668 / 0.742 / 0.91357) | 51 (16) | 6 / 46 | $20.91 ($21.04 + $-0.13) | **0** ($0.00) | 69.4% |
| Baseline: keep $100 in XRP | $58.57 | -41.43 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
