# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-27T00:06:09+00:00** (UTC) · XRP/USD 0.8034 (bitstamp) · last discovery 2026-12-27T00:06:09+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$67.85** | **-32.15** | $5.53 | 6 / $62.32 | $-34.25 | $+2.32 | 45 / 87 (34%) | 138 (132) | +2.22 | +3.36 | 84.45 | +6.42 | $13.37 (0.36574) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$58.84** | **-41.16** | $9.46 | 5 / $49.38 | $-40.27 | $-0.62 | 45 / 100 (31%) | 150 (145) | -7.18 | -0.03 | 73.24 | -4.79 | $15.22 (0.43821) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$45.49** | **-54.51** | $5.90 | 4 / $39.59 | $-53.19 | $-0.41 | 171 / 414 (29%) | 589 (585) | -49.30 | -0.48 | 56.62 | -21.41 | $63.02 (1.67938) | 0.8 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$40.46** | **-59.54** | $1.33 | 4 / $39.13 | $-57.91 | $-0.87 | 137 / 252 (35%) | 393 (389) | -30.16 | -1.15 | 50.37 | -27.74 | $40.78 (1.33097) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 109.67 | +31.57 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$83.49** | **-16.51** | $54.11 | 3 / $29.38 | $-15.05 | $-0.62 | 120 / 155 (44%) | 278 (275) | +1.04 | -0.82 | 103.92 | +25.82 | $37.91 (1.41827) | 0.6 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$62.69** | **-37.31** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2026-12-25T23:40 | $10.00 | 1.07 | 1.33 @ 4.3h | 0.99 | only 26% of LP burned (liquidity can be pulled); top-10 holders own 37% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 1.02 | 1.05 @ 24.7h | 0.95 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-25T19:57 | $10.00 | 1.06 | 1.06 @ 27.9h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 1.04 | 1.04 @ 28.1h | 0.99 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 1.02 | 1.02 @ 37.8h | 0.98 |  |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-24T00:58 | $10.00 | 1.06 | 1.11 @ 57.4h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | 2026-12-26T03:21 | $10.00 | 0.98 | 0.99 @ 0.6h | 0.98 | only 49% of LP burned (liquidity can be pulled) |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-26T03:21 | $10.00 | 1.06 | 1.06 @ 20.8h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 1.02 | 1.05 @ 24.7h | 0.95 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.91 | 0.98 @ 0.2h | 0.88 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 1.02 | 1.02 @ 37.8h | 0.98 |  |

### scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-27T00:01 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-27T00:01 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 |  |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-27T00:01 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | top-10 holders own 31% |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | 2026-12-27T00:01 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 24% of LP burned (liquidity can be pulled) |

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-26T23:51 | $10.00 | 0.98 | 0.98 @ 0.2h | 0.98 |  | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | 2026-12-26T20:26 | $10.00 | 0.99 | 0.99 @ 3.4h | 0.99 | only 49% of LP burned (liquidity can be pulled) | slow_scalp: new/top-15 trending, round trip 0.43% <= 2.0% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-26T10:24 | $10.00 | 0.94 | 0.99 @ 0.6h | 0.94 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 48% | slow_scalp: new/top-15 trending, round trip 1.40% <= 2.0% |
| [BERT](https://xrpl.to/token/rpwAnF1mMZRszxdinETFHwzGQiPgsv3jHR-4245525400000000000000000000000000000000) | 2026-12-26T10:24 | $10.00 | 0.99 | 1.01 @ 10.6h | 0.99 |  | slow_scalp: new/top-15 trending, round trip 0.44% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [SENT](https://xrpl.to/token/rspYcqzdPTjaUPmWg9i1vK5LJLSyfJUpH4-53454E5400000000000000000000000000000000) | 2026-12-26T16:31 | $10.00 | 1.00 | 1.00 @ 7.6h | 0.99 | top-10 holders own 35% | dip_bounce: 21.6% below 24h high 0.035 XRP, age 640.5d |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-26T16:31 | $10.00 | 0.98 | 0.98 @ 0.6h | 0.95 |  | dip_bounce: 18.1% below 24h high 1.53207e-06 XRP, age 565.3d |
| [BRICKY](https://xrpl.to/token/r3YS7og21UrYRCdhXmU6rzDcMWoDo4f7hm-425249434B590000000000000000000000000000) | 2026-12-26T10:24 | $10.00 | 0.95 | 0.97 @ 0.1h | 0.93 |  | dip_bounce: 19.2% below 24h high 2.68908e-08 XRP, age 596.4d |

## How high do they run? (tracking only — no rule uses this)

1310 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 148 | 11% |
| ≥ +20% | 45 | 3% |
| ≥ +30% | 27 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.0h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 170 of 1310

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 11368 |
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 56% (excl. AMM) | 8673 |
| [FURRY](https://xrpl.to/token/r3RLKHhrMVPuXb7jJqKZf6TYardnpnjWnF-4655525259000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,948 XRP) | 1474 |
| [BRICKY](https://xrpl.to/token/r3YS7og21UrYRCdhXmU6rzDcMWoDo4f7hm-425249434B590000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 3645 |
| [NLT](https://xrpl.to/token/r3yNCFqURZggBiEoJTZKt3cQ7qo59yYD7N-NLT) | FAIL_SAFETY | pool too small (xrpl.to TVL 242 XRP) | 121 |
| [AmericaFirst](https://xrpl.to/token/r4GD2HMVKJWhfzvgHcUL6frneuUACAzqwo-416D657269636146697273740000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 305 XRP too low | 6862 |
| [SHROOMIES](https://xrpl.to/token/r4M4TzSypz2gRdS86hTM7oFcSs6yRmEPKZ-5348524F4F4D4945530000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 460 XRP too low | 3481 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 50998 |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | SKIP_ENTRY | not new and not top trending | 6728 |
| [PATENT835](https://xrpl.to/token/r9a17mc2dLJsPGMhzuAXvXZPyzqgAnaAdP-504154454E543833350000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 57 XRP) | 28 |
| [TOTO](https://xrpl.to/token/r9sH6YEVRyg8uYaKfyk1EfH36Lfq7a8PUD-544F544F00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 19093 |
| [AIWITCH](https://xrpl.to/token/rB5qqtBNXkVDSoA3at7BTKD7dw1qMKwLLQ-4149574954434800000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 55 XRP) | 27 |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 101080 |
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | SKIP_ENTRY | not new and not top trending | 9009 |
| [XMASKATZ](https://xrpl.to/token/rBUC1LJP3Dm1sFERxWh9s6PW2qSYQQFKhF-584D41534B41545A000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [ZKT](https://xrpl.to/token/rD3ydFiRhdevPAbspLAhR5BvMi9QrvMp9j-ZKT) | FAIL_SAFETY | pool too small (xrpl.to TVL 56 XRP) | 28 |
| [BOMB](https://xrpl.to/token/rG4HrAYnrT2ijoUsX4AUyQm2ocNXf4KWaU-424F4D4200000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 66 XRP) | 33 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 65% (excl. AMM) | 6176 |
| [PQX](https://xrpl.to/token/rHXMH6ARceDPHK9PkAD7RbRfek8Pm9FxXg-PQX) | FAIL_SAFETY | pool too small (xrpl.to TVL 76 XRP) | 38 |
| [SNUG](https://xrpl.to/token/rHnC3siqDjvxAprSgZYTCgCH7ARj5kczig-534E554700000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 248 XRP) | 124 |
| [GENESIS](https://xrpl.to/token/rJ3QYZZKrx42JePEWgQPdWm927jrDtp1V7-47454E4553495300000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,476 XRP) | 738 |
| [SWITCH](https://xrpl.to/token/rJ8jyXpdAZhfxMamtLadk8LYFxd1ff6iKQ-5357495443480000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 326 XRP too low | 6792 |
| [AIBABY](https://xrpl.to/token/rJZQFGazMQ9MEAFUYbPMvM8bLsLpA58t71-4149424142590000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 62 XRP) | 31 |
| [JANTHONY](https://xrpl.to/token/rKFYe23rmc5uZmQndDt8tagXBtYzkRZymX-4A414E54484F4E59000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 266 XRP) | 133 |
| [REAL](https://xrpl.to/token/rKVyXn1AhqMTvNA9hS6XkFjQNn2VE8Nz88-5245414C00000000000000000000000000000000) | FAIL_SAFETY | excluded tag: Scam | 4866 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 162913 |
| [PUNX](https://xrpl.to/token/rLJQQctWoqmUuTon7VFfN2g4chQKbUn9YN-50554E5800000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,102 XRP) | 1051 |
| [VAULT](https://xrpl.to/token/rLPAhsBpxrbG78SuvCqcqXhsVkabCFTw9W-5641554C54000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 110 XRP) | 55 |
| [KEKIUS](https://xrpl.to/token/rLWCx7obzMRbFfreNR6eScPz6GWj4xbr4v-4B454B4955530000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,755 XRP) | 1378 |
| [QCAT](https://xrpl.to/token/rMdeGucgwqLpdTTTDnBW7e9g5WzQA8hDEN-5143415400000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [Cub](https://xrpl.to/token/rN5yEd16jvqcVW1UA4kZxZ3jUA9Es85QgD-Cub) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,028 XRP) | 1014 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 53% (excl. AMM) | 3982 |
| [STEAK](https://xrpl.to/token/rPW5rKNpbAhF2SyVgnUk14StRVbhHnaXqa-535445414B000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 38 XRP) | 19 |
| [SLY](https://xrpl.to/token/rPgMEb8z4BZ5eVj5Betpi34kV6GU1zMXgL-SLY) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 51937 |
| [XYZ](https://xrpl.to/token/rU5nUwkBUPx3MFPQSHmMnr9S9yg4g8cKLc-XYZ) | SKIP_ENTRY | not new and not top trending | 5495 |
| [HIYO](https://xrpl.to/token/rU5wZyCbZ2WhT51SLDV12vUHtcsqJn9631-4849594F00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 53% (excl. AMM) | 5696 |
| [PBM](https://xrpl.to/token/rURxaGdf9PpkYeU6ZXe7PuENVuBKk2iAV4-PBM) | FAIL_SAFETY | pool 1,861 XRP < 2,000 | 1861 |
| [RUG](https://xrpl.to/token/rUnzTAWSTfzxv2spUuo8DrnUCT933KxUoo-RUG) | FAIL_SAFETY | top-10 holders own 57% (excl. AMM) | 10620 |
| [HEAVY](https://xrpl.to/token/rZsBC9BP9vki9WEGFUrSRZNNV8s9dD84c-4845415659000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 899 XRP) | 450 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
