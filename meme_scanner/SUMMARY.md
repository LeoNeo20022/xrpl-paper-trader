# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-25T20:12:46+00:00** (UTC) · XRP/USD 0.8137 (bitstamp) · last discovery 2026-12-25T20:12:46+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$65.88** | **-34.12** | $4.89 | 6 / $61.00 | $-34.91 | $+1.00 | 44 / 87 (34%) | 137 (131) | +1.95 | +0.22 | 80.96 | +2.93 | $13.23 (0.34525) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$58.94** | **-41.06** | $6.56 | 5 / $52.38 | $-43.18 | $+2.38 | 43 / 100 (30%) | 148 (143) | -9.38 | +1.49 | 72.43 | -5.61 | $14.92 (0.43805) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$47.78** | **-52.22** | $47.78 | 0 / $0.00 | $-51.32 | $+0.00 | 171 / 404 (30%) | 575 (575) | -47.81 | +0.00 | 58.72 | -19.32 | $61.90 (1.63793) | 0.0 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$42.10** | **-57.90** | $2.30 | 4 / $39.80 | $-56.95 | $-0.20 | 133 / 248 (35%) | 385 (381) | -29.37 | -0.53 | 51.73 | -26.37 | $39.70 (1.30993) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 108.28 | +30.17 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$84.06** | **-15.94** | $62.90 | 2 / $21.16 | $-16.26 | $+1.16 | 117 / 154 (43%) | 273 (271) | -0.22 | +1.20 | 103.30 | +25.20 | $37.23 (1.41791) | 0.4 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$63.50** | **-36.50** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-25T19:57 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 0.98 | 0.98 @ 8.2h | 0.98 |  |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-24T00:58 | $10.00 | 1.04 | 1.04 @ 43.1h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | 2026-12-22T21:56 | $10.00 | 1.02 | 1.02 @ 70.0h | 0.99 | only 23% of LP burned (liquidity can be pulled) |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.98 | 0.98 @ 0.2h | 0.98 |  |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 0.98 | 0.98 @ 8.2h | 0.98 |  |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-23T01:53 | $10.00 | 1.00 | 1.00 @ 66.3h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-23T01:53 | $10.00 | 1.17 | 1.17 @ 66.3h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |

### scalp — open positions (0)

None.

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | 2026-12-25T19:57 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 42% of LP burned (liquidity can be pulled); top-10 holders own 42% | slow_scalp: new/top-15 trending, round trip 1.00% <= 2.0% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-25T07:03 | $10.00 | 0.99 | 1.00 @ 7.2h | 0.99 |  | slow_scalp: new/top-15 trending, round trip 0.44% <= 2.0% |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-25T01:01 | $10.00 | 0.98 | 0.98 @ 5.7h | 0.98 |  | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-24T20:21 | $10.00 | 0.99 | 1.01 @ 18.0h | 0.99 | only 27% of LP burned (liquidity can be pulled) | slow_scalp: new/top-15 trending, round trip 0.92% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (2)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [XRdoge](https://xrpl.to/token/rLqUC2eCPohYvJCEBJ77eCCqVL2uEiczjA-5852646F67650000000000000000000000000000) | 2026-12-25T06:38 | $10.00 | 1.09 | 1.09 @ 13.3h | 0.99 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 31% | dip_bounce: 16.1% below 24h high 6.41152e-06 XRP, age 1914.3d |
| [PBM](https://xrpl.to/token/rURxaGdf9PpkYeU6ZXe7PuENVuBKk2iAV4-PBM) | 2026-12-24T20:21 | $10.00 | 1.01 | 1.05 @ 4.1h | 0.95 |  | dip_bounce: 31.5% below 24h high 2.29526e-06 XRP, age 738.8d |

## How high do they run? (tracking only — no rule uses this)

1282 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 144 | 11% |
| ≥ +20% | 44 | 3% |
| ≥ +30% | 26 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.2h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 166 of 1282

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [bwif](https://xrpl.to/token/r33jHP8k9eFY9Vf1SLU2XKfoQ8A3SkXPEh-6277696600000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 124 XRP too low | 8427 |
| [FURRY](https://xrpl.to/token/r3RLKHhrMVPuXb7jJqKZf6TYardnpnjWnF-4655525259000000000000000000000000000000) | FAIL_SAFETY | pool 1,832 XRP < 2,000 | 1832 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 51085 |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 290 XRP too low | 26818 |
| [PATENT835](https://xrpl.to/token/r9a17mc2dLJsPGMhzuAXvXZPyzqgAnaAdP-504154454E543833350000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 79 XRP) | 39 |
| [TOTO](https://xrpl.to/token/r9sH6YEVRyg8uYaKfyk1EfH36Lfq7a8PUD-544F544F00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 223 XRP too low | 18844 |
| [AIWITCH](https://xrpl.to/token/rB5qqtBNXkVDSoA3at7BTKD7dw1qMKwLLQ-4149574954434800000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 70 XRP) | 35 |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 101053 |
| [LOVE](https://xrpl.to/token/rBQftsx8vp5ymLv9pJC188BDrZQdZKNYUW-4C4F564500000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 72% (excl. AMM) | 3503 |
| [XMASKATZ](https://xrpl.to/token/rBUC1LJP3Dm1sFERxWh9s6PW2qSYQQFKhF-584D41534B41545A000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 58 XRP) | 29 |
| [ZKT](https://xrpl.to/token/rD3ydFiRhdevPAbspLAhR5BvMi9QrvMp9j-ZKT) | FAIL_SAFETY | pool too small (xrpl.to TVL 55 XRP) | 28 |
| [PERCY](https://xrpl.to/token/rE2HYC1jehXeE9x5ze7NLnSFmGRLAEwt3-5045524359000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 2033 |
| [TIME](https://xrpl.to/token/rExSpmk2PAqxKRTT3mhjCrCpqVasBra5v8-54494D4500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6366 |
| [BOMB](https://xrpl.to/token/rG4HrAYnrT2ijoUsX4AUyQm2ocNXf4KWaU-424F4D4200000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 65 XRP) | 32 |
| [PQX](https://xrpl.to/token/rHXMH6ARceDPHK9PkAD7RbRfek8Pm9FxXg-PQX) | FAIL_SAFETY | pool too small (xrpl.to TVL 78 XRP) | 39 |
| [AIBABY](https://xrpl.to/token/rJZQFGazMQ9MEAFUYbPMvM8bLsLpA58t71-4149424142590000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 59 XRP) | 30 |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 42526 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 163628 |
| [KEKIUS](https://xrpl.to/token/rLWCx7obzMRbFfreNR6eScPz6GWj4xbr4v-4B454B4955530000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,390 XRP) | 1195 |
| [XRPLOL](https://xrpl.to/token/rMDfsTapNvFSo7irSe6gYpPmYj3EjqbcqF-5852504C4F4C0000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 395 XRP too low | 11923 |
| [QCAT](https://xrpl.to/token/rMdeGucgwqLpdTTTDnBW7e9g5WzQA8hDEN-5143415400000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 59 XRP) | 30 |
| [Cub](https://xrpl.to/token/rN5yEd16jvqcVW1UA4kZxZ3jUA9Es85QgD-Cub) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,856 XRP) | 928 |
| [STEAK](https://xrpl.to/token/rPW5rKNpbAhF2SyVgnUk14StRVbhHnaXqa-535445414B000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 31 XRP) | 15 |
| [SLY](https://xrpl.to/token/rPgMEb8z4BZ5eVj5Betpi34kV6GU1zMXgL-SLY) | FAIL_SAFETY | pool too small (xrpl.to TVL 58 XRP) | 29 |
| [Schmeckles](https://xrpl.to/token/rPxw83ZP6thv7KmG5DpAW4cDW55DZRZ9wu-5363686D65636B6C657300000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 485 XRP too low | 15714 |
| [XYZ](https://xrpl.to/token/rU5nUwkBUPx3MFPQSHmMnr9S9yg4g8cKLc-XYZ) | SKIP_ENTRY | not new and not top trending | 5620 |
| [MAG](https://xrpl.to/token/rXmagwMmnFtVet3uL26Q2iwk287SRvVMJ-MAG) | SKIP_ENTRY | not new and not top trending | 301542 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 5836 |
| [404](https://xrpl.to/token/raHJ4Jz9PYk356wWaDMYw79B17iWtfsSMi-404) | SKIP_ENTRY | not new and not top trending; 24h volume 246 XRP too low | 10905 |
| [gei](https://xrpl.to/token/raadqNCqPHhqpb5HEMBjbfFa21YYu9GWfW-gei) | FAIL_SAFETY | top-10 holders own 66% (excl. AMM) | 2463 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 50205 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 44631 |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 15987 |
| [589](https://xrpl.to/token/rfcasq9uRbvwcmLFvc4ti3j8Qt1CYCGgHz-589) | SKIP_ENTRY | not new and not top trending | 26519 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 136126 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60149 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 79267 |
| [Ouroboros](https://xrpl.to/token/rhAfzXHPjyZnXXdV4iM3A5jXod9QJDVvcw-4F75726F626F726F730000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,898 XRP) | 949 |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 517706 |
| [AMMPULSE](https://xrpl.to/token/rhND99KHRnmCDm47cRUShgNrqZFYQK12Z2-414D4D50554C5345000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 135 XRP) | 68 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
