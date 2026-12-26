<!-- LEVERAGE-TA-BEGIN -->
## Separate line: TA long/short on leverage, paper perpetual futures (`lev_ta_2x`, `lev_ta_5x`, PAPER-NOT-REAL)

Started **2026-10-26T16:15:00+00:00** at **$1.2938**, $100 paper each, not in the $300 total. Last update 2026-12-26T07:12:44+00:00 at $0.8012. 1h trend now: **up**, RSI(14) 39.12 (prices `binance_spot_data_api`, funding `okx_proxy`).

### $50 / $100 / $500 side by side (`_50` / `_500` lines are the same strategy with $50 / $500; profit after fees + funding; worst drawdown = biggest drop from a high; max loss = lowest value vs start)

| Line | Position | Trades (wins) | **$50: profit** | $50: worst drawdown, low | $50: liq. | **$100: profit** | $100: worst drawdown, low | $100: liq. | **$500: profit** | $500: worst drawdown, low | $500: liq. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | LONG | 53 (16) | **-13.58** | -23.20 (39.0%), low -13.63 | 0 | **-27.17** | -46.41 (39.0%), low -27.26 | 0 | **-135.84** | -232.03 (39.0%), low -136.29 | 0 |
| `lev_ta_5x` (5x) | LONG | 53 (16) | **-31.48** | -52.61 (74.0%), low -31.54 | 0 | **-62.96** | -105.22 (74.0%), low -63.08 | 0 | **-314.79** | -526.09 (74.0%), low -315.38 | 0 |

Keep $50 / $100 / $500 in XRP: -19.05 / -38.10 / -190.52.

### Details ($100 lines)

| Line | **Value (USD, if closed now)** | Change vs $100 | **vs keep $100 in XRP** | Position (entry / stop / target / liq) | Trades (wins) | Longs / shorts | Fees paid (trading + funding) | **Liquidations** | Max drawdown |
|---|---|---|---|---|---|---|---|---|---|
| `lev_ta_2x` (2x) | **$72.83** | -27.17 | **+10.94** | LONG (0.8034 / 0.79279 / 0.82462 / 0.40372) | 53 (16) | 8 / 46 | $9.53 ($9.58 + $-0.05) | **0** ($0.00) | 39.0% |
| `lev_ta_5x` (5x) | **$37.04** | -62.96 | **-24.85** | LONG (0.8034 / 0.79279 / 0.82462 / 0.64595) | 53 (16) | 8 / 46 | $21.35 ($21.45 + $-0.10) | **0** ($0.00) | 74.0% |
| Baseline: keep $100 in XRP | $61.90 | -38.10 | — | | | | $0.05 | 0 | |

- Rules: 1h trend = EMA50 vs EMA200 + price vs EMA200. Uptrend: long when RSI(14) turns up from under 40 or MACD crosses up. Downtrend: short when RSI turns down from over 60 or MACD crosses down. Unclear trend: flat. Stop 1.5x ATR(14), target 3x ATR, one position at a time, whole balance as isolated margin. Costs: market entry/stop 0.05% taker + 0.05% slippage, target 0.02% maker, 8-hourly funding (longs pay / shorts receive when positive), liquidation at 0.5% maintenance. Backtest: `leverage/backtest_ta_output.txt`.
<!-- LEVERAGE-TA-END -->
