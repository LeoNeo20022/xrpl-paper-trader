<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2027-01-02T17:07:05+00:00 at $0.7098. 1h trend now: **down**, RSI(14) 25.55 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | SHORT | 57 (18) | **-12.04** | -25.49 (42.8%), low -15.92 | 0 | **-24.07** | -50.98 (42.8%), low -31.84 | 0 | **-120.36** | -254.91 (42.8%), low -159.18 | 0 |
| `lev_ta_5x` (5x) | SHORT | 57 (18) | **-29.68** | -55.43 (78.0%), low -34.36 | 0 | **-59.36** | -110.86 (78.0%), low -68.72 | 0 | **-296.80** | -554.29 (78.0%), low -343.59 | 0 |

Keep $50 / $100 / $500 in XRP: -22.58 / -45.17 / -225.83.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$75.93** | -24.07 | **+21.09** | SHORT (0.70875 / 0.71785 / 0.69053 / 1.05783) | 57 (18) | 8 / 50 | $10.01 ($10.07 + $-0.06) | **0** ($0.00) | 42.8% |
| `lev_ta_5x` (5x) | **$40.64** | -59.36 | **-14.19** | SHORT (0.70875 / 0.71785 / 0.69053 / 0.84626) | 57 (18) | 8 / 50 | $21.96 ($22.07 + $-0.11) | **0** ($0.00) | 78.0% |
| Baseline: keep $100 in XRP | $54.83 | -45.17 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
