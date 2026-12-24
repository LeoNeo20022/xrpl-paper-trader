# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-24T15:03:15+00:00** (UTC) · XRP/USD 0.8128 (bitstamp) · last discovery 2026-12-24T15:03:15+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$66.46** | **-33.54** | $3.42 | 6 / $63.03 | $-41.38 | $+8.03 | 40 / 87 (31%) | 133 (127) | -1.57 | +4.52 | 81.76 | +3.73 | $12.67 (0.32485) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$58.59** | **-41.41** | $3.81 | 5 / $54.78 | $-45.94 | $+4.78 | 40 / 100 (29%) | 145 (140) | -9.14 | +0.90 | 72.09 | -5.95 | $14.45 (0.41772) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$49.28** | **-50.72** | $9.20 | 4 / $40.08 | $-49.94 | $+0.08 | 165 / 396 (29%) | 565 (561) | -45.76 | -0.82 | 60.63 | -17.40 | $60.64 (1.55631) | 0.8 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$42.37** | **-57.63** | $1.71 | 4 / $40.66 | $-57.54 | $+0.66 | 130 / 246 (35%) | 380 (376) | -27.92 | -1.59 | 52.12 | -25.98 | $39.05 (1.30953) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 108.40 | +30.30 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$82.39** | **-17.61** | $61.00 | 2 / $21.39 | $-18.17 | $+1.39 | 114 / 153 (43%) | 269 (267) | -1.20 | +0.39 | 101.36 | +23.26 | $36.52 (1.38714) | 0.4 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$63.42** | **-36.58** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-24T00:58 | $10.00 | 0.99 | 0.99 @ 13.9h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | 2026-12-22T21:56 | $10.00 | 1.01 | 1.01 @ 41.1h | 0.99 | only 23% of LP burned (liquidity can be pulled) |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-22T17:13 | $10.00 | 0.98 | 1.00 @ 31.8h | 0.82 |  |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-22T17:13 | $10.00 | 1.02 | 1.03 @ 27.9h | 0.99 | only 27% of LP burned (liquidity can be pulled) |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-22T17:13 | $10.00 | 0.97 | 1.00 @ 0.1h | 0.96 |  |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-22T02:39 | $5.00 | 1.76 | 2.08 @ 46.3h | 0.98 |  |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-23T01:53 | $10.00 | 0.99 | 1.00 @ 29.7h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-23T01:53 | $10.00 | 1.11 | 1.11 @ 37.2h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-22T17:13 | $10.00 | 1.02 | 1.03 @ 27.9h | 0.99 | only 27% of LP burned (liquidity can be pulled) |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-22T17:13 | $10.00 | 0.97 | 1.00 @ 0.1h | 0.96 |  |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-22T02:39 | $10.00 | 0.98 | 1.00 @ 46.5h | 0.81 |  |

### scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-24T14:48 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 48% |
| [589](https://xrpl.to/token/rfcasq9uRbvwcmLFvc4ti3j8Qt1CYCGgHz-589) | 2026-12-24T14:48 | $10.00 | 1.00 | 1.00 @ 0.2h | 1.00 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-24T14:48 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 |  |
| [HONEY](https://xrpl.to/token/rNa4hZ4kfPwEdN5gSbbNr33aSpyF5ZjzDm-484F4E4559000000000000000000000000000000) | 2026-12-24T14:48 | $10.00 | 0.98 | 0.98 @ 0.2h | 0.98 |  |

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-24T07:01 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-24T07:01 | $10.00 | 0.99 | 0.99 @ 8.0h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% | slow_scalp: new/top-15 trending, round trip 1.40% <= 2.0% |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-24T00:58 | $10.00 | 0.95 | 0.98 @ 0.1h | 0.95 |  | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-23T15:30 | $10.00 | 0.95 | 0.99 @ 0.5h | 0.95 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.85% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (2)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [LIHUA](https://xrpl.to/token/rnhtvpHsAgigmVemgtzt7pujj4gv6LVL2a-4C49485541000000000000000000000000000000) | 2026-12-24T07:01 | $10.00 | 1.00 | 1.00 @ 7.9h | 0.99 | top-10 holders own 30% | dip_bounce: 27.1% below 24h high 4.47698e-09 XRP, age 723.3d |
| [$max](https://xrpl.to/token/rDAgpQSwp41PCrG7LyqxtAxbvssFM7rH6d-246D617800000000000000000000000000000000) | 2026-12-23T15:30 | $10.00 | 1.03 | 1.03 @ 23.6h | 0.98 | top-10 holders own 31% | dip_bounce: 19.4% below 24h high 2.4131e-05 XRP, age 799.6d |

## How high do they run? (tracking only — no rule uses this)

1260 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 142 | 11% |
| ≥ +20% | 44 | 3% |
| ≥ +30% | 26 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **4.9h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 165 of 1260

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 308 XRP too low | 11317 |
| [BG123HEART](https://xrpl.to/token/r3LXwcvxiENopYX9UuFcKxmRJ1Q6YZAczx-4247313233484541525400000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,174 XRP) | 587 |
| [EMBER](https://xrpl.to/token/r3hgE8Uu6T45FZgonYGZePWn5vZNaVBahF-454D424552000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 192 XRP) | 96 |
| [NLT](https://xrpl.to/token/r3yNCFqURZggBiEoJTZKt3cQ7qo59yYD7N-NLT) | FAIL_SAFETY | pool too small (xrpl.to TVL 150 XRP) | 75 |
| [SHROOMIES](https://xrpl.to/token/r4M4TzSypz2gRdS86hTM7oFcSs6yRmEPKZ-5348524F4F4D4945530000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 264 XRP too low | 3414 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 51115 |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 26625 |
| [RDL](https://xrpl.to/token/r9xvnzUWZJpDu3NA6MKHmKhKJQTRqCRgu9-RDL) | SKIP_ENTRY | not new and not top trending | 3037 |
| [ZKT](https://xrpl.to/token/rD3ydFiRhdevPAbspLAhR5BvMi9QrvMp9j-ZKT) | FAIL_SAFETY | pool too small (xrpl.to TVL 75 XRP) | 38 |
| [MEOW](https://xrpl.to/token/rDaD5wTewEBv2qW2xa6Df3pZZCapfCoCZF-4D454F5700000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 302 XRP) | 151 |
| [X589](https://xrpl.to/token/rEmMBNqUEq1uUmN6e8G6XoQHXBwFvZS75Q-5835383900000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 710 XRP) | 355 |
| [BOMB](https://xrpl.to/token/rG4HrAYnrT2ijoUsX4AUyQm2ocNXf4KWaU-424F4D4200000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 93 XRP) | 47 |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 213542 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 65% (excl. AMM) | 5955 |
| [PQX](https://xrpl.to/token/rHXMH6ARceDPHK9PkAD7RbRfek8Pm9FxXg-PQX) | FAIL_SAFETY | pool too small (xrpl.to TVL 134 XRP) | 67 |
| [PEPE](https://xrpl.to/token/rJEApMjV7KVVopB8NB1WXQpQYVu84vRGTa-5045504500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6973 |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 42757 |
| [REAL](https://xrpl.to/token/rKVyXn1AhqMTvNA9hS6XkFjQNn2VE8Nz88-5245414C00000000000000000000000000000000) | FAIL_SAFETY | excluded tag: Scam | 4622 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 164220 |
| [XRPLOL](https://xrpl.to/token/rMDfsTapNvFSo7irSe6gYpPmYj3EjqbcqF-5852504C4F4C0000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 309 XRP too low | 11942 |
| [MEOW](https://xrpl.to/token/rMN7khXF5DMo1t3WN8sVwA2JqJHDBkEdH6-4D454F5700000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 219 XRP) | 110 |
| [QCAT](https://xrpl.to/token/rMdeGucgwqLpdTTTDnBW7e9g5WzQA8hDEN-5143415400000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 99 XRP) | 49 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 53% (excl. AMM) | 3800 |
| [PLR](https://xrpl.to/token/rNSYhWLhuHvmURwWbJPBKZMSPsyG5Qek17-PLR) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze); pool 1,862 XRP < 2,000 | 1862 |
| [LUTHER](https://xrpl.to/token/rPBWcjbyqcrGxpUe4awobqMmB2WaeUhuFb-4C55544845520000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 3686 |
| [SLY](https://xrpl.to/token/rPgMEb8z4BZ5eVj5Betpi34kV6GU1zMXgL-SLY) | FAIL_SAFETY | pool too small (xrpl.to TVL 68 XRP) | 34 |
| [MAG](https://xrpl.to/token/rXmagwMmnFtVet3uL26Q2iwk287SRvVMJ-MAG) | SKIP_ENTRY | not new and not top trending; 24h volume 372 XRP too low | 302049 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 17153 |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | SKIP_ENTRY | not new and not top trending | 72949 |
| [SGB](https://xrpl.to/token/rctArjqVvTHihekzDeecKo6mkTYTUSBNc-SGB) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 12735 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 50681 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 42187 |
| [GIRLPEPE](https://xrpl.to/token/rfixJmyQsNzN7svKG4kWEREMQCbpPEMnY5-4749524C50455045000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 84 XRP) | 42 |
| [SOIL](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-534F494C00000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 19778 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60149 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 80052 |
| [xSPECTAR](https://xrpl.to/token/rh5jzTCdMRCVjQ7LT6zucjezC47KATkuvv-7853504543544152000000000000000000000000) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 9364 |
| [Ouroboros](https://xrpl.to/token/rhAfzXHPjyZnXXdV4iM3A5jXod9QJDVvcw-4F75726F626F726F730000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,783 XRP) | 892 |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 504977 |
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 85303 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
