# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-17T14:33:01+00:00** (UTC) · XRP/USD 0.7557 (bitstamp) · last discovery 2026-12-17T14:33:01+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$51.52** | **-48.48** | $1.30 | 5 / $50.23 | $-48.52 | $+0.23 | 35 / 82 (30%) | 122 (117) | -9.47 | -1.33 | 68.18 | -9.85 | $11.34 (0.30350) | 1.0 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$45.41** | **-54.59** | $4.89 | 4 / $40.51 | $-54.85 | $+0.51 | 34 / 97 (26%) | 135 (131) | -20.39 | -0.16 | 60.09 | -17.95 | $13.15 (0.41696) | 0.8 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$50.94** | **-49.06** | $31.10 | 2 / $19.85 | $-48.15 | $-0.15 | 137 / 352 (28%) | 491 (489) | -42.07 | -0.09 | 67.42 | -10.62 | $51.59 (1.28738) | 0.4 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$41.92** | **-58.08** | $1.78 | 4 / $40.14 | $-57.51 | $+0.14 | 119 / 228 (34%) | 351 (347) | -25.67 | -0.51 | 55.47 | -22.63 | $35.86 (1.20201) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 116.60 | +38.49 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$74.67** | **-25.33** | $64.79 | 1 / $9.88 | $-24.41 | $-0.12 | 104 / 148 (41%) | 253 (252) | -10.04 | -0.18 | 98.81 | +20.70 | $33.44 (1.32521) | 0.2 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$58.97** | **-41.03** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-16T19:43 | $10.00 | 1.00 | 1.00 @ 11.5h | 0.99 |  |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | 2026-12-16T09:49 | $10.00 | 0.95 | 0.99 @ 0.6h | 0.94 |  |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-16T09:49 | $10.00 | 0.98 | 0.99 @ 0.1h | 0.96 | only 27% of LP burned (liquidity can be pulled) |
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-16T09:49 | $10.00 | 0.92 | 0.98 @ 0.1h | 0.92 |  |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 1.06 | 1.20 @ 27.0h | 0.97 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |

### plus5 — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PIGEONS](https://xrpl.to/token/rfQVVT7X5FynwK87EczgP2T8RQXmQcQSf-504947454F4E5300000000000000000000000000) | 2026-12-16T09:49 | $10.00 | 0.92 | 0.98 @ 0.1h | 0.92 |  |
| [XYZ](https://xrpl.to/token/rU5nUwkBUPx3MFPQSHmMnr9S9yg4g8cKLc-XYZ) | 2026-12-16T09:49 | $10.00 | 1.03 | 1.03 @ 28.7h | 0.98 | top-10 holders own 40% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 1.06 | 1.20 @ 27.0h | 0.97 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | 2026-12-15T22:08 | $10.00 | 0.99 | 1.03 @ 12.3h | 0.98 |  |

### scalp — open positions (2)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-17T14:18 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 |  |
| [GRIM](https://xrpl.to/token/rHLRdLwXiBZSD53ZQz8ogGJz25LzNCCjSz-4752494D00000000000000000000000000000000) | 2026-12-17T14:18 | $10.00 | 1.00 | 1.00 @ 0.1h | 1.00 | top-10 holders own 34% |

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-17T14:18 | $10.00 | 0.98 | 0.98 @ 0.2h | 0.98 |  | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-17T14:18 | $10.00 | 0.99 | 0.99 @ 0.1h | 0.99 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% | slow_scalp: new/top-15 trending, round trip 1.40% <= 2.0% |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | 2026-12-17T01:04 | $10.00 | 1.00 | 1.00 @ 0.6h | 1.00 |  | slow_scalp: new/top-15 trending, round trip 0.08% <= 2.0% |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-16T19:52 | $10.00 | 1.00 | 1.00 @ 11.3h | 0.99 |  | slow_scalp: new/top-15 trending, round trip 0.44% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (1)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | 2026-12-17T07:11 | $10.00 | 0.99 | 0.99 @ 7.4h | 0.99 | only 15% of LP burned (liquidity can be pulled); top-10 holders own 49% | dip_bounce: 15.2% below 24h high 0.000660146 XRP, age 782.3d |

## How high do they run? (tracking only — no rule uses this)

1137 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 132 | 12% |
| ≥ +20% | 41 | 4% |
| ≥ +30% | 24 | 2% |
| ≥ +50% | 11 | 1% |
| ≥ +100% | 3 | 0% |

Median peak **x1.00** · median hours to peak **4.3h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 159 of 1137

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 58127 |
| [ARIES](https://xrpl.to/token/r4vGRsjjPfrNTU4oK73et7ncVdLEzXu3ei-4152494553000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 39 XRP) | 19 |
| [ZONK](https://xrpl.to/token/r68mfG1vqS4dNGowzsUq7iLJZC6W65BEJ-5A4F4E4B00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 57% (excl. AMM) | 2050 |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 28501 |
| [TOTO](https://xrpl.to/token/r9sH6YEVRyg8uYaKfyk1EfH36Lfq7a8PUD-544F544F00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 182 XRP too low | 19723 |
| [RAMP](https://xrpl.to/token/rBsaniKL1PeSLCfah8aSBscbKFPr19AGf9-52414D5000000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,633 XRP) | 1316 |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 397 XRP too low | 59546 |
| [GAY](https://xrpl.to/token/rDPoUxhUyby2QmhawYSs6ECVmKKvkfu1Jv-GAY) | FAIL_SAFETY | pool too small (xrpl.to TVL 267 XRP) | 133 |
| [GIANT](https://xrpl.to/token/rEHugdjR35uGnBovGR729yU8JXbT9wWc6t-4749414E54000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 810 XRP) | 405 |
| [SCHWATOSHI](https://xrpl.to/token/rEj5Xvy428DEmKBFATWW3mM2cT679Su33E-5343485741544F53484900000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 192 XRP) | 96 |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 215025 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 65% (excl. AMM) | 5550 |
| [SCAT](https://xrpl.to/token/rGVWzVLcHoS779RkNPFBCxg1XeAfKpZY76-5343415400000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 260 XRP) | 130 |
| [XRPCAT](https://xrpl.to/token/rJbVNMZbNeSXf2VJfuKFB7vprnyJRPEfXL-5852504341540000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 380 XRP) | 190 |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 41639 |
| [BRT](https://xrpl.to/token/rKHLVzVYTZahyrTxFfHxA3KBp61KXkfFPY-BRT) | FAIL_SAFETY | pool too small (xrpl.to TVL 69 XRP) | 34 |
| [SGT2](https://xrpl.to/token/rKUfG8Mrx16MdZh7ZmLHhkB4nN5vXi4yNV-5347543200000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 185 XRP) | 93 |
| [REAL](https://xrpl.to/token/rKVyXn1AhqMTvNA9hS6XkFjQNn2VE8Nz88-5245414C00000000000000000000000000000000) | FAIL_SAFETY | excluded tag: Scam | 4832 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 169345 |
| [GOATOSHI](https://xrpl.to/token/rL6vNAfrV7K6TPisUP8jp5dnbBkG2zdfkH-474F41544F534849000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 245 XRP) | 122 |
| [CATZILLA](https://xrpl.to/token/rLpQq3kDN8XU1Cv5PFoqqfoqpwYFSZBz51-4341545A494C4C41000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 367 XRP) | 184 |
| [BXE](https://xrpl.to/token/rM1J2Mc2eCSFpCz5QXxhDG2KWkGQWgy87r-BXE) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,753 XRP) | 877 |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 9374 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 55% (excl. AMM) | 3536 |
| [COPE](https://xrpl.to/token/rPLUfpGQtr75kCZxCK3fhPQyBue1GR8DuZ-434F504500000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 62% (excl. AMM) | 3145 |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | FAIL_SAFETY | pool 1,658 XRP < 2,000 | 1658 |
| [RUG](https://xrpl.to/token/rUnzTAWSTfzxv2spUuo8DrnUCT933KxUoo-RUG) | FAIL_SAFETY | top-10 holders own 57% (excl. AMM) | 10241 |
| [XPM](https://xrpl.to/token/rXPMxBeefHGxx2K7g5qmmWq3gFsgawkoa-XPM) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 224828 |
| [XSIM](https://xrpl.to/token/rXsimQQ4qTZaPhpqZvGqwVFMgTRMEgQwY-5853494D00000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 359 XRP) | 179 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 122043 |
| [XRPCAT](https://xrpl.to/token/rah9u8VtsvFbRjoKtFD3QttMdtHqZjses4-5852504341540000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,947 XRP) | 974 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 51655 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 38668 |
| [SOIL](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-534F494C00000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 21777 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 134317 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60668 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 81076 |
| [xSPECTAR](https://xrpl.to/token/rh5jzTCdMRCVjQ7LT6zucjezC47KATkuvv-7853504543544152000000000000000000000000) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 8331 |
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 99999 |
| [DONNIE](https://xrpl.to/token/rhhaVvZF69sQBgiDuM2avL2pbrryT5cGTF-444F4E4E49450000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 18912 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
