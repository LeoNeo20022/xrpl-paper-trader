# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-30T21:16:14+00:00** (UTC) · XRP/USD 0.7413 (bitstamp) · last discovery 2026-12-30T21:16:14+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$61.81** | **-38.19** | $4.76 | 6 / $57.05 | $-35.02 | $-2.95 | 47 / 92 (34%) | 145 (139) | +5.43 | -1.56 | 83.38 | +5.35 | $14.26 (0.36630) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$54.06** | **-45.94** | $7.11 | 5 / $46.95 | $-42.63 | $-3.05 | 46 / 104 (31%) | 155 (150) | -6.35 | -2.06 | 72.93 | -5.11 | $15.89 (0.43861) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$35.64** | **-64.36** | $5.87 | 3 / $29.77 | $-63.22 | $-0.23 | 177 / 444 (29%) | 624 (621) | -59.44 | -0.30 | 48.08 | -29.95 | $67.62 (1.68222) | 0.6 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$36.62** | **-63.38** | $7.02 | 3 / $29.60 | $-62.22 | $-0.40 | 140 / 262 (35%) | 405 (402) | -32.67 | +0.02 | 49.40 | -28.71 | $42.29 (1.33197) | 0.6 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 118.86 | +40.76 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$76.90** | **-23.10** | $48.41 | 3 / $28.49 | $-20.73 | $-1.51 | 123 / 162 (43%) | 288 (285) | -4.33 | -1.48 | 103.74 | +25.64 | $39.36 (1.45899) | 0.6 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$57.84** | **-42.16** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.005061 XRP/tx = max(0.00002, live open-ledger fee 0.005061), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-30T03:12 | $10.00 | 1.00 | 1.00 @ 18.0h | 1.00 |  |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.97 | 0.99 @ 7.9h | 0.96 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.81 | 0.98 @ 0.6h | 0.78 |  |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 1.06 | 1.06 @ 43.1h | 0.94 | top-10 holders own 31% |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | 2026-12-29T02:07 | $10.00 | 1.00 | 1.01 @ 7.5h | 1.00 |  |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-28T08:00 | $10.00 | 1.03 | 1.03 @ 61.2h | 0.94 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 48% |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2026-12-29T09:26 | $10.00 | 1.00 | 1.04 @ 25.2h | 0.99 | only 26% of LP burned (liquidity can be pulled); top-10 holders own 36% |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-29T09:26 | $10.00 | 1.03 | 1.03 @ 35.7h | 1.00 |  |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.97 | 0.99 @ 7.9h | 0.96 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.81 | 0.98 @ 0.6h | 0.78 |  |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-28T08:00 | $10.00 | 1.03 | 1.03 @ 61.2h | 0.94 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 48% |

### scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-30T20:51 | $10.00 | 0.99 | 0.99 @ 0.4h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | 2026-12-30T20:51 | $10.00 | 0.99 | 0.99 @ 0.4h | 0.99 | only 24% of LP burned (liquidity can be pulled) |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-30T20:51 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 27% of LP burned (liquidity can be pulled) |

### slow_scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [TIME](https://xrpl.to/token/rExSpmk2PAqxKRTT3mhjCrCpqVasBra5v8-54494D4500000000000000000000000000000000) | 2026-12-30T10:37 | $10.00 | 1.01 | 1.01 @ 10.7h | 0.98 | top-10 holders own 43% | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-29T22:46 | $10.00 | 1.01 | 1.01 @ 22.3h | 1.00 |  | slow_scalp: new/top-15 trending, round trip 0.00% <= 2.0% |
| [CO2](https://xrpl.to/token/rNqb5BzLoR1NENpKBnrDsgLvP5C9SMbwUp-CO2) | 2026-12-29T22:46 | $10.00 | 0.98 | 0.98 @ 11.8h | 0.98 | only 36% of LP burned (liquidity can be pulled) | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-30T10:42 | $10.00 | 0.94 | 0.94 @ 10.6h | 0.93 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | dip_bounce: 15.1% below 24h high 0.000386223 XRP, age 800.4d |
| [LUTHER](https://xrpl.to/token/rPBWcjbyqcrGxpUe4awobqMmB2WaeUhuFb-4C55544845520000000000000000000000000000) | 2026-12-30T03:07 | $10.00 | 0.99 | 1.00 @ 7.5h | 0.99 | top-10 holders own 36% | dip_bounce: 21.6% below 24h high 19.3323 XRP, age 792.1d |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-29T22:46 | $10.00 | 0.96 | 0.99 @ 0.6h | 0.92 |  | dip_bounce: 15.9% below 24h high 1.26922e-06 XRP, age 568.6d |

## How high do they run? (tracking only — no rule uses this)

1369 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 151 | 11% |
| ≥ +20% | 45 | 3% |
| ≥ +30% | 27 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.3h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 174 of 1369

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [WEB3](https://xrpl.to/token/r33Rw1DgD9qCjKjY8KTbzHayxSCFBTRmBy-5745423300000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 53% (excl. AMM) | 2919 |
| [SHROOMIES](https://xrpl.to/token/r4M4TzSypz2gRdS86hTM7oFcSs6yRmEPKZ-5348524F4F4D4945530000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 312 XRP too low | 3676 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 50960 |
| [TOTO](https://xrpl.to/token/r9sH6YEVRyg8uYaKfyk1EfH36Lfq7a8PUD-544F544F00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 225 XRP too low | 19099 |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 179204 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 65% (excl. AMM) | 6148 |
| [GENESIS](https://xrpl.to/token/rJ3QYZZKrx42JePEWgQPdWm927jrDtp1V7-47454E4553495300000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,329 XRP) | 1165 |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 165 XRP too low | 9942 |
| [PEBU](https://xrpl.to/token/rKHaseFPFaaa9Hoaox9YkpmnHbcWH9Moon-5045425500000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 96 XRP) | 48 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 163078 |
| [RLEUR](https://xrpl.to/token/rL7N54C5X3dSQFmP5iDgt594u4eqHSr3xb-524C455552000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 693 XRP) | 346 |
| [tom](https://xrpl.to/token/rLeoKQq5YRwPicXsiwuiuB31c9UsMkMoQz-tom) | FAIL_SAFETY | pool too small (xrpl.to TVL 235 XRP) | 118 |
| [XRPLOL](https://xrpl.to/token/rMDfsTapNvFSo7irSe6gYpPmYj3EjqbcqF-5852504C4F4C0000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 13947 |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 195 XRP too low | 9433 |
| [HELLO](https://xrpl.to/token/rMMkGhGELrNxNd4AK6MgWNYXWFwFm6hDgW-48454C4C4F000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,483 XRP) | 741 |
| [ACE](https://xrpl.to/token/rMik2mTvS9PP8JVzj3xBzqwveYPJvzCScb-ACE) | FAIL_SAFETY | pool too small (xrpl.to TVL 970 XRP) | 485 |
| [CO2](https://xrpl.to/token/rNqb5BzLoR1NENpKBnrDsgLvP5C9SMbwUp-CO2) | SKIP_ENTRY | not new and not top trending; 24h volume 234 XRP too low | 35651 |
| [LUTHER](https://xrpl.to/token/rPBWcjbyqcrGxpUe4awobqMmB2WaeUhuFb-4C55544845520000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 3228 |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 62274 |
| [CRYPTO](https://xrpl.to/token/rRbiKwcueo6MchUpMFDce9XpDwHhRLPFo-43525950544F0000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 100% (excl. AMM) | 2606235 |
| [STX](https://xrpl.to/token/rSTAYKxF2K77ZLZ8GoAwTqPGaphAqMyXV-STX) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,055 XRP) | 527 |
| [XYZ](https://xrpl.to/token/rU5nUwkBUPx3MFPQSHmMnr9S9yg4g8cKLc-XYZ) | SKIP_ENTRY | not new and not top trending; 24h volume 456 XRP too low | 4699 |
| [HIYO](https://xrpl.to/token/rU5wZyCbZ2WhT51SLDV12vUHtcsqJn9631-4849594F00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 53% (excl. AMM) | 5759 |
| [XPM](https://xrpl.to/token/rXPMxBeefHGxx2K7g5qmmWq3gFsgawkoa-XPM) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 223517 |
| [MAG](https://xrpl.to/token/rXmagwMmnFtVet3uL26Q2iwk287SRvVMJ-MAG) | SKIP_ENTRY | not new and not top trending | 299202 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 4249 |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | SKIP_ENTRY | not new and not top trending | 72068 |
| [gei](https://xrpl.to/token/raadqNCqPHhqpb5HEMBjbfFa21YYu9GWfW-gei) | FAIL_SAFETY | top-10 holders own 66% (excl. AMM) | 2572 |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 18334 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 50111 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 43396 |
| [LONE](https://xrpl.to/token/rfZXKgG4fKJw2SvwbdN7jBdA1mcv2XWV7g-4C4F4E4500000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 176 XRP) | 88 |
| [PAXG](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5041584700000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 230 XRP) | 115 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 141170 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 59851 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 79717 |
| [BRITTO](https://xrpl.to/token/rfxwXDzenkYoXSEbNA4cZjaT9FY3eeL47e-42524954544F0000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 5010 |
| [Ouroboros](https://xrpl.to/token/rhAfzXHPjyZnXXdV4iM3A5jXod9QJDVvcw-4F75726F626F726F730000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,199 XRP) | 1100 |
| [PROMPTDEV](https://xrpl.to/token/rhNM8BV5WCzF2QBV9bjxid4aFZcFqpc2cc-50524F4D50544445560000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 73 XRP) | 36 |
| [DONNIE](https://xrpl.to/token/rhhaVvZF69sQBgiDuM2avL2pbrryT5cGTF-444F4E4E49450000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 19233 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
