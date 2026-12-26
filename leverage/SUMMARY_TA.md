<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-26T06:42:45+00:00 at $0.8041. 1h trend now: **up**, RSI(14) 39.51 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | LONG | 53 (16) | **-13.32** | -23.01 (38.6%), low -13.44 | 0 | **-26.64** | -46.02 (38.6%), low -26.88 | 0 | **-133.19** | -230.11 (38.6%), low -134.38 | 0 |
| `lev_ta_5x` (5x) | LONG | 53 (16) | **-31.14** | -52.36 (73.7%), low -31.29 | 0 | **-62.28** | -104.72 (73.7%), low -62.58 | 0 | **-311.39** | -523.62 (73.7%), low -312.92 | 0 |

Keep $50 / $100 / $500 in XRP: -18.94 / -37.88 / -189.40.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$73.36** | -26.64 | **+11.24** | LONG (0.8034 / 0.79279 / 0.82462 / 0.40372) | 53 (16) | 8 / 46 | $9.53 ($9.58 + $-0.05) | **0** ($0.00) | 38.6% |
| `lev_ta_5x` (5x) | **$37.72** | -62.28 | **-24.40** | LONG (0.8034 / 0.79279 / 0.82462 / 0.64595) | 53 (16) | 8 / 46 | $21.35 ($21.45 + $-0.10) | **0** ($0.00) | 73.7% |
| Baseline: keep $100 in XRP | $62.12 | -37.88 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
