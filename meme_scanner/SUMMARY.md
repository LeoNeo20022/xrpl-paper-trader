# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2027-01-01T22:09:14+00:00** (UTC) · XRP/USD 0.7368 (bitstamp) · last discovery 2027-01-01T22:09:14+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$60.14** | **-39.86** | $1.61 | 6 / $58.53 | $-38.17 | $-1.47 | 49 / 95 (34%) | 150 (144) | +3.11 | -1.02 | 81.63 | +3.59 | $14.80 (0.36670) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$53.10** | **-46.90** | $2.99 | 5 / $50.11 | $-46.73 | $+0.11 | 48 / 107 (31%) | 160 (155) | -10.33 | +1.07 | 72.07 | -5.96 | $16.47 (0.48063) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$33.38** | **-66.62** | $23.45 | 1 / $9.93 | $-65.62 | $-0.07 | 183 / 460 (28%) | 644 (643) | -61.92 | -0.10 | 45.30 | -32.73 | $69.75 (1.74605) | 0.2 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$32.32** | **-67.68** | $3.24 | 3 / $29.08 | $-66.00 | $-0.92 | 142 / 269 (35%) | 414 (411) | -37.19 | -1.00 | 43.86 | -34.24 | $43.36 (1.35350) | 0.6 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 119.59 | +41.49 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$73.18** | **-26.82** | $5.23 | 7 / $67.94 | $-23.90 | $-2.06 | 125 / 167 (43%) | 299 (292) | -8.42 | -2.06 | 99.32 | +21.22 | $40.51 (1.49092) | 1.4 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$57.49** | **-42.51** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.005305 XRP/tx = max(0.00002, live open-ledger fee 0.005305), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.98 | 0.99 @ 9.0h | 0.98 | only 49% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.93 | 1.00 @ 8.6h | 0.93 | only 27% of LP burned (liquidity can be pulled) |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.95 | 0.99 @ 9.2h | 0.95 | only 38% of LP burned (liquidity can be pulled); top-10 holders own 45% |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.99 | 1.00 @ 0.6h | 0.99 |  |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 1.08 | 1.08 @ 34.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-30T03:12 | $10.00 | 0.99 | 1.02 @ 32.5h | 0.99 |  |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | 2027-01-01T15:56 | $10.00 | 1.10 | 1.10 @ 6.0h | 0.95 | only 38% of LP burned (liquidity can be pulled) |
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T15:56 | $10.00 | 1.00 | 1.00 @ 6.0h | 1.00 |  |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.98 | 0.99 @ 9.0h | 0.98 | only 49% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.93 | 1.00 @ 8.6h | 0.93 | only 27% of LP burned (liquidity can be pulled) |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 1.08 | 1.08 @ 34.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |

### scalp — open positions (1)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2027-01-01T21:54 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | top-10 holders own 32% |

### slow_scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | 2027-01-01T21:54 | $10.00 | 1.00 | 1.00 @ 0.2h | 1.00 |  | slow_scalp: new/top-15 trending, round trip 0.18% <= 2.0% |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2027-01-01T15:56 | $10.00 | 0.98 | 0.98 @ 0.3h | 0.98 | only 49% of LP burned (liquidity can be pulled); top-10 holders own 32% | slow_scalp: new/top-15 trending, round trip 1.73% <= 2.0% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2027-01-01T00:24 | $10.00 | 0.95 | 0.99 @ 15.7h | 0.95 | only 39% of LP burned (liquidity can be pulled); top-10 holders own 45% | slow_scalp: new/top-15 trending, round trip 1.19% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (7)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | 2027-01-01T21:54 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | top-10 holders own 42% | dip_bounce: 15.0% below 24h high 4.11919e-05 XRP, age 48.9d |
| [MEME](https://xrpl.to/token/rs98d8usUqkf9Wuww6MgMghSdQpvMmVFt4-4D454D4500000000000000000000000000000000) | 2027-01-01T16:31 | $10.00 | 0.99 | 0.99 @ 5.4h | 0.99 | top-10 holders own 33% | dip_bounce: 19.3% below 24h high 0.0004512 XRP, age 791.7d |
| [FFT](https://xrpl.to/token/rDD2DfVPX8diDYJSWh9gugzNVcEehQLt6a-FFT) | 2027-01-01T15:56 | $10.00 | 0.98 | 0.98 @ 6.1h | 0.97 | top-10 holders own 45% | dip_bounce: 33.5% below 24h high 6.44258e-08 XRP, age 612.0d |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.97 | 1.02 @ 9.2h | 0.97 |  | dip_bounce: 16.8% below 24h high 1.15512e-06 XRP, age 570.9d |
| [$max](https://xrpl.to/token/rDAgpQSwp41PCrG7LyqxtAxbvssFM7rH6d-246D617800000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 1.05 | 1.05 @ 14.7h | 0.98 | top-10 holders own 31% | dip_bounce: 16.7% below 24h high 2.32851e-05 XRP, age 808.3d |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2027-01-01T07:22 | $10.00 | 0.92 | 0.98 @ 0.6h | 0.92 |  | dip_bounce: 15.7% below 24h high 0.000165127 XRP, age 432.5d |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2027-01-01T07:22 | $10.00 | 0.94 | 1.00 @ 9.2h | 0.94 | only 25% of LP burned (liquidity can be pulled); top-10 holders own 36% | dip_bounce: 15.1% below 24h high 1.92384e-06 XRP, age 464.0d |

## How high do they run? (tracking only — no rule uses this)

1412 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 153 | 11% |
| ≥ +20% | 45 | 3% |
| ≥ +30% | 27 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.3h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 177 of 1412

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 111 XRP too low | 8291 |
| [XRPNOMICS](https://xrpl.to/token/r38o5rKYgTUg5Dgu2pDsC1xkroMbpivGJj-5852504E4F4D4943530000000000000000000000) | FAIL_SAFETY | top-10 holders own 55% (excl. AMM) | 3644 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 51213 |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 40695 |
| [ZONK](https://xrpl.to/token/r68mfG1vqS4dNGowzsUq7iLJZC6W65BEJ-5A4F4E4B00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 56% (excl. AMM) | 2025 |
| [STUCK1B](https://xrpl.to/token/r7gFqApDXxH7Vc6DkhyMchYep8mT9q8HJ-535455434B314200000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 76 XRP) | 38 |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 27436 |
| [TOTO](https://xrpl.to/token/r9sH6YEVRyg8uYaKfyk1EfH36Lfq7a8PUD-544F544F00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 19537 |
| [RANGER](https://xrpl.to/token/rBcBTuR674xGmq8ee24PJxtsCYKwAHmHnH-52414E4745520000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 58 XRP) | 29 |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 305 XRP too low | 61243 |
| [FFT](https://xrpl.to/token/rDD2DfVPX8diDYJSWh9gugzNVcEehQLt6a-FFT) | SKIP_ENTRY | not new and not top trending | 4033 |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 179249 |
| [HAPPY2027](https://xrpl.to/token/rGATq6d5iv6XyHKHthNgmgBaMCfnDhdD4i-4841505059323032370000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 70 XRP) | 35 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 65% (excl. AMM) | 5923 |
| [ANTISNIPE](https://xrpl.to/token/rGRdjXRFJLPxcobdLcLX5asp2iydyTkxH9-414E5449534E4950450000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [PIT](https://xrpl.to/token/rGkgUsUXCboKM5C3C8MrbLbVWhRqztULvn-PIT) | FAIL_SAFETY | pool too small (xrpl.to TVL 232 XRP) | 116 |
| [GENESIS](https://xrpl.to/token/rJ3QYZZKrx42JePEWgQPdWm927jrDtp1V7-47454E4553495300000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,015 XRP) | 1008 |
| [MOUSE](https://xrpl.to/token/rJevHGVUzAUPSGxiECgqcNVNVjRkTBWD7T-4D4F555345000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6396 |
| [OAR](https://xrpl.to/token/rJf7VZxBt6g2rBTan6uve89U8PRzSUy8bS-4F41520000000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 76% (excl. AMM) | 8817 |
| [JANTHONY](https://xrpl.to/token/rKFYe23rmc5uZmQndDt8tagXBtYzkRZymX-4A414E54484F4E59000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 212 XRP) | 106 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 162314 |
| [RANGER](https://xrpl.to/token/rL51rnk6ZD72ZNbo6XZjqdztu739Sit8cc-52414E4745520000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 90 XRP) | 45 |
| [BXE](https://xrpl.to/token/rM1J2Mc2eCSFpCz5QXxhDG2KWkGQWgy87r-BXE) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,748 XRP) | 874 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 54% (excl. AMM) | 4476 |
| [HAMMER](https://xrpl.to/token/rNv5fwXjXni5HfHhdWNS7TvkGJaywgtcna-48414D4D45520000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 965 XRP) | 483 |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 2289 |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 61081 |
| [XPM](https://xrpl.to/token/rXPMxBeefHGxx2K7g5qmmWq3gFsgawkoa-XPM) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 221939 |
| [BCHAMPGF](https://xrpl.to/token/ra61knT7xizNw47MU7zVdp7YahZreDYywG-424348414D504746000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 736 XRP) | 368 |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | SKIP_ENTRY | not new and not top trending | 71646 |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 16221 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 59% (excl. AMM) | 44584 |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 240 XRP too low | 16288 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 142628 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60189 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 80526 |
| [PROMPTDEV](https://xrpl.to/token/rhNM8BV5WCzF2QBV9bjxid4aFZcFqpc2cc-50524F4D50544445560000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 75 XRP) | 37 |
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 110458 |
| [SPC](https://xrpl.to/token/rhnvCzgjfeK6Qabq7iTYcJc2h23483nriX-SPC) | FAIL_SAFETY | top-10 holders own 56% (excl. AMM) | 5832 |
| [CODED](https://xrpl.to/token/rnNErmg9xVmcxxNZUwivbJSH6i9GUwYPFj-434F444544000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 5375 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
