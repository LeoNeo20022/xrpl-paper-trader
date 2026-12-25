<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-25T15:34:28+00:00 at $0.8097. 1h trend now: **up**, RSI(14) 53.79 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | LONG | 52 (16) | **-12.72** | -22.42 (37.6%), low -12.85 | 0 | **-25.44** | -44.85 (37.6%), low -25.70 | 0 | **-127.20** | -224.25 (37.6%), low -128.51 | 0 |
| `lev_ta_5x` (5x) | LONG | 52 (16) | **-30.33** | -51.58 (72.6%), low -30.51 | 0 | **-60.65** | -103.15 (72.6%), low -61.01 | 0 | **-303.27** | -515.77 (72.6%), low -305.06 | 0 |

Keep $50 / $100 / $500 in XRP: -18.72 / -37.45 / -187.24.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$74.56** | -25.44 | **+12.01** | LONG (0.81681 / 0.80386 / 0.84271 / 0.41054) | 52 (16) | 7 / 46 | $9.36 ($9.43 + $-0.07) | **0** ($0.00) | 37.6% |
| `lev_ta_5x` (5x) | **$39.35** | -60.65 | **-23.21** | LONG (0.81681 / 0.80386 / 0.84271 / 0.65681) | 52 (16) | 7 / 46 | $21.13 ($21.25 + $-0.13) | **0** ($0.00) | 72.6% |
| Baseline: keep $100 in XRP | $62.55 | -37.45 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
