# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-26T00:05:06+00:00** (UTC) · XRP/USD 0.8176 (bitstamp) · last discovery 2026-12-26T00:05:06+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$66.98** | **-33.02** | $5.53 | 6 / $61.45 | $-34.25 | $+1.45 | 45 / 87 (34%) | 138 (132) | +2.22 | +0.95 | 81.93 | +3.90 | $13.37 (0.36574) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$58.13** | **-41.87** | $6.56 | 5 / $51.57 | $-43.18 | $+1.57 | 43 / 100 (30%) | 148 (143) | -9.38 | +0.19 | 71.10 | -6.94 | $14.92 (0.43805) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$47.28** | **-52.72** | $7.76 | 4 / $39.52 | $-51.32 | $-0.48 | 171 / 404 (30%) | 579 (575) | -47.81 | -0.53 | 57.84 | -20.20 | $62.14 (1.67858) | 0.8 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$41.89** | **-58.11** | $2.50 | 4 / $39.39 | $-56.74 | $-0.61 | 135 / 249 (35%) | 388 (384) | -29.50 | -0.87 | 51.24 | -26.87 | $40.12 (1.33057) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 107.77 | +29.67 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$84.11** | **-15.89** | $73.27 | 1 / $10.83 | $-15.88 | $+0.83 | 118 / 154 (43%) | 273 (272) | -0.06 | +1.04 | 102.88 | +24.77 | $37.30 (1.41795) | 0.2 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$63.80** | **-36.20** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.005061 XRP/tx = max(0.00002, live open-ledger fee 0.005061), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2026-12-25T23:40 | $10.00 | 1.10 | 1.11 @ 0.2h | 0.99 | only 26% of LP burned (liquidity can be pulled); top-10 holders own 37% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.96 | 0.99 @ 0.1h | 0.96 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-25T19:57 | $10.00 | 0.99 | 0.99 @ 4.0h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 1.00 | 1.00 @ 3.8h | 0.99 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 0.98 | 0.98 @ 17.3h | 0.98 |  |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-24T00:58 | $10.00 | 1.04 | 1.04 @ 46.8h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.96 | 0.99 @ 0.1h | 0.96 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.90 | 0.98 @ 0.2h | 0.90 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 0.98 | 0.98 @ 17.3h | 0.98 |  |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-23T01:53 | $10.00 | 1.00 | 1.00 @ 70.0h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-23T01:53 | $10.00 | 1.17 | 1.17 @ 69.9h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |

### scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-26T00:00 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 48% |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-26T00:00 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 |  |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | 2026-12-26T00:00 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [589](https://xrpl.to/token/rfcasq9uRbvwcmLFvc4ti3j8Qt1CYCGgHz-589) | 2026-12-26T00:00 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 |  |

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-25T23:50 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.85% <= 2.0% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.96 | 0.99 @ 0.1h | 0.96 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% | slow_scalp: new/top-15 trending, round trip 1.00% <= 2.0% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-25T07:03 | $10.00 | 0.99 | 1.00 @ 7.2h | 0.99 |  | slow_scalp: new/top-15 trending, round trip 0.44% <= 2.0% |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T01:01 | $10.00 | 0.98 | 0.98 @ 22.9h | 0.98 |  | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (1)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [XRdoge](https://xrpl.to/token/rLqUC2eCPohYvJCEBJ77eCCqVL2uEiczjA-5852646F67650000000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 1.09 | 1.09 @ 13.3h | 0.99 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 31% | dip_bounce: 16.1% below 24h high 6.41152e-06 XRP, age 1914.3d |

## How high do they run? (tracking only — no rule uses this)

1289 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 145 | 11% |
| ≥ +20% | 44 | 3% |
| ≥ +30% | 26 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.0h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 168 of 1289

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 8539 |
| [FURRY](https://xrpl.to/token/r3RLKHhrMVPuXb7jJqKZf6TYardnpnjWnF-4655525259000000000000000000000000000000) | FAIL_SAFETY | pool 1,782 XRP < 2,000 | 1782 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 51187 |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 44574 |
| [PATENT835](https://xrpl.to/token/r9a17mc2dLJsPGMhzuAXvXZPyzqgAnaAdP-504154454E543833350000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 77 XRP) | 38 |
| [TOTO](https://xrpl.to/token/r9sH6YEVRyg8uYaKfyk1EfH36Lfq7a8PUD-544F544F00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 18966 |
| [AIWITCH](https://xrpl.to/token/rB5qqtBNXkVDSoA3at7BTKD7dw1qMKwLLQ-4149574954434800000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 61 XRP) | 31 |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 101053 |
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | SKIP_ENTRY | not new and not top trending | 8892 |
| [LOVE](https://xrpl.to/token/rBQftsx8vp5ymLv9pJC188BDrZQdZKNYUW-4C4F564500000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 72% (excl. AMM) | 3488 |
| [XMASKATZ](https://xrpl.to/token/rBUC1LJP3Dm1sFERxWh9s6PW2qSYQQFKhF-584D41534B41545A000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 62 XRP) | 31 |
| [ZKT](https://xrpl.to/token/rD3ydFiRhdevPAbspLAhR5BvMi9QrvMp9j-ZKT) | FAIL_SAFETY | pool too small (xrpl.to TVL 56 XRP) | 28 |
| [PERCY](https://xrpl.to/token/rE2HYC1jehXeE9x5ze7NLnSFmGRLAEwt3-5045524359000000000000000000000000000000) | FAIL_SAFETY | pool 1,959 XRP < 2,000 | 1959 |
| [TIME](https://xrpl.to/token/rExSpmk2PAqxKRTT3mhjCrCpqVasBra5v8-54494D4500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6408 |
| [BOMB](https://xrpl.to/token/rG4HrAYnrT2ijoUsX4AUyQm2ocNXf4KWaU-424F4D4200000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 66 XRP) | 33 |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 214309 |
| [XOX](https://xrpl.to/token/rGJbFqiLdh23e9WigQ5sxTfFqTENveLX21-XOX) | SKIP_ENTRY | not new and not top trending | 10775 |
| [PQX](https://xrpl.to/token/rHXMH6ARceDPHK9PkAD7RbRfek8Pm9FxXg-PQX) | FAIL_SAFETY | pool too small (xrpl.to TVL 76 XRP) | 38 |
| [CBIRD](https://xrpl.to/token/rHcU3JWTp7fnea3xgvbV8pCbEp9S3HjSUz-4342495244000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 12304 |
| [AIBABY](https://xrpl.to/token/rJZQFGazMQ9MEAFUYbPMvM8bLsLpA58t71-4149424142590000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [JANTHONY](https://xrpl.to/token/rKFYe23rmc5uZmQndDt8tagXBtYzkRZymX-4A414E54484F4E59000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 194 XRP) | 97 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 163513 |
| [KEKIUS](https://xrpl.to/token/rLWCx7obzMRbFfreNR6eScPz6GWj4xbr4v-4B454B4955530000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,454 XRP) | 1227 |
| [XRPLOL](https://xrpl.to/token/rMDfsTapNvFSo7irSe6gYpPmYj3EjqbcqF-5852504C4F4C0000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 12038 |
| [QCAT](https://xrpl.to/token/rMdeGucgwqLpdTTTDnBW7e9g5WzQA8hDEN-5143415400000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [Cub](https://xrpl.to/token/rN5yEd16jvqcVW1UA4kZxZ3jUA9Es85QgD-Cub) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,802 XRP) | 1401 |
| [rCODE](https://xrpl.to/token/rPP4z4qH1VmmE7tjPD9o9Yo86c5rSxgfCT-72434F4445000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 103307 |
| [STEAK](https://xrpl.to/token/rPW5rKNpbAhF2SyVgnUk14StRVbhHnaXqa-535445414B000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 38 XRP) | 19 |
| [SLY](https://xrpl.to/token/rPgMEb8z4BZ5eVj5Betpi34kV6GU1zMXgL-SLY) | FAIL_SAFETY | pool too small (xrpl.to TVL 59 XRP) | 29 |
| [Schmeckles](https://xrpl.to/token/rPxw83ZP6thv7KmG5DpAW4cDW55DZRZ9wu-5363686D65636B6C657300000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 481 XRP too low | 15708 |
| [SCHWEPE](https://xrpl.to/token/rUQXurByxmKni4aLpuWMYMxxV5GWT1Azw2-5343485745504500000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 14528 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 5805 |
| [404](https://xrpl.to/token/raHJ4Jz9PYk356wWaDMYw79B17iWtfsSMi-404) | SKIP_ENTRY | not new and not top trending; 24h volume 401 XRP too low | 10994 |
| [gei](https://xrpl.to/token/raadqNCqPHhqpb5HEMBjbfFa21YYu9GWfW-gei) | FAIL_SAFETY | top-10 holders own 66% (excl. AMM) | 2465 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 50219 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 44615 |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 15993 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60149 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 79224 |
| [Ouroboros](https://xrpl.to/token/rhAfzXHPjyZnXXdV4iM3A5jXod9QJDVvcw-4F75726F626F726F730000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,837 XRP) | 919 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
