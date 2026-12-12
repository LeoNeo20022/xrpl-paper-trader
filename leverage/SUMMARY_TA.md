<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-12T10:33:17+00:00 at $0.7809. 1h trend now: **down**, RSI(14) 52.28 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | FLAT | 39 (14) | **-1.28** | -13.76 (23.1%), low -5.99 | 0 | **-2.56** | -27.53 (23.1%), low -11.98 | 0 | **-12.82** | -137.63 (23.1%), low -59.88 | 0 |
| `lev_ta_5x` (5x) | FLAT | 39 (14) | **-10.55** | -36.87 (51.9%), low -15.80 | 0 | **-21.10** | -73.74 (51.9%), low -31.60 | 0 | **-105.51** | -368.71 (51.9%), low -158.01 | 0 |

Keep $50 / $100 / $500 in XRP: -19.84 / -39.67 / -198.37.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$97.44** | -2.56 | **+37.11** | FLAT | 39 (14) | 3 / 36 | $7.06 ($7.08 + $-0.01) | **0** ($0.00) | 23.1% |
| `lev_ta_5x` (5x) | **$78.90** | -21.10 | **+18.57** | FLAT | 39 (14) | 3 / 36 | $16.91 ($16.93 + $-0.02) | **0** ($0.00) | 51.9% |
| Baseline: keep $100 in XRP | $60.33 | -39.67 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
