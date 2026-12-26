# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-26T16:56:49+00:00** (UTC) · XRP/USD 0.8032 (bitstamp) · last discovery 2026-12-26T16:56:49+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$66.73** | **-33.27** | $5.53 | 6 / $61.20 | $-34.25 | $+1.20 | 45 / 87 (34%) | 138 (132) | +2.22 | +1.99 | 83.09 | +5.05 | $13.37 (0.36574) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$57.52** | **-42.48** | $9.46 | 5 / $48.06 | $-40.27 | $-1.94 | 45 / 100 (31%) | 150 (145) | -7.18 | -1.65 | 71.62 | -6.42 | $15.22 (0.43821) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$45.90** | **-54.10** | $45.90 | 0 / $0.00 | $-53.19 | $+0.00 | 171 / 414 (29%) | 585 (585) | -49.30 | +0.00 | 57.15 | -20.89 | $62.83 (1.67922) | 0.0 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$39.26** | **-60.74** | $0.52 | 4 / $38.74 | $-58.73 | $-1.26 | 135 / 252 (35%) | 391 (387) | -31.55 | -1.24 | 48.88 | -29.22 | $40.52 (1.33081) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 109.71 | +31.60 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$82.55** | **-17.45** | $44.14 | 4 / $38.41 | $-15.01 | $-1.59 | 119 / 154 (44%) | 277 (273) | +1.17 | -2.07 | 102.78 | +24.68 | $37.70 (1.41815) | 0.8 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$62.67** | **-37.33** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2026-12-25T23:40 | $10.00 | 1.12 | 1.33 @ 4.3h | 0.99 | only 26% of LP burned (liquidity can be pulled); top-10 holders own 37% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.96 | 0.99 @ 0.1h | 0.95 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-25T19:57 | $10.00 | 1.00 | 1.00 @ 14.4h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.99 | 1.01 @ 14.7h | 0.99 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 1.02 | 1.02 @ 33.9h | 0.98 |  |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-24T00:58 | $10.00 | 1.07 | 1.11 @ 57.4h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | 2026-12-26T03:21 | $10.00 | 0.98 | 0.99 @ 0.6h | 0.98 | only 49% of LP burned (liquidity can be pulled) |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-26T03:21 | $10.00 | 1.00 | 1.00 @ 7.1h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.96 | 0.99 @ 0.1h | 0.95 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.91 | 0.98 @ 0.2h | 0.88 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 1.02 | 1.02 @ 33.9h | 0.98 |  |

### scalp — open positions (0)

None.

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-26T10:24 | $10.00 | 0.95 | 0.99 @ 0.6h | 0.95 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 48% | slow_scalp: new/top-15 trending, round trip 1.40% <= 2.0% |
| [BERT](https://xrpl.to/token/rpwAnF1mMZRszxdinETFHwzGQiPgsv3jHR-4245525400000000000000000000000000000000) | 2026-12-26T10:24 | $10.00 | 1.00 | 1.00 @ 6.1h | 0.99 |  | slow_scalp: new/top-15 trending, round trip 0.44% <= 2.0% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-25T23:50 | $10.00 | 1.00 | 1.00 @ 10.6h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.85% <= 2.0% |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.96 | 0.99 @ 0.1h | 0.95 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% | slow_scalp: new/top-15 trending, round trip 1.00% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [SENT](https://xrpl.to/token/rspYcqzdPTjaUPmWg9i1vK5LJLSyfJUpH4-53454E5400000000000000000000000000000000) | 2026-12-26T16:31 | $10.00 | 1.00 | 1.00 @ 0.4h | 0.99 | top-10 holders own 35% | dip_bounce: 21.6% below 24h high 0.035 XRP, age 640.5d |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-26T16:31 | $10.00 | 0.98 | 0.98 @ 0.4h | 0.98 |  | dip_bounce: 18.1% below 24h high 1.53207e-06 XRP, age 565.3d |
| [BRICKY](https://xrpl.to/token/r3YS7og21UrYRCdhXmU6rzDcMWoDo4f7hm-425249434B590000000000000000000000000000) | 2026-12-26T10:24 | $10.00 | 0.93 | 0.97 @ 0.1h | 0.93 |  | dip_bounce: 19.2% below 24h high 2.68908e-08 XRP, age 596.4d |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2026-12-26T10:24 | $10.00 | 0.92 | 0.99 @ 0.2h | 0.92 | only 26% of LP burned (liquidity can be pulled); top-10 holders own 37% | dip_bounce: 15.2% below 24h high 2.34934e-06 XRP, age 458.2d |

## How high do they run? (tracking only — no rule uses this)

1303 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 147 | 11% |
| ≥ +20% | 45 | 3% |
| ≥ +30% | 27 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.0h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 169 of 1303

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 56% (excl. AMM) | 8671 |
| [FURRY](https://xrpl.to/token/r3RLKHhrMVPuXb7jJqKZf6TYardnpnjWnF-4655525259000000000000000000000000000000) | FAIL_SAFETY | pool 1,699 XRP < 2,000 | 1699 |
| [BRICKY](https://xrpl.to/token/r3YS7og21UrYRCdhXmU6rzDcMWoDo4f7hm-425249434B590000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 3608 |
| [AmericaFirst](https://xrpl.to/token/r4GD2HMVKJWhfzvgHcUL6frneuUACAzqwo-416D657269636146697273740000000000000000) | SKIP_ENTRY | not new and not top trending | 6858 |
| [SHROOMIES](https://xrpl.to/token/r4M4TzSypz2gRdS86hTM7oFcSs6yRmEPKZ-5348524F4F4D4945530000000000000000000000) | SKIP_ENTRY | not new and not top trending | 3406 |
| [PATENT835](https://xrpl.to/token/r9a17mc2dLJsPGMhzuAXvXZPyzqgAnaAdP-504154454E543833350000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 62 XRP) | 31 |
| [AIWITCH](https://xrpl.to/token/rB5qqtBNXkVDSoA3at7BTKD7dw1qMKwLLQ-4149574954434800000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 55 XRP) | 27 |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 101069 |
| [UGA](https://xrpl.to/token/rBFJGmWj6YaabVCxfsjiCM8pfYXs8xFdeC-UGA) | SKIP_ENTRY | not new and not top trending | 9008 |
| [XMASKATZ](https://xrpl.to/token/rBUC1LJP3Dm1sFERxWh9s6PW2qSYQQFKhF-584D41534B41545A000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [ZKT](https://xrpl.to/token/rD3ydFiRhdevPAbspLAhR5BvMi9QrvMp9j-ZKT) | FAIL_SAFETY | pool too small (xrpl.to TVL 56 XRP) | 28 |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 177981 |
| [Horizon](https://xrpl.to/token/rDKJWtrPqKiMBzK9FTVvebMVec7FJtJLx6-486F72697A6F6E00000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 142 XRP too low | 18697 |
| [TIME](https://xrpl.to/token/rExSpmk2PAqxKRTT3mhjCrCpqVasBra5v8-54494D4500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6432 |
| [BOMB](https://xrpl.to/token/rG4HrAYnrT2ijoUsX4AUyQm2ocNXf4KWaU-424F4D4200000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 66 XRP) | 33 |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 215535 |
| [scrap](https://xrpl.to/token/rGHtYnnigyuaHehWGfAdoEhkoirkGNdZzo-7363726170000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 14373 |
| [PQX](https://xrpl.to/token/rHXMH6ARceDPHK9PkAD7RbRfek8Pm9FxXg-PQX) | FAIL_SAFETY | pool too small (xrpl.to TVL 74 XRP) | 37 |
| [CBIRD](https://xrpl.to/token/rHcU3JWTp7fnea3xgvbV8pCbEp9S3HjSUz-4342495244000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 12423 |
| [SNUG](https://xrpl.to/token/rHnC3siqDjvxAprSgZYTCgCH7ARj5kczig-534E554700000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 234 XRP) | 117 |
| [SWITCH](https://xrpl.to/token/rJ8jyXpdAZhfxMamtLadk8LYFxd1ff6iKQ-5357495443480000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 401 XRP too low | 6792 |
| [AIBABY](https://xrpl.to/token/rJZQFGazMQ9MEAFUYbPMvM8bLsLpA58t71-4149424142590000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 62 XRP) | 31 |
| [JANTHONY](https://xrpl.to/token/rKFYe23rmc5uZmQndDt8tagXBtYzkRZymX-4A414E54484F4E59000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 239 XRP) | 120 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 162913 |
| [PUNX](https://xrpl.to/token/rLJQQctWoqmUuTon7VFfN2g4chQKbUn9YN-50554E5800000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,166 XRP) | 1083 |
| [KEKIUS](https://xrpl.to/token/rLWCx7obzMRbFfreNR6eScPz6GWj4xbr4v-4B454B4955530000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,543 XRP) | 1271 |
| [XRPLOL](https://xrpl.to/token/rMDfsTapNvFSo7irSe6gYpPmYj3EjqbcqF-5852504C4F4C0000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 54% (excl. AMM) | 12189 |
| [QCAT](https://xrpl.to/token/rMdeGucgwqLpdTTTDnBW7e9g5WzQA8hDEN-5143415400000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [Cub](https://xrpl.to/token/rN5yEd16jvqcVW1UA4kZxZ3jUA9Es85QgD-Cub) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,344 XRP) | 1172 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 54% (excl. AMM) | 3968 |
| [STEAK](https://xrpl.to/token/rPW5rKNpbAhF2SyVgnUk14StRVbhHnaXqa-535445414B000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 38 XRP) | 19 |
| [SLY](https://xrpl.to/token/rPgMEb8z4BZ5eVj5Betpi34kV6GU1zMXgL-SLY) | FAIL_SAFETY | pool too small (xrpl.to TVL 60 XRP) | 30 |
| [SCHWEPE](https://xrpl.to/token/rUQXurByxmKni4aLpuWMYMxxV5GWT1Azw2-5343485745504500000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 14654 |
| [RUG](https://xrpl.to/token/rUnzTAWSTfzxv2spUuo8DrnUCT933KxUoo-RUG) | FAIL_SAFETY | top-10 holders own 57% (excl. AMM) | 10603 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 5269 |
| [404](https://xrpl.to/token/raHJ4Jz9PYk356wWaDMYw79B17iWtfsSMi-404) | SKIP_ENTRY | not new and not top trending; 24h volume 474 XRP too low | 10855 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 44590 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 78972 |
| [AMMPULSE](https://xrpl.to/token/rhND99KHRnmCDm47cRUShgNrqZFYQK12Z2-414D4D50554C5345000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 108 XRP) | 54 |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 10392 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
