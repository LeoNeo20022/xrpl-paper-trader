<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-20T23:34:38+00:00 at $0.7761. 1h trend now: **unclear**, RSI(14) 36.07 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | FLAT | 48 (16) | **-6.98** | -16.56 (27.8%), low -6.98 | 0 | **-13.97** | -33.11 (27.8%), low -13.97 | 0 | **-69.84** | -165.57 (27.8%), low -69.84 | 0 |
| `lev_ta_5x` (5x) | FLAT | 48 (16) | **-21.65** | -42.72 (60.1%), low -21.65 | 0 | **-43.30** | -85.44 (60.1%), low -43.30 | 0 | **-216.50** | -427.21 (60.1%), low -216.50 | 0 |

Keep $50 / $100 / $500 in XRP: -20.02 / -40.04 / -200.22.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$86.03** | -13.97 | **+26.08** | FLAT | 48 (16) | 5 / 43 | $8.63 ($8.70 + $-0.07) | **0** ($0.00) | 27.8% |
| `lev_ta_5x` (5x) | **$56.70** | -43.30 | **-3.26** | FLAT | 48 (16) | 5 / 43 | $20.02 ($20.14 + $-0.12) | **0** ($0.00) | 60.1% |
| Baseline: keep $100 in XRP | $59.96 | -40.04 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
