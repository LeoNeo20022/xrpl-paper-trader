# XRPL meme scanner — PAPER ONLY (PAPER-NOT-ON-LEDGER)

Log-only experiment: no wallet, no keys, no orders. Every number below is simulated from public data.
Data by <a href="https://xrpl.to">xrpl.to</a> (token discovery); safety checks and prices from the public XRP Ledger.

Last run: **2026-12-19T20:43:43+00:00** (UTC) · XRP/USD 0.7902 (bitstamp) · last discovery 2026-12-19T20:43:43+00:00 (UTC, every run, API key) · xrpl.to credits used by last discovery: 4

## Bankrolls — scoreboard is USD/RLUSD (each strategy has its own $100, $10 per trade)

| Strategy | Rule | Started (UTC) | **Equity USD** | **vs $100** | Cash | Open (n / value) | Realized USD | Unrealized USD | Wins / losses (win rate) | Trades (closed) | Realized XRP | Unrealized XRP | Equity XRP | vs start XRP | Fees paid USD (network XRP) | Reserve locked XRP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| hold | ½ at +100%, stop −50%, 72h | 2026-10-24 11:16 | **$54.26** | **-45.74** | $3.82 | 5 / $50.44 | $-45.99 | $+0.44 | 39 / 83 (32%) | 127 (122) | -10.71 | +0.49 | 68.67 | -9.36 | $11.88 (0.30390) | 1.0 |
| plus5 | all at +50%, stop −50%, 72h | 2026-10-24 11:16 | **$47.19** | **-52.81** | $6.24 | 4 / $40.95 | $-53.51 | $+0.95 | 37 / 98 (27%) | 139 (135) | -21.34 | +0.72 | 59.72 | -18.31 | $13.60 (0.41728) | 0.8 |
| scalp | +20% / −10% / 60 min | 2026-10-24 11:16 | **$49.83** | **-50.17** | $30.24 | 2 / $19.59 | $-48.97 | $-0.41 | 148 / 365 (29%) | 515 (513) | -43.43 | -0.54 | 63.06 | -14.97 | $54.11 (1.37959) | 0.4 |
| slow_scalp | new/top-15 trending, round trip ≤2%; +8% / −6% / 24h (was 6h until Oct 25) | 2026-10-24 13:37 | **$42.68** | **-57.32** | $2.24 | 4 / $40.44 | $-57.05 | $+0.44 | 123 / 234 (34%) | 361 (357) | -27.85 | +0.36 | 54.02 | -24.08 | $36.61 (1.22297) | 0.8 |
| breakout — **paused Oct 26 (low win rate)** | up ≥10% in 1h + rising volume; trailing stop 8% below high / 24h | 2026-10-24 13:37 | **$88.11** | **-11.89** | $88.11 | 0 / $0.00 | $-11.85 | $+0.00 | 5 / 16 (24%) | 21 (21) | -9.81 | +0.00 | 111.51 | +33.41 | $2.25 (0.06334) | 0.0 |
| dip_bounce | >3 days old, ≥15% below 24h high; +10% / −10% / 24h | 2026-10-24 13:37 | **$73.44** | **-26.56** | $44.02 | 3 / $29.42 | $-25.16 | $-0.58 | 106 / 149 (42%) | 258 (255) | -11.76 | -0.78 | 92.95 | +14.85 | $34.11 (1.35565) | 0.6 |
| *baseline: keep $100 in XRP* | buy XRP at $1.2815, hold | 2026-10-24 11:16 | **$61.66** | **-38.34** | – | – | – | – | – | – | – | – | 78.03 | +0.00 | – | – |

**All P/L above is after fees.** Fees paid = AMM pool fee + price impact (slippage) + issuer transfer fee + XRPL network fee, as if each tx were a plain transaction signed in Xaman (network fee now 0.010000 XRP/tx = max(0.00002, live open-ledger fee 0.036775), cap 0.01). Each buy = TrustSet + swap; each exit = swap; a full exit also removes the trust line (TrustSet). TrustSet fees are charged from Oct 24 ~14:30 UTC on; earlier network fees were 0.000012 XRP per swap. Reserve locked = 0.2 XRP per open trust line: held by the ledger and returned when the line is removed, so it is not a cost. Not included: Xaman's own 0.8% service fee on swaps/DEX trades (see README).

Cash is kept in USD at each fill. Values are net of AMM pool fee, price impact, issuer transfer fee and network fee (open positions valued at what selling right now would return). Equity XRP = equity USD ÷ current XRP/USD; start XRP = $100 at the start price. Each strategy is an independent hypothetical: their buys of the same token are each simulated against the same pool. Exits fire at the price seen at each ~5-min poll, so real fills could be better or worse than the trigger level. The 3 newer strategies started later than hold/plus5/scalp (see Started), so compare them per day, not just by total.

### hold — open positions (5)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [PROFIT](https://xrpl.to/token/rJwLNwaBUh9a7ajk9FeeLAuA791wVe3oyg-50524F4649540000000000000000000000000000) | 2026-12-19T20:23 | $10.00 | 0.98 | 0.98 @ 0.1h | 0.98 | only 50% of LP burned (liquidity can be pulled); top-10 holders own 33% |
| [GRIM](https://xrpl.to/token/rHLRdLwXiBZSD53ZQz8ogGJz25LzNCCjSz-4752494D00000000000000000000000000000000) | 2026-12-19T12:53 | $10.00 | 1.00 | 1.00 @ 4.7h | 1.00 | top-10 holders own 35% |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-19T12:53 | $10.00 | 0.98 | 0.99 @ 0.1h | 0.98 | top-10 holders own 31% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-19T12:53 | $10.00 | 1.02 | 1.02 @ 7.7h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 36% |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | 2026-12-18T22:31 | $10.00 | 1.06 | 1.06 @ 21.9h | 1.00 | only 24% of LP burned (liquidity can be pulled) |

### plus5 — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [GRIM](https://xrpl.to/token/rHLRdLwXiBZSD53ZQz8ogGJz25LzNCCjSz-4752494D00000000000000000000000000000000) | 2026-12-19T12:53 | $10.00 | 1.00 | 1.00 @ 4.7h | 1.00 | top-10 holders own 35% |
| [DeepTide](https://xrpl.to/token/rnHDzEH4xyW6u4LbXqDoX1uk36v5ovhbFi-4465657054696465000000000000000000000000) | 2026-12-19T12:53 | $10.00 | 0.98 | 0.99 @ 0.1h | 0.98 | top-10 holders own 31% |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | 2026-12-18T22:31 | $10.00 | 1.06 | 1.06 @ 21.9h | 1.00 | only 24% of LP burned (liquidity can be pulled) |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-18T22:31 | $10.00 | 1.02 | 1.02 @ 21.9h | 0.99 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% |

### scalp — open positions (2)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings |
|---|---|---|---|---|---|---|
| [XRPB](https://xrpl.to/token/rsEaYfqdZKNbD3SK55xzcjPm3nDrMj4aUT-5852504200000000000000000000000000000000) | 2026-12-19T20:33 | $10.00 | 0.98 | 0.98 @ 0.2h | 0.98 | top-10 holders own 41% |
| [SEAL](https://xrpl.to/token/r4pXXQzJ8soYSX4QKeeW4BzRQS1PCtVYLJ-5345414C00000000000000000000000000000000) | 2026-12-19T20:23 | $10.00 | 0.97 | 0.98 @ 0.1h | 0.97 |  |

### slow_scalp — open positions (4)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [PHNIX](https://xrpl.to/token/rDFXbW2ZZCG5WgPtqwNiA2xZokLMm9ivmN-50484E4958000000000000000000000000000000) | 2026-12-19T20:23 | $10.00 | 1.00 | 1.00 @ 0.2h | 1.00 |  | slow_scalp: new/top-15 trending, round trip 0.44% <= 2.0% |
| [DROP](https://xrpl.to/token/rszenFJoDdiGjyezQc8pME9KWDQH43Tswh-44524F5000000000000000000000000000000000) | 2026-12-19T12:53 | $10.00 | 1.00 | 1.00 @ 7.5h | 0.99 | only 27% of LP burned (liquidity can be pulled) | slow_scalp: new/top-15 trending, round trip 0.92% <= 2.0% |
| [GRIM](https://xrpl.to/token/rHLRdLwXiBZSD53ZQz8ogGJz25LzNCCjSz-4752494D00000000000000000000000000000000) | 2026-12-19T01:55 | $10.00 | 1.01 | 1.02 @ 5.3h | 1.00 | top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.05% <= 2.0% |
| [PLX](https://xrpl.to/token/rGLEgQdktoN4Be5thhk6seg1HifGPBxY5Q-PLX) | 2026-12-18T22:46 | $10.00 | 1.02 | 1.02 @ 21.8h | 0.98 | only 11% of LP burned (liquidity can be pulled); top-10 holders own 35% | slow_scalp: new/top-15 trending, round trip 0.93% <= 2.0% |

### breakout (paused Oct 26 (low win rate), exits only) — open positions (0)

None.

### dip_bounce — open positions (3)

| Token | Bought (UTC) | Cost | Now (net, x) | Peak (x, h after buy) | Low (x) | Warnings | Why bought |
|---|---|---|---|---|---|---|---|
| [SENT](https://xrpl.to/token/rspYcqzdPTjaUPmWg9i1vK5LJLSyfJUpH4-53454E5400000000000000000000000000000000) | 2026-12-19T20:43 | $10.00 | 1.00 | – | – | top-10 holders own 34% | dip_bounce: 24.1% below 24h high 0.0232471 XRP, age 633.6d |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | 2026-12-19T20:23 | $10.00 | 0.98 | 0.99 @ 0.2h | 0.98 | only 29% of LP burned (liquidity can be pulled); top-10 holders own 33% | dip_bounce: 18.5% below 24h high 5.07072e-07 XRP, age 451.6d |
| [WALRUS](https://xrpl.to/token/rHYYwa8esP5eJCiWnSVY7STTHVH1iQVKqR-57414C5255530000000000000000000000000000) | 2026-12-19T20:23 | $10.00 | 0.97 | 0.97 @ 0.1h | 0.97 | top-10 holders own 35% | dip_bounce: 16.8% below 24h high 0.000336714 XRP, age 476.9d |

## How high do they run? (tracking only — no rule uses this)

1181 unique buys (same token + buy time counted once across strategies, using whichever strategy watched it longest/highest). Multiples are **net** (what selling the whole $10 buy would return, after pool fee, slippage, transfer and network fee), seen at the ~5-min polls; buys made before Oct 25 were backfilled from xrpl.to 5-min candles (approximate).

| Reached at any point | Buys | Share |
|---|---|---|
| ≥ +10% | 133 | 11% |
| ≥ +20% | 41 | 3% |
| ≥ +30% | 24 | 2% |
| ≥ +50% | 11 | 1% |
| ≥ +100% | 3 | 0% |

Median peak **x1.00** · median hours to peak **4.3h** · best x3.18 · median low x0.98 · ≤ −10% at some point: 160 of 1181

## Recently rejected (latest verdict per token)

| Token | Verdict | Reasons | Pool XRP |
|---|---|---|---|
| [YELLOW](https://xrpl.to/token/r4ZosXJjnRikUaRyTTAjTx84Si6NJhaazf-59454C4C4F570000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 58945 |
| [CNS](https://xrpl.to/token/r4tQnePn6NDdfcCYEbKhPu97jUQsyTSWBB-CNS) | SKIP_ENTRY | not new and not top trending | 2891 |
| [Teddy](https://xrpl.to/token/r9Qk4VGodriw2xKLG9sRbTXWgknkz9TkDd-5465646479000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 25708 |
| [BRAD](https://xrpl.to/token/rBRAD8ntFu3yFhpoo7uLjj4EbVi2UQ1EMR-4252414400000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,950 XRP) | 975 |
| [CULT](https://xrpl.to/token/rCULtAKrKbQjk1Tpmg5hkw4dpcf9S9KCs-43554C5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 288 XRP too low | 59339 |
| [@xenaxrp](https://xrpl.to/token/rEXmyJroyyqFaEzWTmfNUgFoV7RvHRXmVi-4078656E61787270000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 185 XRP) | 92 |
| [RIZL](https://xrpl.to/token/rGGTx2B14imh3fCu1HAWQbiZTA6Uit2GbH-52495A4C00000000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 64% (excl. AMM) | 5396 |
| [LIONS](https://xrpl.to/token/rGHtf1GTfXEXSPxmZfnQrUMGUpajYqAuzS-4C494F4E53000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 4270 |
| [WALRUS](https://xrpl.to/token/rHYYwa8esP5eJCiWnSVY7STTHVH1iQVKqR-57414C5255530000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 2342 |
| [LEMON](https://xrpl.to/token/rJKPxieyaK5RsbsXG5SfV5jwJMsoqn2CRk-4C454D4F4E000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 30 XRP) | 15 |
| [Xoge](https://xrpl.to/token/rJMtvf5B3GbuFMrqybh5wYVXEH4QE8VyU1-586F676500000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 4800 |
| [XLM](https://xrpl.to/token/rKiCet8SdvWxPXnAgYarFUXMh1zCPz432Y-XLM) | FAIL_SAFETY | issuer not blackholed (can still mint/freeze) | 167293 |
| [tom](https://xrpl.to/token/rLeoKQq5YRwPicXsiwuiuB31c9UsMkMoQz-tom) | FAIL_SAFETY | pool too small (xrpl.to TVL 402 XRP) | 201 |
| [XRPH](https://xrpl.to/token/rM8hNqA3jRJ5Zgp3Xf3xzdZcx2G37guiZk-5852504800000000000000000000000000000000) | FAIL_SAFETY | pool 1,719 XRP < 2,000 | 1719 |
| [FARM](https://xrpl.to/token/rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU-4641524D00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 46852 |
| [XPM](https://xrpl.to/token/rXPMxBeefHGxx2K7g5qmmWq3gFsgawkoa-XPM) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 226035 |
| [EVR](https://xrpl.to/token/ra9g3LAJm9xJu8Awe7oWzR6VXFB1mpFtSe-EVR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 133102 |
| [ATM](https://xrpl.to/token/raDZ4t8WPXkmDfJWMLBcNZmmSHmBC523NZ-ATM) | SKIP_ENTRY | not new and not top trending | 72258 |
| [XTR](https://xrpl.to/token/rafe4x2fTrgFXauqEfmyjHDmhFgqB1YYGv-XTR) | SKIP_ENTRY | not new and not top trending; 24h volume 485 XRP too low | 2749 |
| [NORTH](https://xrpl.to/token/razRVbPbtNtFt5TTa63XE122uRzoYooEpJ-4E4F525448000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 12994 |
| [FLR](https://xrpl.to/token/rcxJwVnftZzXqyH9YheB8TgeiZUhNo1Eu-FLR) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 50977 |
| [SLT](https://xrpl.to/token/rfGCeDUdtbzKbXfgvrpG745qdC1hcZBz8S-SLT) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 41838 |
| [589](https://xrpl.to/token/rfcasq9uRbvwcmLFvc4ti3j8Qt1CYCGgHz-589) | SKIP_ENTRY | not new and not top trending | 25406 |
| [SOIL](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-534F494C00000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 22032 |
| [WETH](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-5745544800000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 137353 |
| [mXRP](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-6D58525000000000000000000000000000000000) | FAIL_SAFETY | issuer not blackholed (can still mint) | 60668 |
| [SHX](https://xrpl.to/token/rfmS3zqrQrka8wVyhXifEeyTwe8AMz2Yhw-SHX) | FAIL_SAFETY | issuer not blackholed (can still mint) | 81966 |
| [FUZZY](https://xrpl.to/token/rhCAT4hRdi2Y9puNdkpMzxrdKa5wkppR62-46555A5A59000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 516714 |
| [BOX](https://xrpl.to/token/rhLJ2ma5pScsxVhL5EQr71w3FgASVLwP84-BOX) | SKIP_ENTRY | not new and not top trending | 7532 |
| [BCHAMP](https://xrpl.to/token/rhYhn7s6z4HAfuJm7ehuSE7wxepRoUPwpi-424348414D500000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 95917 |
| [DONNIE](https://xrpl.to/token/rhhaVvZF69sQBgiDuM2avL2pbrryT5cGTF-444F4E4E49450000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 485 XRP too low | 19160 |
| [HEROES](https://xrpl.to/token/rnMRqB8KgCFzaezP11AavUfJQstfCkNoAZ-4845524F45530000000000000000000000000000) | FAIL_SAFETY | top-10 holders own 60% (excl. AMM) | 6414 |
| [SISU](https://xrpl.to/token/rne1PhBYfjNLQc9E5Vp1MmX6WaEdR7zEVB-5349535500000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 542 XRP) | 271 |
| [XGO!](https://xrpl.to/token/rnucXjMr92b229V2KHgjG6V1Hz3JjsgqQN-58474F2100000000000000000000000000000000) | FAIL_SAFETY | pool too small (xrpl.to TVL 1,224 XRP) | 612 |
| [BERT](https://xrpl.to/token/rpwAnF1mMZRszxdinETFHwzGQiPgsv3jHR-4245525400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 303 XRP too low | 23590 |
| [XRPB](https://xrpl.to/token/rsEaYfqdZKNbD3SK55xzcjPm3nDrMj4aUT-5852504200000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 4008 |
| [SENT](https://xrpl.to/token/rspYcqzdPTjaUPmWg9i1vK5LJLSyfJUpH4-53454E5400000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending | 2075 |
| [XAH](https://xrpl.to/token/rswh1fvyLqHizBS2awu1vs6QcmwTBd9qiv-XAH) | FAIL_SAFETY | not a meme (stablecoin/major/KYC issuer) | 117802 |
| [BURN](https://xrpl.to/token/rwgNTwrsZKPe7xYCy4emjFAYpgnuioHSkd-4255524E00000000000000000000000000000000) | SKIP_ENTRY | not new and not top trending; 24h volume 146 XRP too low | 21520 |
| [404](https://xrpl.to/token/raHJ4Jz9PYk356wWaDMYw79B17iWtfsSMi-404) | SKIP_ENTRY | not new and not top trending; 24h volume 290 XRP too low | 11334 |

Logs: `logs/candidates.csv`, `logs/signals.csv` (entry decisions of the 3 newer strategies), `logs/paper_buys.csv`, `logs/exits.csv`. Thresholds: `config.json`. Method: `README.md`.
