# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2027-01-02T16:28:15+00:00** (UTC) · XRP/USD 0.7120 (bitstamp) · last discovery 2027-01-02T16:28:15+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$48.42** | **-51.58** | $4.21 | 5 / $44.21 | $-45.55 | $-5.79 | 49 / 97 (34%) | 151 (146) | -6.13 | -5.47 | 68.01 | -10.02 | $14.92 (0.42670) | 1.0 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$52.13** | **-47.87** | $8.04 | 5 / $44.09 | $-41.67 | $-5.91 | 49 / 107 (31%) | 161 (156) | -2.57 | -5.67 | 73.23 | -4.81 | $16.79 (0.50160) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$31.54** | **-68.46** | $1.82 | 3 / $29.73 | $-67.16 | $-0.27 | 186 / 464 (29%) | 653 (650) | -63.18 | -0.38 | 44.30 | -33.73 | $70.90 (1.97257) | 0.6 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$28.45** | **-71.55** | $9.17 | 2 / $19.28 | $-70.06 | $-0.72 | 142 / 271 (34%) | 415 (413) | -42.04 | -0.32 | 39.96 | -38.14 | $43.51 (1.38620) | 0.4 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 123.76 | +45.65 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$63.53** | **-36.47** | $5.37 | 6 / $58.16 | $-33.71 | $-1.84 | 127 / 172 (42%) | 305 (299) | -19.80 | -0.97 | 89.23 | +11.13 | $41.49 (1.64007) | 1.2 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$55.56** | **-44.44** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.005243 XRP/tx = max(0.00002, live open-ledger fee 0.005243), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2027-01-02T09:24 | $10.00 | 0.99 | 0.99 @ 7.1h | 0.98 |  |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.89 | 0.99 @ 9.0h | 0.89 | only 49% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.69 | 1.00 @ 8.6h | 0.69 | only 27% of LP burned (liquidity can be pulled) |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.98 | 1.00 @ 0.6h | 0.98 |  |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 1.04 | 1.08 @ 34.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2027-01-02T16:28 | $10.00 | 1.00 | – | – |  |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T15:56 | $10.00 | 0.98 | 1.00 @ 6.0h | 0.98 |  |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.89 | 0.99 @ 9.0h | 0.89 | only 49% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.69 | 1.00 @ 8.6h | 0.69 | only 27% of LP burned (liquidity can be pulled) |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 1.04 | 1.08 @ 34.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |

### scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [SIGMA](https://xrpl.to/token/rfKYWZ84fm9eVEdoTcsQCo1WdqMPyaUF5z-5349474D41000000000000000000000000000000) | 2027-01-02T16:28 | $10.00 | 1.00 | – | – |  |
| [$max](https://xrpl.to/token/rDAgpQSwp41PCrG7LyqxtAxbvssFM7rH6d-246D617800000000000000000000000000000000) | 2027-01-02T16:28 | $10.00 | 1.00 | – | – | top-10 holders own 32% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2027-01-02T16:28 | $10.00 | 1.00 | – | – |  |

### slow_scalp — open positions (2)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2027-01-02T02:18 | $10.00 | 1.00 | 1.02 @ 7.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.92% <= 2.0% |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T21:54 | $10.00 | 0.98 | 1.00 @ 0.2h | 0.98 |  | slow_scalp: new/top-15 trending, round trip 0.18% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [AmericaFirst](https://xrpl.to/token/r4GD2HMVKJWhfzvgHcUL6frneuUACAzqwo-416D657269636146697273740000000000000000) | 2027-01-02T16:28 | $10.00 | 1.00 | – | – | top-10 holders own 42% | dip_bounce: 51.1% below 24h high 2.10664e-07 XRP, age 322.7d |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2027-01-02T16:28 | $10.00 | 1.00 | – | – | only 27% of LP burned (liquidity can be pulled) | dip_bounce: 28.6% below 24h high 2.36867 XRP, age 807.7d |
| [BMT](https://xrpl.to/token/rE8dJChTgdF4GD84z8Ah5NoNbVvMTqRMLk-BMT) | 2027-01-02T02:18 | $10.00 | 1.01 | 1.07 @ 7.2h | 0.99 |  | dip_bounce: 45.7% below 24h high 0.000107747 XRP, age 705.6d |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | 2027-01-02T02:18 | $10.00 | 0.99 | 1.05 @ 7.1h | 0.98 | only 45% of LP burned (liquidity can be pulled) | dip_bounce: 38.6% below 24h high 0.00257518 XRP, age 1018.1d |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | 2027-01-01T21:54 | $10.00 | 0.97 | 0.99 @ 0.6h | 0.90 | top-10 holders own 42% | dip_bounce: 15.0% below 24h high 4.11919e-05 XRP, age 48.9d |
| [MEME](https://xrpl.to/token/rs98d8usUqkf9Wuww6MgMghSdQpvMmVFt4-4D454D4500000000000000000000000000000000) | 2027-01-01T16:31 | $10.00 | 0.99 | 0.99 @ 5.4h | 0.99 | top-10 holders own 33% | dip_bounce: 19.3% below 24h high 0.0004512 XRP, age 791.7d |

## How high do they run? (tracking only — no rule uses this)

1424 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 155 | 11% |
| ≥ +20% | 47 | 3% |
| ≥ +30% | 28 | 2% |
| ≥ +50% | 13 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.4h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 185 of 1424

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 56% (excl. AMM) | 8403 |
| [AmericaFirst](https://xrpl.to/token/r4GD2HMVKJWhfzvgHcUL6frneuUACAzqwo-416D657269636146697273740000000000000000) | SKIP_ENTRY | not new and not top trending | 3288 |
| [SHROOMIES](https://xrpl.to/token/r4M4TzSypz2gRdS86hTM7oFcSs6yRmEPKZ-5348524F4F4D4945530000000000000000000000) | SKIP_ENTRY | not new and not top trending | 4492 |
| [XMEME](https://xrpl.to/token/r4UPddYeGeZgDhSGPkooURsQtmGda4oYQW-584D454D45000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 390 XRP too low | 11243 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 51469 |
| [ZONK](https://xrpl.to/token/r68mfG1vqS4dNGowzsUq7iLJZC6W65BEJ-5A4F4E4B00000000000000000000000000000000) | FAIL_SAFETY | pool 1,627 XRP < 2,000 | 1627 |
| [STUCK1B](https://xrpl.to/token/r7gFqApDXxH7Vc6DkhyMchYep8mT9q8HJ-535455434B314200000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 66 XRP) | 33 |
| [POOL](https://xrpl.to/token/r9D5RhucFjzBmdXcwc68VRbG2EYr4zqJmF-504F4F4C00000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,500 XRP) | 1250 |
| [RDL](https://xrpl.to/token/r9xvnzUWZJpDu3NA6MKHmKhKJQTRqCRgu9-RDL) | SKIP_ENTRY | not new and not top trending | 3094 |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 79893 |
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | SKIP_ENTRY | not new and not top trending | 7562 |
| [LOVE](https://xrpl.to/token/rBQftsx8vp5ymLv9pJC188BDrZQdZKNYUW-4C4F564500000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 71% (excl. AMM) | 3332 |
| [RANGER](https://xrpl.to/token/rBcBTuR674xGmq8ee24PJxtsCYKwAHmHnH-52414E4745520000000000000000000000000000) | FAIL_SAFETY | pool 1,832 XRP < 2,000 | 1832 |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 60724 |
| [Kuromi](https://xrpl.to/token/rD1EiMJVQmLy8SNgCfZHpq3WkVJcM8mCgi-4B75726F6D690000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 690 XRP) | 345 |
| [Horizon](https://xrpl.to/token/rDKJWtrPqKiMBzK9FTVvebMVec7FJtJLx6-486F72697A6F6E00000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 481 XRP too low | 18446 |
| [CRAP](https://xrpl.to/token/rDpyFiCNn7m5Y4zqzP5W1bUUGG4SEffnom-4352415000000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,355 XRP) | 1178 |
| [PERCY](https://xrpl.to/token/rE2HYC1jehXeE9x5ze7NLnSFmGRLAEwt3-5045524359000000000000000000000000000000) | FAIL_SAFETY | pool 1,725 XRP < 2,000 | 1725 |
| [BMT](https://xrpl.to/token/rE8dJChTgdF4GD84z8Ah5NoNbVvMTqRMLk-BMT) | SKIP_ENTRY | not new and not top trending | 4687 |
| [TIME](https://xrpl.to/token/rExSpmk2PAqxKRTT3mhjCrCpqVasBra5v8-54494D4500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 5947 |
| [HAPPY2027](https://xrpl.to/token/rGATq6d5iv6XyHKHthNgmgBaMCfnDhdD4i-4841505059323032370000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 67 XRP) | 33 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 64% (excl. AMM) | 5826 |
| [ANTISNIPE](https://xrpl.to/token/rGRdjXRFJLPxcobdLcLX5asp2iydyTkxH9-414E5449534E4950450000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 53 XRP) | 26 |
| [PIT](https://xrpl.to/token/rGkgUsUXCboKM5C3C8MrbLbVWhRqztULvn-PIT) | FAIL_SAFETY | pool too small (xrpl.to TVL 175 XRP) | 87 |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 3890 |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 45064 |
| [JANTHONY](https://xrpl.to/token/rKFYe23rmc5uZmQndDt8tagXBtYzkRZymX-4A414E54484F4E59000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 258 XRP) | 129 |
| [REAL](https://xrpl.to/token/rKVyXn1AhqMTvNA9hS6XkFjQNn2VE8Nz88-5245414C00000000000000000000000000000000) | FAIL_SAFETY | excluded tag: Scam | 4945 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 162369 |
| [RANGER](https://xrpl.to/token/rL51rnk6ZD72ZNbo6XZjqdztu739Sit8cc-52414E4745520000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 76 XRP) | 38 |
| [ROCK](https://xrpl.to/token/rM2LZ53PobDBpEWZJp9cCAZhViRyy1TbyL-524F434B00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 70% (excl. AMM) | 3318 |
| [XRPLOL](https://xrpl.to/token/rMDfsTapNvFSo7irSe6gYpPmYj3EjqbcqF-5852504C4F4C0000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 407 XRP too low | 14115 |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 8557 |
| [Elbicho](https://xrpl.to/token/rN9oBfU52ypLAH7LwDdj3EUtWPd2T3fDyC-456C626963686F00000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 157 XRP) | 79 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 55% (excl. AMM) | 4635 |
| [HONEY](https://xrpl.to/token/rNa4hZ4kfPwEdN5gSbbNr33aSpyF5ZjzDm-484F4E4559000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 7449 |
| [XYZ](https://xrpl.to/token/rU5nUwkBUPx3MFPQSHmMnr9S9yg4g8cKLc-XYZ) | SKIP_ENTRY | not new and not top trending | 3973 |
| [SCHWEPE](https://xrpl.to/token/rUQXurByxmKni4aLpuWMYMxxV5GWT1Azw2-5343485745504500000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 318 XRP too low | 14499 |
| [XPM](https://xrpl.to/token/rXPMxBeefHGxx2K7g5qmmWq3gFsgawkoa-XPM) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 221784 |
| [BCHAMPGF](https://xrpl.to/token/ra61knT7xizNw47MU7zVdp7YahZreDYywG-424348414D504746000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,049 XRP) | 524 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
