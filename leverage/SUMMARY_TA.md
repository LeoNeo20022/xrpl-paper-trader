<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-31T03:42:36+00:00 at $0.7690. 1h trend now: **down**, RSI(14) 66.99 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 55 (16) | **-15.64** | -25.49 (42.8%), low -15.92 | 0 | **-31.27** | -50.98 (42.8%), low -31.84 | 0 | **-156.37** | -254.91 (42.8%), low -159.18 | 0 |
| `lev_ta_5x` (5x) | SHORT | 55 (16) | **-34.03** | -55.43 (78.0%), low -34.36 | 0 | **-68.06** | -110.86 (78.0%), low -68.72 | 0 | **-340.28** | -554.29 (78.0%), low -343.59 | 0 |

Keep $50 / $100 / $500 in XRP: -20.30 / -40.59 / -202.96.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$68.73** | -31.27 | **+9.32** | SHORT (0.76632 / 0.7771 / 0.74475 / 1.14376) | 55 (16) | 8 / 48 | $9.81 ($9.87 + $-0.06) | **0** ($0.00) | 42.8% |
| `lev_ta_5x` (5x) | **$31.94** | -68.06 | **-27.46** | SHORT (0.76632 / 0.7771 / 0.74475 / 0.915) | 55 (16) | 8 / 48 | $21.70 ($21.80 + $-0.11) | **0** ($0.00) | 78.0% |
| Baseline: keep $100 in XRP | $59.41 | -40.59 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
