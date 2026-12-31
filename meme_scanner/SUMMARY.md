# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-31T11:58:08+00:00** (UTC) · XRP/USD 0.7591 (bitstamp) · last discovery 2026-12-31T11:58:08+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$63.42** | **-36.58** | $4.99 | 6 / $58.44 | $-34.80 | $-1.56 | 48 / 92 (34%) | 146 (140) | +5.87 | -1.68 | 83.55 | +5.52 | $14.39 (0.36638) | 1.2 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$56.10** | **-43.90** | $7.34 | 5 / $48.76 | $-42.40 | $-1.24 | 47 / 104 (31%) | 156 (151) | -5.91 | -1.29 | 73.91 | -4.13 | $16.01 (0.43869) | 1.0 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$35.09** | **-64.91** | $5.35 | 3 / $29.74 | $-63.74 | $-0.26 | 179 / 449 (29%) | 631 (628) | -60.59 | -0.34 | 46.23 | -31.80 | $68.32 (1.68278) | 0.6 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$36.34** | **-63.66** | $6.31 | 3 / $30.03 | $-62.93 | $+0.03 | 141 / 265 (35%) | 409 (406) | -33.89 | -0.06 | 47.87 | -30.23 | $42.74 (1.33229) | 0.6 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 116.07 | +37.97 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$78.05** | **-21.95** | $58.23 | 2 / $19.82 | $-20.92 | $-0.18 | 124 / 164 (43%) | 290 (288) | -5.00 | -0.23 | 102.82 | +24.72 | $39.67 (1.45919) | 0.4 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$59.23** | **-40.77** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.000020 XRP/tx = max(0.00002, live open-ledger fee 1e-05), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (6)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-30T03:12 | $10.00 | 1.02 | 1.02 @ 32.5h | 1.00 |  |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.97 | 0.99 @ 7.9h | 0.96 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.88 | 0.98 @ 0.6h | 0.78 |  |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 1.01 | 1.06 @ 50.1h | 0.94 | top-10 holders own 31% |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | 2026-12-29T02:07 | $10.00 | 1.01 | 1.01 @ 50.1h | 1.00 |  |

### plus5 — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-31T11:43 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2026-12-29T09:26 | $10.00 | 1.02 | 1.05 @ 50.3h | 0.99 | only 26% of LP burned (liquidity can be pulled); top-10 holders own 36% |
| [ARMY](https://xrpl.to/token/rGG3wQ4kUzd7Jnmk1n5NWPZjjut62kCBfC-41524D5900000000000000000000000000000000) | 2026-12-29T09:26 | $10.00 | 1.04 | 1.04 @ 50.5h | 1.00 |  |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.97 | 0.99 @ 7.9h | 0.96 | only 0% of LP burned (liquidity can be pulled); top-10 holders own 42% |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-29T02:07 | $10.00 | 0.88 | 0.98 @ 0.6h | 0.78 |  |

### scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | 2026-12-31T11:43 | $10.00 | 1.00 | 1.00 @ 0.2h | 1.00 |  |
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-31T11:43 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 |  |
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | 2026-12-31T11:43 | $10.00 | 0.98 | 0.98 @ 0.2h | 0.98 | only 40% of LP burned (liquidity can be pulled) |

### slow_scalp — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-31T11:43 | $10.00 | 0.98 | 0.98 @ 0.2h | 0.98 |  | slow_scalp: new/top-15 trending, round trip 1.99% <= 2.0% |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | 2026-12-31T11:43 | $10.00 | 1.00 | 1.00 @ 0.2h | 1.00 |  | slow_scalp: new/top-15 trending, round trip 0.01% <= 2.0% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-30T23:21 | $10.00 | 1.01 | 1.01 @ 12.6h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.85% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (2)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | 2026-12-31T11:43 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | top-10 holders own 42% | dip_bounce: 25.8% below 24h high 6.41959e-05 XRP, age 47.5d |
| [AWU](https://xrpl.to/token/rGrxMm95RzEcfWBAYgYrkvN8ajge9PanGH-AWU) | 2026-12-31T11:43 | $10.00 | 0.99 | 0.99 @ 0.2h | 0.99 | only 43% of LP burned (liquidity can be pulled) | dip_bounce: 16.9% below 24h high 1.35102e-05 XRP, age 249.5d |

## How high do they run? (tracking only — no rule uses this)

1382 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 151 | 11% |
| ≥ +20% | 45 | 3% |
| ≥ +30% | 27 | 2% |
| ≥ +50% | 12 | 1% |
| ≥ +100% | 4 | 0% |

Median peak **x1.00** · median hours to peak **5.3h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 174 of 1382

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [ARMY](https://xrpl.to/token/r319FqohpKLwjtcV2mosyC5sy125fDk4uH-41524D5900000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 43112 |
| [SHROOMIES](https://xrpl.to/token/r4M4TzSypz2gRdS86hTM7oFcSs6yRmEPKZ-5348524F4F4D4945530000000000000000000000) | SKIP_ENTRY | not new and not top trending | 4077 |
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 50964 |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | SKIP_ENTRY | not new and not top trending | 7078 |
| [BEAR](https://xrpl.to/token/rBEARGUAsyu7tUw53rufQzFdWmJHpJEqFW-4245415200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 101236 |
| [Horizon](https://xrpl.to/token/rDKJWtrPqKiMBzK9FTVvebMVec7FJtJLx6-486F72697A6F6E00000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 424 XRP too low | 18675 |
| [TIME](https://xrpl.to/token/rExSpmk2PAqxKRTT3mhjCrCpqVasBra5v8-54494D4500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 6711 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 65% (excl. AMM) | 5401 |
| [AWU](https://xrpl.to/token/rGrxMm95RzEcfWBAYgYrkvN8ajge9PanGH-AWU) | SKIP_ENTRY | not new and not top trending | 3811 |
| [GRIM](https://xrpl.to/token/rHLRdLwXiBZSD53ZQz8ogGJz25LzNCCjSz-4752494D00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 415 XRP too low | 15816 |
| [GENESIS](https://xrpl.to/token/rJ3QYZZKrx42JePEWgQPdWm927jrDtp1V7-47454E4553495300000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,741 XRP) | 1370 |
| [Xoge](https://xrpl.to/token/rJMtvf5B3GbuFMrqybh5wYVXEH4QE8VyU1-586F676500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 5246 |
| [PUPPET](https://xrpl.to/token/rJfQFeHTZcnRsY4Ba5sJVKUhLs48E9apBn-5055505045540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 10044 |
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 43401 |
| [PEBU](https://xrpl.to/token/rKHaseFPFaaa9Hoaox9YkpmnHbcWH9Moon-5045425500000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 108 XRP) | 54 |
| [REAL](https://xrpl.to/token/rKVyXn1AhqMTvNA9hS6XkFjQNn2VE8Nz88-5245414C00000000000000000000000000000000) | FAIL_SAFETY | excluded tag: Scam | 4915 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 162602 |
| [RLEUR](https://xrpl.to/token/rL7N54C5X3dSQFmP5iDgt594u4eqHSr3xb-524C455552000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 693 XRP) | 346 |
| [Xmen](https://xrpl.to/token/rMFL2KuFPMuiujdbVGbMzNNjj5QKyd6dZf-586D656E00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 9243 |
| [HOOTS](https://xrpl.to/token/rNPWp2RX2GHVbFbG77k76Ak8nhKwrHu17b-484F4F5453000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 54% (excl. AMM) | 4360 |
| [SWARM](https://xrpl.to/token/rPeUGJhb6DrrTSRA8WPnae8fv4x3P6G7HS-535741524D000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 2670 |
| [Schmeckles](https://xrpl.to/token/rPxw83ZP6thv7KmG5DpAW4cDW55DZRZ9wu-5363686D65636B6C657300000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 367 XRP too low | 16969 |
| [MAG](https://xrpl.to/token/rXmagwMmnFtVet3uL26Q2iwk287SRvVMJ-MAG) | SKIP_ENTRY | not new and not top trending | 299413 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 4176 |
| [404](https://xrpl.to/token/raHJ4Jz9PYk356wWaDMYw79B17iWtfsSMi-404) | SKIP_ENTRY | not new and not top trending; 24h volume 423 XRP too low | 10429 |
| [gei](https://xrpl.to/token/raadqNCqPHhqpb5HEMBjbfFa21YYu9GWfW-gei) | FAIL_SAFETY | top-10 holders own 66% (excl. AMM) | 2532 |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 18127 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 49914 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 45001 |
| [LONE](https://xrpl.to/token/rfZXKgG4fKJw2SvwbdN7jBdA1mcv2XWV7g-4C4F4E4500000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 176 XRP) | 88 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 143104 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60231 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 79736 |
| [XRPBR](https://xrpl.to/token/rfnMuYiECGMAHUkZdDw5K1c7gVdoiqkmJC-5852504252000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 3139 |
| [Ouroboros](https://xrpl.to/token/rhAfzXHPjyZnXXdV4iM3A5jXod9QJDVvcw-4F75726F626F726F730000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,033 XRP) | 1016 |
| [PROMPTDEV](https://xrpl.to/token/rhNM8BV5WCzF2QBV9bjxid4aFZcFqpc2cc-50524F4D50544445560000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 79 XRP) | 39 |
| [XA3](https://xrpl.to/token/rnZL3Tbx3vXEH71Hz8zH3L732pRcNk7nm8-XA3) | FAIL_SAFETY | pool too small (xrpl.to TVL 2,753 XRP) | 1377 |
| [SPY](https://xrpl.to/token/rnmJEi7hzEL34R7x48e732qvSnmF5wsLtQ-SPY) | FAIL_SAFETY | top-10 holders own 79% (excl. AMM) | 10310 |
| [DECKS](https://xrpl.to/token/rpCcjG2p5G1aFyEazQ85WDzdsCp9tHFvk8-4445434B53000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 555 XRP) | 278 |
| [ITBEGINS](https://xrpl.to/token/rpY3htxeW3bneJfS6UB88b1VWDhM8KMoon-4954424547494E53000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 809 XRP) | 405 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
