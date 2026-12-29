# How we measured trading returns and risk

[Overview](README.md) · [Featured portfolio](data/featured-daily.csv) · [PJM comparison](data/trio-daily.csv) · [Seven-market daily results](data/daily.csv)

**All results are simulations.** We developed the strategies and chose the combination with knowledge of 2023–2026. The analysis includes modeled own-price impact and trading charges. It excludes cash interest, overhead and partner compensation. Neither live fills nor future returns are established.

## Featured portfolio

We add the three separately funded accounts on every shared delivery day. The common window covers March 3, 2023 through December 27, 2026. We exclude ERCOT Virtual to avoid counting overlapping trades or assuming shared credit.

| Account | Modeled funding |
|:---|---:|
| [ERCOT PTP Long + Short](https://github.com/jameskim247/ptp-track-record/blob/main/data/portfolios/long-short/daily.csv) | $2,717,408.98 |
| [SPP Virtual Long + Short](https://github.com/jameskim247/spp-track-record/blob/main/data/portfolios/long-short/daily.csv) | $4,101,508.42 |
| [MISO Virtual Balanced](https://github.com/jameskim247/miso-track-record/blob/main/data/strategies/balanced/daily.csv) | $2,396,127.40 |
| **Total** | **$9,215,044.80** |

Trading P&L of **$30,570,924.81** over 1,396 days gives **$7,993,114.30** per year using 365 days. Dividing that annual figure by the sum of each account’s full-record funding gives **86.74%** annual trading ROC. The largest decline from a running peak, including the opening zero balance, was **−$482,832.88** on June 24, 2025, or **−5.24%** of funding. The funding estimate uses observed history and can change as new information arrives.

## Daily record checks

Each product’s daily ID links to its private order record. A portfolio within one product has its own ID. The ID identifies the orders and does not establish execution or the time of submission.

Each file below adds a combined ID using the component IDs in the order shown. B, L and S mean Balanced, Long and Short. LS is the joint Long + Short strategy.

| File | Product / selection, in order |
|:---|:---|
| data/featured-daily.csv | ercot_ptp / LS, spp / LS, miso / B |
| data/daily.csv | ercot_ptp / LS, spp / LS, pjm_virtual / B, pjm_utc / B, miso / S, caiso / S, isone / S, nyiso / S |
| data/pjm-joint.csv | pjm_virtual / B, pjm_utc / B |
| data/trio-daily.csv | ercot_ptp / LS, spp / LS, pjm_virtual / B, pjm_utc / B |
| data/product-daily.csv | ercot_ptp / LS, ercot_virtual / B, spp / LS, pjm_virtual / B, pjm_utc / B, miso / S, caiso / S, isone / S, nyiso / S |

To reproduce an ID, take the lowercase hexadecimal SHA-256 of the UTF-8 JSON array ["currentiq-rollup-v1",file,date,components]. Use the relative file path above, an ISO date and an ordered array of [product,selection,decision_id] arrays. Encode all values as strings, without spaces between JSON tokens or a trailing newline. The IDs stay stable when only settlement prices change. Use Git history to compare result versions.

## Additional comparison with PJM


The example combines ERCOT point-to-point trades, SPP virtual trades and one PJM account covering Virtual Balanced and UTC Balanced together. Each market uses its own capital. Multiple strategies in the same market enter the auction together, so their combined result can differ from the sum of the individual strategies.

The latest shared window runs from January 1, 2023 through December 27, 2026. The simulated total was **$36,250,719.89** over 1,457 days.

| Measure | Calculation | Result |
|:---|:---|---:|
| Annualized trading P&L | Total P&L × 365 ÷ 1,457 | $9,081,340.26 |
| Annualized trading ROC | Annualized trading P&L ÷ $9,450,381.81 | 96.09% |
| Maximum drawdown | Largest decline from a prior peak ÷ $9,450,381.81 | −4.53% |

| Account | Modeled capital through December 27, 2026 |
|:---|---:|
| ERCOT PTP Long + Short | $2,717,408.98 |
| SPP Long + Short | $4,101,508.42 |
| PJM Virtual Balanced + UTC Balanced | $2,631,464.41 |
| **Total** | **$9,450,381.81** |

The largest decline from a previous peak, including an opening peak of zero, was $428,252.57. Each account has separate funding and uses its own peak operating cash, subject to a $1 million planning floor, plus twice its maximum trading drawdown. Funding uses only the common window. The full-period requirement would only be known afterward.

PJM results use a [joint auction calculation](data/pjm-joint.csv) for Virtual Balanced and UTC Balanced. We check the two filing categories separately. A host would need to confirm its own limits. The December 11, 2024 replay removes a terminated pricing node and restores prices for the other affected orders.

### Latest month for the PJM comparison

From December 1, 2026 through December 27, 2026, the simulated result was **−$192,194.81**. ERCOT PTP contributed −$140,550.72, SPP −$108,970.33 and PJM $57,326.24.

The latest figures include reconstructed orders and estimated market charges. PJM uses the most recent available administration rates when final rates are unavailable. The SPP and MISO records apply price limits and net opposing orders by account, location and hour. [Prior comparison](https://github.com/jameskim247/currentiq-power-trading/tree/a93c130ca24cfff88686435063555cddfb8155d8/data).

## Hosted trials

The $1 million operating floor is a planning convention. A smaller trial requires its own clearing and funding analysis. Under the ERCOT PTP Long + Short sizing rule tested at $250,000, no order reached the minimum size. This finding applies only to that rule and portfolio.

## Product correlations

**March 3, 2023 – December 27, 2026 · 1,396 shared days**

We compare one [strategy or portfolio per product](README.md#all-nine-products) using Pearson correlation of simulated daily trading P&L in USD. We match delivery dates from the latest start to the earliest end across all nine records. Each day has equal weight. We include recorded zero results and require complete daily records. The count below 0.20 uses the absolute values of unrounded correlations across the 36 unique pairs.

| Product | ERCOT PTP | ERCOT Virtual | SPP | PJM Virtual | PJM UTC | MISO | CAISO | ISO-NE | NYISO |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ERCOT PTP | — | +0.51 | +0.07 | +0.02 | −0.01 | +0.05 | +0.01 | 0.00 | 0.00 |
| ERCOT Virtual | +0.51 | — | +0.14 | 0.00 | +0.04 | +0.10 | +0.01 | +0.05 | +0.02 |
| SPP | +0.07 | +0.14 | — | −0.02 | +0.01 | +0.16 | +0.04 | −0.01 | −0.06 |
| PJM Virtual | +0.02 | 0.00 | −0.02 | — | +0.36 | −0.04 | −0.03 | +0.01 | +0.11 |
| PJM UTC | −0.01 | +0.04 | +0.01 | +0.36 | — | +0.04 | +0.01 | +0.07 | +0.11 |
| MISO | +0.05 | +0.10 | +0.16 | −0.04 | +0.04 | — | +0.02 | +0.06 | −0.04 |
| CAISO | +0.01 | +0.01 | +0.04 | −0.03 | +0.01 | +0.02 | — | +0.02 | −0.04 |
| ISO-NE | 0.00 | +0.05 | −0.01 | +0.01 | +0.07 | +0.06 | +0.02 | — | +0.04 |
| NYISO | 0.00 | +0.02 | −0.06 | +0.11 | +0.11 | −0.04 | −0.04 | +0.04 | — |

The diagonal marks each product against itself. A positive value means the two results tended to move together. Low correlation can still coincide with losses on the same day. The product series use separate auctions for comparison and should not be added to estimate a combined account.

## Seven-market reference funding

| Market | Account | Modeled capital |
|:---|:---|---:|
| ERCOT | PTP Long + Short | $2,717,408.98 |
| SPP | Long + Short | $4,101,508.42 |
| PJM | Virtual Balanced + UTC Balanced | $2,631,464.41 |
| MISO | Short | $1,638,921.84 |
| CAISO | Short | $1,374,512.88 |
| ISO-NE | Short | $1,639,242.68 |
| NYISO | Short | $1,137,438.29 |

We use separate funding for each market. These funding figures apply to the comparison ending December 27, 2026. Operating cash covers peak posted credit, unsettled obligations and declines in settled cash, with a $1 million planning floor per account. The reserve adds twice each account’s maximum trading drawdown. Cash and reserve estimates depend on history and could not have been known in advance.

## Seven-market comparison

The seven-market comparison starts on March 3, 2023, when all seven histories overlap. It ends on December 27, 2026. This separate window includes 1,396 days. The chart summarizes seven individual accounts, every three-market combination and the single seven-market group. Maximum drawdown ranged from 3.7% to 11.8% across the 35 trios. Comparisons use daily Pearson correlations in USD, with one account per market. A broader set of accounts requires more total funding. Low correlations can change during market stress.

### Daily correlation by market

Daily correlations ranged from **−0.06 to +0.16**. Four or more accounts lost money together on **284 days**.

| Market | ERCOT | SPP | PJM | MISO | CAISO | ISO-NE | NYISO |
|:---|---:|---:|---:|---:|---:|---:|---:|
| ERCOT | — | +0.07 | +0.01 | +0.05 | +0.01 | 0.00 | 0.00 |
| SPP | +0.07 | — | -0.01 | +0.16 | +0.04 | -0.01 | -0.06 |
| PJM | +0.01 | -0.01 | — | -0.01 | -0.02 | +0.04 | +0.13 |
| MISO | +0.05 | +0.16 | -0.01 | — | +0.02 | +0.06 | -0.04 |
| CAISO | +0.01 | +0.04 | -0.02 | +0.02 | — | +0.02 | -0.04 |
| ISO-NE | 0.00 | -0.01 | +0.04 | +0.06 | +0.02 | — | +0.04 |
| NYISO | 0.00 | -0.06 | +0.13 | -0.04 | -0.04 | +0.04 | — |

## Data guide

| File | Contents |
|:---|:---|
| [Featured portfolio](data/featured-daily.csv) | Daily P&L by account, total P&L, cumulative P&L, drawdown in USD and the combined ID. |
| [PJM comparison](data/trio-daily.csv) | Delivery date, trading P&L for each account, total daily P&L, cumulative P&L and drawdown from the running peak in USD. Drawdowns are negative. |
| [PJM combined account](data/pjm-joint.csv) | Delivery date and joint trading P&L in USD for the three-market window. |
| [Nine products](data/product-daily.csv) | Delivery date and standalone simulated P&L in USD for each selected product. |
| [Product correlations](data/product-correlation.csv) | Nine-by-nine Pearson matrix over the dates in the nine-product file. |
| [Seven markets](data/daily.csv) | Delivery date and trading P&L in USD for each market on common dates. |
| [Market correlations](data/correlation.csv) | Pairwise Pearson correlation coefficients for the seven accounts. |
| [Drawdowns](data/drawdown.csv) | Markets, count and maximum drawdown as a positive percentage of combined capital. |

The PJM comparison file uses the published precision of each input series. On December 11, 2024 the PJM value differs from its higher-precision seven-market value by less than half a cent.
