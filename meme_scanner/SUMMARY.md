# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-08T00:44:56+00:00** (UTC) · XRP/USD 0.7840 (bitstamp) · last discovery 2026-12-08T00:44:56+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$57.58** | **-42.42** | $6.52 | 5 / $51.06 | $-48.29 | $+6.06 | 29 / 73 (28%) | 107 (102) | -11.38 | +6.05 | 73.45 | -4.58 | $9.83 (0.30230) | 1.0 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$50.29** | **-49.71** | $8.05 | 4 / $42.24 | $-51.69 | $+2.24 | 30 / 88 (25%) | 122 (118) | -16.21 | +0.05 | 64.15 | -13.88 | $11.71 (0.41592) | 0.8 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$62.49** | **-37.51** | $13.03 | 5 / $49.46 | $-36.24 | $-0.54 | 116 / 303 (28%) | 424 (419) | -28.24 | -0.59 | 79.71 | +1.68 | $44.70 (1.21133) | 1.0 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$45.32** | **-54.68** | $4.63 | 4 / $40.69 | $-54.67 | $+0.69 | 104 / 211 (33%) | 319 (315) | -23.81 | +0.31 | 57.81 | -20.30 | $32.74 (1.17929) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 112.39 | +34.29 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$82.95** | **-17.05** | $73.02 | 1 / $9.93 | $-16.18 | $-0.07 | 100 / 136 (42%) | 237 (236) | -0.80 | +0.21 | 105.81 | +27.71 | $30.42 (1.31385) | 0.2 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$61.17** | **-38.83** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [Tabby](https://xrpl.to/token/rsU4M9r6MZ6nhZZvFSiK8uWfq4hfz8188t-5461626279000000000000000000000000000000) | 2026-12-07T02:09 | $10.00 | 1.01 | 1.01 @ 22.5h | 1.00 |  |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | 2026-12-06T20:55 | $10.00 | 0.96 | 0.99 @ 0.1h | 0.96 | only 24% of LP burned (liquidity can be pulled) |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-06T20:55 | $10.00 | 1.01 | 1.06 @ 14.5h | 0.98 | top-10 holders own 31% |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-06T20:55 | $5.00 | 1.83 | 2.32 @ 5.8h | 0.98 |  |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-05T16:35 | $10.00 | 1.06 | 1.06 @ 56.1h | 0.99 | only 27% of LP burned (liquidity can be pulled) |

### plus5 — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-06T20:55 | $10.00 | 1.01 | 1.06 @ 14.5h | 0.98 | top-10 holders own 31% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-06T20:55 | $10.00 | 0.94 | 1.00 @ 0.6h | 0.94 |  |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-05T16:35 | $10.00 | 1.06 | 1.06 @ 56.1h | 0.99 | only 27% of LP burned (liquidity can be pulled) |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-05T16:35 | $10.00 | 0.99 | 1.02 @ 20.0h | 0.97 |  |

### scalp — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-08T00:39 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 |  |
| [589](https://xrpl.to/token/rfcasq9uRbvwcmLFvc4ti3j8Qt1CYCGgHz-589) | 2026-12-08T00:39 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-08T00:39 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | 2026-12-08T00:39 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | 2026-12-08T00:39 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | only 39% of LP burned (liquidity can be pulled) |

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | 2026-12-07T02:09 | $10.00 | 0.98 | 0.99 @ 0.6h | 0.98 | only 24% of LP burned (liquidity can be pulled) | slow_scalp: new/top-15 trending, round trip 0.75% <= 2.0% |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-07T02:09 | $10.00 | 1.03 | 1.08 @ 9.4h | 1.00 | top-10 holders own 31% | slow_scalp: new/top-15 trending, round trip 0.10% <= 2.0% |
| [Tabby](https://xrpl.to/token/rsU4M9r6MZ6nhZZvFSiK8uWfq4hfz8188t-5461626279000000000000000000000000000000) | 2026-12-07T02:09 | $10.00 | 1.01 | 1.01 @ 22.5h | 1.00 |  | slow_scalp: new/top-15 trending, round trip 0.00% <= 2.0% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-07T02:09 | $10.00 | 1.01 | 1.01 @ 22.6h | 0.99 | only 12% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.96% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (1)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [X](https://xrpl.to/token/ruxT12tH2mrccHFDjnjqWyGfAxYxYMHLA-5800000000000000000000000000000000000000) | 2026-12-07T11:27 | $10.00 | 1.02 | 1.02 @ 13.3h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 49% | dip_bounce: 23.8% below 24h high 0.000127416 XRP, age 696.5d |

## How high do they run? (tracking only — no rule uses this)

1031 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 129 | 13% |
| ≥ +20% | 40 | 4% |
| ≥ +30% | 24 | 2% |
| ≥ +50% | 11 | 1% |
| ≥ +100% | 3 | 0% |

Median peak **x1.00** · median hours to peak **3.6h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 149 of 1031

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 56% (excl. AMM) | 7499 |
| [CATVAX](https://xrpl.to/token/r3Dxjo8Atm6MqiJyaCXezSuktTzS9uKZ1i-4341545641580000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,426 XRP) | 713 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 62635 |
| [POOL](https://xrpl.to/token/r9D5RhucFjzBmdXcwc68VRbG2EYr4zqJmF-504F4F4C00000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,794 XRP) | 1397 |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 195 XRP too low | 27968 |
| [RED](https://xrpl.to/token/r9YQQHSo8iBonosLT8CTVpVcB1MF3Qz92C-RED) | FAIL_SAFETY | pool too small (xrpl.to TVL 663 XRP) | 332 |
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | SKIP_ENTRY | not new and not top trending | 8090 |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 60176 |
| [VOX](https://xrpl.to/token/rD9QSDQoVwytboACqyTTz4sQpn1xjdrQRE-VOX) | FAIL_SAFETY | pool too small (xrpl.to TVL 7 XRP) | 3 |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 184872 |
| [BRETTNESS](https://xrpl.to/token/rDPFYLoAYrREc87TLJW4WojF2chnZoHHze-42524554544E4553530000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,127 XRP) | 564 |
| [CRAP](https://xrpl.to/token/rDpyFiCNn7m5Y4zqzP5W1bUUGG4SEffnom-4352415000000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 3,032 XRP) | 1516 |
| [HOWEY](https://xrpl.to/token/rDyvo4dSVhZrVT7SNkxV4ynT5DiatDdQbk-484F574559000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,289 XRP) | 645 |
| [X589](https://xrpl.to/token/rEmMBNqUEq1uUmN6e8G6XoQHXBwFvZS75Q-5835383900000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 674 XRP) | 337 |
| [U589](https://xrpl.to/token/rG9D3yWvqA36r63KU2fqUdTNU9wWaz3GfZ-5535383900000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 796 XRP) | 398 |
| [XOX](https://xrpl.to/token/rGJbFqiLdh23e9WigQ5sxTfFqTENveLX21-XOX) | SKIP_ENTRY | not new and not top trending; 24h volume 385 XRP too low | 10548 |
| [AFFBAL](https://xrpl.to/token/rGu3gexApNkWR3ST7LW1mc1rZACXcxwcfi-41464642414C0000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,012 XRP) | 1006 |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 163 XRP too low | 41290 |
| [GUATE](https://xrpl.to/token/rKTG86wmEd8K5XC5X1dGpWzjdsF9WZWJrU-4755415445000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 53% (excl. AMM) | 15439 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 169915 |
| [CLOWN](https://xrpl.to/token/rLQL2sgpPupqST3pDK6EiMJhh8GtgMS18F-434C4F574E000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 426 XRP) | 213 |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,764 XRP) | 1382 |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 382 XRP too low | 45000 |
| [HIYO](https://xrpl.to/token/rU5wZyCbZ2WhT51SLDV12vUHtcsqJn9631-4849594F00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 53% (excl. AMM) | 5735 |
| [XPM](https://xrpl.to/token/rXPMxBeefHGxx2K7g5qmmWq3gFsgawkoa-XPM) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 226470 |
| [MAG](https://xrpl.to/token/rXmagwMmnFtVet3uL26Q2iwk287SRvVMJ-MAG) | SKIP_ENTRY | not new and not top trending; 24h volume 78 XRP too low | 308619 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 104671 |
| [404](https://xrpl.to/token/raHJ4Jz9PYk356wWaDMYw79B17iWtfsSMi-404) | SKIP_ENTRY | not new and not top trending | 11686 |
| [SGB](https://xrpl.to/token/rctArjqVvTHihekzDeecKo6mkTYTUSBNc-SGB) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 12378 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 50409 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 40386 |
| [SOIL](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-534F494C00000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 21647 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 132692 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60691 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 87812 |
| [CABAL](https://xrpl.to/token/rfqa9E9K5CVQCREToT4Rrzg8rgjaeWKBKJ-434142414C000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,474 XRP) | 1237 |
| [USD](https://xrpl.to/token/rhub8VRN55s94qWKDv6jmDy1pUykJzF3wq-USD) | FAIL_SAFETY | excluded tag: Stablecoin; not a meme (stablecoin/major/KYC issuer) | 10715 |
| [PAXG](https://xrpl.to/token/rpDQ3bZPRkkbhngMziNBDnB75RPLU5JjCG-5041584700000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 148 XRP) | 74 |
| [Atkins](https://xrpl.to/token/rpkNmBjRFt3jxaaos4EKzcNoh8My1SENUX-41746B696E730000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,372 XRP) | 686 |
| [Opulence](https://xrpl.to/token/rs5wxrBTSErywDDfPs5NY4Zorrca5QMGVd-4F70756C656E6365000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 422 XRP too low | 18176 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
