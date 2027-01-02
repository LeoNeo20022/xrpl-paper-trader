# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2027-01-02T02:23:43+00:00** (UTC) · XRP/USD 0.7233 (bitstamp) · last discovery 2027-01-02T02:23:43+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$54.00** | **-46.00** | $1.61 | 6 / $52.39 | $-38.17 | $-7.61 | 49 / 95 (34%) | 150 (144) | +3.11 | -8.03 | 74.65 | -3.38 | $14.79 (0.36670) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$51.51** | **-48.49** | $2.99 | 5 / $48.52 | $-46.73 | $-1.48 | 48 / 107 (31%) | 160 (155) | -10.33 | +0.13 | 71.21 | -6.82 | $16.47 (0.48063) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$32.34** | **-67.66** | $2.80 | 3 / $29.54 | $-66.25 | $-0.46 | 183 / 461 (28%) | 647 (644) | -62.55 | -0.64 | 44.71 | -33.33 | $70.02 (1.78965) | 0.6 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$28.71** | **-71.29** | $9.17 | 2 / $19.55 | $-70.06 | $-0.45 | 142 / 271 (34%) | 415 (413) | -42.04 | -0.38 | 39.70 | -38.41 | $43.52 (1.38620) | 0.4 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 121.81 | +43.70 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$70.77** | **-29.23** | $3.35 | 7 / $67.42 | $-25.75 | $-2.58 | 127 / 169 (43%) | 303 (296) | -9.64 | -2.41 | 97.84 | +19.73 | $41.15 (1.57812) | 1.4 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$56.44** | **-43.56** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.92 | 0.99 @ 9.0h | 0.92 | only 49% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.79 | 1.00 @ 8.6h | 0.78 | only 27% of LP burned (liquidity can be pulled) |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.73 | 0.99 @ 9.2h | 0.73 | only 38% of LP burned (liquidity can be pulled); top-10 holders own 45% |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.98 | 1.00 @ 0.6h | 0.98 |  |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 1.04 | 1.08 @ 34.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-30T03:12 | $10.00 | 0.95 | 1.02 @ 32.5h | 0.95 |  |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | 2027-01-01T15:56 | $10.00 | 1.29 | 1.31 @ 10.4h | 0.95 | only 38% of LP burned (liquidity can be pulled) |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T15:56 | $10.00 | 0.98 | 1.00 @ 6.0h | 0.98 |  |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.92 | 0.99 @ 9.0h | 0.92 | only 49% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.79 | 1.00 @ 8.6h | 0.78 | only 27% of LP burned (liquidity can be pulled) |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 1.04 | 1.08 @ 34.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |

### scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2027-01-02T02:18 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 |  |
| [Schmeckles](https://xrpl.to/token/rPxw83ZP6thv7KmG5DpAW4cDW55DZRZ9wu-5363686D65636B6C657300000000000000000000) | 2027-01-02T02:18 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [TOTO](https://xrpl.to/token/r9sH6YEVRyg8uYaKfyk1EfH36Lfq7a8PUD-544F544F00000000000000000000000000000000) | 2027-01-02T02:18 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |

### slow_scalp — open positions (2)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2027-01-02T02:18 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.92% <= 2.0% |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T21:54 | $10.00 | 0.98 | 1.00 @ 0.2h | 0.98 |  | slow_scalp: new/top-15 trending, round trip 0.18% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (7)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [BMT](https://xrpl.to/token/rE8dJChTgdF4GD84z8Ah5NoNbVvMTqRMLk-BMT) | 2027-01-02T02:18 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 |  | dip_bounce: 45.7% below 24h high 0.000107747 XRP, age 705.6d |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | 2027-01-02T02:18 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | only 45% of LP burned (liquidity can be pulled) | dip_bounce: 38.6% below 24h high 0.00257518 XRP, age 1018.1d |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | 2027-01-02T02:18 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 | only 25% of LP burned (liquidity can be pulled) | dip_bounce: 28.0% below 24h high 6.1e-05 XRP, age 709.1d |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2027-01-02T02:18 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | only 38% of LP burned (liquidity can be pulled); top-10 holders own 44% | dip_bounce: 27.7% below 24h high 0.127214 XRP, age 609.4d |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | 2027-01-01T21:54 | $10.00 | 0.91 | 0.99 @ 0.6h | 0.90 | top-10 holders own 42% | dip_bounce: 15.0% below 24h high 4.11919e-05 XRP, age 48.9d |
| [MEME](https://xrpl.to/token/rs98d8usUqkf9Wuww6MgMghSdQpvMmVFt4-4D454D4500000000000000000000000000000000) | 2027-01-01T16:31 | $10.00 | 0.99 | 0.99 @ 5.4h | 0.99 | top-10 holders own 33% | dip_bounce: 19.3% below 24h high 0.0004512 XRP, age 791.7d |
| [FFT](https://xrpl.to/token/rDD2DfVPX8diDYJSWh9gugzNVcEehQLt6a-FFT) | 2027-01-01T15:56 | $10.00 | 0.97 | 0.98 @ 6.5h | 0.97 | top-10 holders own 45% | dip_bounce: 33.5% below 24h high 6.44258e-08 XRP, age 612.0d |

## How high do they run? (tracking only — no rule uses this)

1420 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 155 | 11% |
| ≥ +20% | 47 | 3% |
| ≥ +30% | 28 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.3h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 182 of 1420

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 133 XRP too low | 8329 |
| [XRPNOMICS](https://xrpl.to/token/r38o5rKYgTUg5Dgu2pDsC1xkroMbpivGJj-5852504E4F4D4943530000000000000000000000) | FAIL_SAFETY | top-10 holders own 55% (excl. AMM) | 3643 |
| [AmericaFirst](https://xrpl.to/token/r4GD2HMVKJWhfzvgHcUL6frneuUACAzqwo-416D657269636146697273740000000000000000) | SKIP_ENTRY | not new and not top trending | 4205 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 51322 |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | SKIP_ENTRY | not new and not top trending | 6130 |
| [ZONK](https://xrpl.to/token/r68mfG1vqS4dNGowzsUq7iLJZC6W65BEJ-5A4F4E4B00000000000000000000000000000000) | FAIL_SAFETY | pool 1,872 XRP < 2,000 | 1872 |
| [STUCK1B](https://xrpl.to/token/r7gFqApDXxH7Vc6DkhyMchYep8mT9q8HJ-535455434B314200000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 68 XRP) | 34 |
| [POOL](https://xrpl.to/token/r9D5RhucFjzBmdXcwc68VRbG2EYr4zqJmF-504F4F4C00000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,620 XRP) | 1310 |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 27506 |
| [CTO](https://xrpl.to/token/r9iqQZxhnVpqZj29jUZaWFAvi6R4sjMu8Z-CTO) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,190 XRP) | 595 |
| [RDL](https://xrpl.to/token/r9xvnzUWZJpDu3NA6MKHmKhKJQTRqCRgu9-RDL) | SKIP_ENTRY | not new and not top trending | 3093 |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 80807 |
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | SKIP_ENTRY | not new and not top trending | 7648 |
| [RANGER](https://xrpl.to/token/rBcBTuR674xGmq8ee24PJxtsCYKwAHmHnH-52414E4745520000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,314 XRP) | 657 |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 60797 |
| [FFT](https://xrpl.to/token/rDD2DfVPX8diDYJSWh9gugzNVcEehQLt6a-FFT) | SKIP_ENTRY | not new and not top trending | 4015 |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 179648 |
| [Horizon](https://xrpl.to/token/rDKJWtrPqKiMBzK9FTVvebMVec7FJtJLx6-486F72697A6F6E00000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 442 XRP too low | 18401 |
| [CRAP](https://xrpl.to/token/rDpyFiCNn7m5Y4zqzP5W1bUUGG4SEffnom-4352415000000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,495 XRP) | 1247 |
| [PERCY](https://xrpl.to/token/rE2HYC1jehXeE9x5ze7NLnSFmGRLAEwt3-5045524359000000000000000000000000000000) | FAIL_SAFETY | pool 1,825 XRP < 2,000 | 1825 |
| [BMT](https://xrpl.to/token/rE8dJChTgdF4GD84z8Ah5NoNbVvMTqRMLk-BMT) | SKIP_ENTRY | not new and not top trending | 4624 |
| [TIME](https://xrpl.to/token/rExSpmk2PAqxKRTT3mhjCrCpqVasBra5v8-54494D4500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6224 |
| [HAPPY2027](https://xrpl.to/token/rGATq6d5iv6XyHKHthNgmgBaMCfnDhdD4i-4841505059323032370000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 67 XRP) | 33 |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 205371 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 65% (excl. AMM) | 5895 |
| [ANTISNIPE](https://xrpl.to/token/rGRdjXRFJLPxcobdLcLX5asp2iydyTkxH9-414E5449534E4950450000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 59 XRP) | 29 |
| [PIT](https://xrpl.to/token/rGkgUsUXCboKM5C3C8MrbLbVWhRqztULvn-PIT) | FAIL_SAFETY | pool too small (xrpl.to TVL 168 XRP) | 84 |
| [GENESIS](https://xrpl.to/token/rJ3QYZZKrx42JePEWgQPdWm927jrDtp1V7-47454E4553495300000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,833 XRP) | 916 |
| [MOUSE](https://xrpl.to/token/rJevHGVUzAUPSGxiECgqcNVNVjRkTBWD7T-4D4F555345000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6229 |
| [OAR](https://xrpl.to/token/rJf7VZxBt6g2rBTan6uve89U8PRzSUy8bS-4F41520000000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 76% (excl. AMM) | 8632 |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 9167 |
| [JANTHONY](https://xrpl.to/token/rKFYe23rmc5uZmQndDt8tagXBtYzkRZymX-4A414E54484F4E59000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 213 XRP) | 106 |
| [REAL](https://xrpl.to/token/rKVyXn1AhqMTvNA9hS6XkFjQNn2VE8Nz88-5245414C00000000000000000000000000000000) | FAIL_SAFETY | excluded tag: Scam | 5014 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 162415 |
| [RANGER](https://xrpl.to/token/rL51rnk6ZD72ZNbo6XZjqdztu739Sit8cc-52414E4745520000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 81 XRP) | 40 |
| [ROCK](https://xrpl.to/token/rM2LZ53PobDBpEWZJp9cCAZhViRyy1TbyL-524F434B00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 71% (excl. AMM) | 3483 |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 8654 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 54% (excl. AMM) | 4372 |
| [HONEY](https://xrpl.to/token/rNa4hZ4kfPwEdN5gSbbNr33aSpyF5ZjzDm-484F4E4559000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 7425 |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 2192 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
