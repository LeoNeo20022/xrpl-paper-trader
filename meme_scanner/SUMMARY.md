# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-15T22:18:12+00:00** (UTC) · XRP/USD 0.7527 (bitstamp) · last discovery 2026-12-15T22:18:12+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$53.66** | **-46.34** | $3.64 | 5 / $50.02 | $-46.17 | $+0.02 | 34 / 79 (30%) | 118 (113) | -9.58 | +1.98 | 71.29 | -6.74 | $10.88 (0.30318) | 1.0 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$45.45** | **-54.55** | $5.59 | 4 / $39.85 | $-54.15 | $-0.15 | 34 / 95 (26%) | 133 (129) | -21.02 | +0.76 | 60.38 | -17.65 | $12.85 (0.41680) | 0.8 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$52.75** | **-47.25** | $23.01 | 3 / $29.74 | $-46.26 | $-0.26 | 131 / 343 (28%) | 477 (474) | -39.30 | -0.38 | 70.08 | -7.95 | $50.05 (1.21565) | 0.6 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$43.12** | **-56.88** | $2.59 | 4 / $40.53 | $-56.71 | $+0.53 | 117 / 223 (34%) | 344 (340) | -24.80 | +0.47 | 57.29 | -20.82 | $35.01 (1.18129) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 117.07 | +38.96 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$74.93** | **-25.07** | $46.10 | 3 / $28.83 | $-23.10 | $-1.17 | 103 / 145 (42%) | 251 (248) | -8.54 | -1.71 | 99.55 | +21.45 | $32.84 (1.31489) | 0.6 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$58.73** | **-41.27** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-13T16:18 | $10.00 | 1.00 | 1.03 @ 34.9h | 0.94 | top-10 holders own 31% |
| [scrap](https://xrpl.to/token/rGHtYnnigyuaHehWGfAdoEhkoirkGNdZzo-7363726170000000000000000000000000000000) | 2026-12-13T02:18 | $10.00 | 1.07 | 1.08 @ 28.3h | 1.00 |  |
| [Schmeckles](https://xrpl.to/token/rPxw83ZP6thv7KmG5DpAW4cDW55DZRZ9wu-5363686D65636B6C657300000000000000000000) | 2026-12-13T02:18 | $10.00 | 1.01 | 1.01 @ 68.0h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 32% |
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | 2026-12-13T02:18 | $10.00 | 1.09 | 1.16 @ 48.9h | 0.98 | only 39% of LP burned (liquidity can be pulled) |

### plus5 — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 |  |
| [scrap](https://xrpl.to/token/rGHtYnnigyuaHehWGfAdoEhkoirkGNdZzo-7363726170000000000000000000000000000000) | 2026-12-13T02:18 | $10.00 | 1.07 | 1.08 @ 28.3h | 1.00 |  |
| [Schmeckles](https://xrpl.to/token/rPxw83ZP6thv7KmG5DpAW4cDW55DZRZ9wu-5363686D65636B6C657300000000000000000000) | 2026-12-13T02:18 | $10.00 | 1.01 | 1.01 @ 68.0h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 32% |

### scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 |  |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [XYZ](https://xrpl.to/token/rU5nUwkBUPx3MFPQSHmMnr9S9yg4g8cKLc-XYZ) | 2026-12-15T22:08 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | top-10 holders own 42% |

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 |  | slow_scalp: new/top-15 trending, round trip 0.69% <= 2.0% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-15T02:40 | $10.00 | 1.03 | 1.03 @ 19.5h | 0.98 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% | slow_scalp: new/top-15 trending, round trip 1.40% <= 2.0% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-15T02:40 | $10.00 | 1.01 | 1.01 @ 19.5h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.90% <= 2.0% |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-15T02:40 | $10.00 | 1.01 | 1.01 @ 19.6h | 1.00 |  | slow_scalp: new/top-15 trending, round trip 0.00% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [YAGA](https://xrpl.to/token/rpYYe5GQWX7hEPkyMGuDnaCvYM74BxtBLL-5941474100000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | top-10 holders own 33% | dip_bounce: 16.6% below 24h high 4.35791e-06 XRP, age 772.9d |
| [CIRCLE](https://xrpl.to/token/rKtZqPGaiW8ejjaUccf13WuZLEXdzSz2CE-434952434C450000000000000000000000000000) | 2026-12-15T02:40 | $10.00 | 0.91 | 0.97 @ 0.1h | 0.91 |  | dip_bounce: 29.4% below 24h high 0.000100471 XRP, age 573.5d |
| [X](https://xrpl.to/token/ruxT12tH2mrccHFDjnjqWyGfAxYxYMHLA-5800000000000000000000000000000000000000) | 2026-12-15T02:40 | $10.00 | 0.98 | 0.98 @ 19.6h | 0.98 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 49% | dip_bounce: 15.1% below 24h high 0.000106195 XRP, age 704.1d |

## How high do they run? (tracking only — no rule uses this)

1114 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 131 | 12% |
| ≥ +20% | 40 | 4% |
| ≥ +30% | 24 | 2% |
| ≥ +50% | 11 | 1% |
| ≥ +100% | 3 | 0% |

Median peak **x1.00** · median hours to peak **4.2h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 156 of 1114

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [Laugh](https://xrpl.to/token/r32nbPw6cyt3KdxinB4ua6WSLRrrF4SXAC-4C61756768000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 11245 |
| [SHROOMIES](https://xrpl.to/token/r4M4TzSypz2gRdS86hTM7oFcSs6yRmEPKZ-5348524F4F4D4945530000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 343 XRP too low | 3684 |
| [BLUE](https://xrpl.to/token/r4RyVdi2HTRM255khUszqnCNDA7CpfpexV-424C554500000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 802 XRP) | 401 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 58199 |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 28227 |
| [ARIES](https://xrpl.to/token/r4vGRsjjPfrNTU4oK73et7ncVdLEzXu3ei-4152494553000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 137 XRP) | 69 |
| [GOAT](https://xrpl.to/token/r96Ny5BTU3z4Aw4BfiMJ7RTgDa5iE17u9t-474F415400000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 85% (excl. AMM) | 28839 |
| [SMF](https://xrpl.to/token/rBs3Cqm77hkcDBYahCYCDw14map6xPowd9-SMF) | FAIL_SAFETY | pool too small (xrpl.to TVL 34 XRP) | 17 |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 374 XRP too low | 60002 |
| [PFT](https://xrpl.to/token/rD6DkdnZGaTygQ2PEgyzquoBD5rCYGsqpf-PFT) | FAIL_SAFETY | pool too small (xrpl.to TVL 56 XRP) | 28 |
| [Horizon](https://xrpl.to/token/rDKJWtrPqKiMBzK9FTVvebMVec7FJtJLx6-486F72697A6F6E00000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 303 XRP too low | 18551 |
| [GAY](https://xrpl.to/token/rDPoUxhUyby2QmhawYSs6ECVmKKvkfu1Jv-GAY) | FAIL_SAFETY | pool too small (xrpl.to TVL 524 XRP) | 262 |
| [SCHWATOSHI](https://xrpl.to/token/rEj5Xvy428DEmKBFATWW3mM2cT679Su33E-5343485741544F53484900000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 232 XRP) | 116 |
| [U589](https://xrpl.to/token/rG9D3yWvqA36r63KU2fqUdTNU9wWaz3GfZ-5535383900000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 754 XRP) | 377 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 64% (excl. AMM) | 6522 |
| [ANGEL](https://xrpl.to/token/rJH8zQyBfbRbufemefGpv6wDG9Pux4fq3F-414E47454C000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,643 XRP) | 822 |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 115 XRP too low | 41792 |
| [NIGHTFALL](https://xrpl.to/token/rKSRMEYtTV81rLqfHfVAjT99gXrcrWryZW-4E4947485446414C4C0000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,746 XRP) | 873 |
| [REAL](https://xrpl.to/token/rKVyXn1AhqMTvNA9hS6XkFjQNn2VE8Nz88-5245414C00000000000000000000000000000000) | FAIL_SAFETY | excluded tag: Scam | 5270 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 171491 |
| [GOATOSHI](https://xrpl.to/token/rL6vNAfrV7K6TPisUP8jp5dnbBkG2zdfkH-474F41544F534849000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 183 XRP) | 91 |
| [PUNX](https://xrpl.to/token/rLJQQctWoqmUuTon7VFfN2g4chQKbUn9YN-50554E5800000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,541 XRP) | 1270 |
| [XGC](https://xrpl.to/token/rM4qkDcRyMDks5v1hYakKnLbTeppmgCpM1-XGC) | SKIP_ENTRY | not new and not top trending | 3675 |
| [XRPLOL](https://xrpl.to/token/rMDfsTapNvFSo7irSe6gYpPmYj3EjqbcqF-5852504C4F4C0000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 120 XRP too low | 11450 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 55% (excl. AMM) | 3671 |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 3,124 XRP) | 1562 |
| [XPM](https://xrpl.to/token/rXPMxBeefHGxx2K7g5qmmWq3gFsgawkoa-XPM) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 225052 |
| [MAG](https://xrpl.to/token/rXmagwMmnFtVet3uL26Q2iwk287SRvVMJ-MAG) | SKIP_ENTRY | not new and not top trending; 24h volume 327 XRP too low | 307662 |
| [XSIM](https://xrpl.to/token/rXsimQQ4qTZaPhpqZvGqwVFMgTRMEgQwY-5853494D00000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 461 XRP) | 230 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 119386 |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | SKIP_ENTRY | not new and not top trending | 72274 |
| [404](https://xrpl.to/token/raHJ4Jz9PYk356wWaDMYw79B17iWtfsSMi-404) | SKIP_ENTRY | not new and not top trending; 24h volume 242 XRP too low | 11329 |
| [gei](https://xrpl.to/token/raadqNCqPHhqpb5HEMBjbfFa21YYu9GWfW-gei) | FAIL_SAFETY | top-10 holders own 61% (excl. AMM) | 2413 |
| [XTR](https://xrpl.to/token/rafe4x2fTrgFXauqEfmyjHDmhFgqB1YYGv-XTR) | SKIP_ENTRY | not new and not top trending | 2535 |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 11991 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 51800 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 38967 |
| [SOIL](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-534F494C00000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 21879 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 133448 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60644 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
