<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-30T21:06:16+00:00 at $0.7403. 1h trend now: **down**, RSI(14) 31.92 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 54 (16) | **-13.16** | -24.68 (41.4%), low -15.11 | 0 | **-26.32** | -49.36 (41.4%), low -30.21 | 0 | **-131.62** | -246.80 (41.4%), low -151.07 | 0 |
| `lev_ta_5x` (5x) | SHORT | 54 (16) | **-31.01** | -54.46 (76.6%), low -33.39 | 0 | **-62.01** | -108.93 (76.6%), low -66.79 | 0 | **-310.07** | -544.65 (76.6%), low -333.94 | 0 |

Keep $50 / $100 / $500 in XRP: -21.40 / -42.81 / -214.05.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$73.68** | -26.32 | **+16.49** | SHORT (0.75402 / 0.76285 / 0.73637 / 1.12553) | 54 (16) | 8 / 47 | $9.68 ($9.73 + $-0.05) | **0** ($0.00) | 41.4% |
| `lev_ta_5x` (5x) | **$37.99** | -62.01 | **-19.20** | SHORT (0.75402 / 0.76285 / 0.73637 / 0.90045) | 54 (16) | 8 / 47 | $21.53 ($21.63 + $-0.10) | **0** ($0.00) | 76.6% |
| Baseline: keep $100 in XRP | $57.19 | -42.81 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
