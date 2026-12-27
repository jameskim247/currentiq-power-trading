# How we measured trading returns and risk

[Overview](README.md) · [Three-market daily results](data/trio-daily.csv) · [Seven-market daily results](data/daily.csv)

**All results are simulations.** We developed the strategies and chose the combination with knowledge of 2023–2026. The analysis includes modeled own-price impact and trading charges. It excludes cash interest, overhead and partner compensation. Neither live fills nor future returns are established.

## The three-market portfolio

The example combines ERCOT point-to-point trades, SPP virtual trades and one PJM account covering Virtual Balanced and UTC Balanced together. Each market uses its own capital. Multiple strategies in the same market enter the auction together, so their combined result can differ from the sum of the individual strategies.

The latest shared window runs from January 1, 2023 through December 15, 2026. The simulated total was **$36,213,229.30** over 1,445 days.

| Measure | Calculation | Result |
|:---|:---|---:|
| Annualized trading P&L | Total P&L × 365 ÷ 1,445 | $9,147,286.29 |
| Annualized trading ROC | Annualized trading P&L ÷ $9,436,855.92 | 96.93% |
| Maximum drawdown | Largest decline from a prior peak ÷ $9,436,855.92 | −4.54% |

| Account | Modeled capital through December 15, 2026 |
|:---|---:|
| ERCOT PTP Long + Short | $2,698,924.49 |
| SPP Long + Short | $4,106,467.02 |
| PJM Virtual Balanced + UTC Balanced | $2,631,464.41 |
| **Total** | **$9,436,855.92** |

The largest decline from a previous peak, including an opening peak of zero, was $428,252.68. Each account has separate funding and uses its own peak operating cash, subject to a $1 million planning floor, plus twice its maximum trading drawdown. Funding uses only the common window. The full-period requirement would only be known afterward.

PJM results use a [joint auction calculation](data/pjm-joint.csv) for Virtual Balanced and UTC Balanced. We check the two filing categories separately. A host would need to confirm its own limits. The December 11, 2024 replay removes a terminated pricing node and restores prices for the other affected orders.

## December observations

December 1–15 adds 15 simulated days. The joint PJM account earned $53,773.08 after estimated charges. The December replay restores the seven prior daily price ranges used for each UTC hour and corrects three node identifiers. Both PJM strategies were cleared together again. Monthly administration uses the November schedule. SPP Long + Short lost $129,168.62 after charges from the December 25 reports. SPP Short alone lost $123,132.52 and is excluded from the combined calculation. The SPP model clears separate strategy curves together. Opposing bids can require separate filing arrangements.

ERCOT PTP Long + Short lost $156,351 over December 1–25. December 16–25 is outside the combined period. The simulation uses reconstructed orders, with incomplete evidence of the original publication times.

## Hosted trials

The $1 million operating floor is a planning convention. A smaller trial requires its own clearing and funding analysis. Under the ERCOT PTP Long + Short sizing rule tested at $250,000, no order reached the minimum size. This finding applies only to that rule and portfolio.

## Seven-market reference funding

| Market | Account | Modeled capital |
|:---|:---|---:|
| ERCOT | PTP Long + Short | $2,698,924.49 |
| SPP | Long + Short | $4,106,467.02 |
| PJM | Virtual Balanced + UTC Balanced | $2,631,464.41 |
| MISO | Short | $1,638,921.86 |
| CAISO | Short | $1,374,512.88 |
| ISO-NE | Short | $1,639,242.68 |
| NYISO | Short | $1,137,438.29 |

We use separate funding for each market. These funding figures apply to the comparison ending November 30, 2026. Operating cash covers peak posted credit, unsettled obligations and declines in settled cash, with a $1 million planning floor per account. The reserve adds twice each account’s maximum trading drawdown. Cash and reserve estimates depend on history and could not have been known in advance.

## Seven-market comparison

The seven-market comparison starts on March 3, 2023, when all seven histories overlap. It ends on November 30, 2026. This separate window includes 1,369 days. The chart summarizes seven individual accounts, every three-market combination and the single seven-market group. Maximum drawdown ranged from 2.9% to 11.8% across the 35 trios. Comparisons use daily Pearson correlations in USD, with one account per market. A broader set of accounts requires more total funding. Low correlations can change during market stress.

## Data guide

| File | Contents |
|:---|:---|
| [Three markets](data/trio-daily.csv) | Delivery date, trading P&L for each account, total daily P&L, cumulative P&L and drawdown from the running peak in USD. Drawdowns are negative. |
| [PJM combined account](data/pjm-joint.csv) | Delivery date and joint trading P&L in USD for the three-market window. |
| [Seven markets](data/daily.csv) | Delivery date and trading P&L in USD for each market on common dates. |
| [Daily correlations](data/correlation.csv) | Pairwise Pearson correlation coefficients for the seven accounts. |
| [Drawdowns](data/drawdown.csv) | Markets, count and maximum drawdown as a positive percentage of combined capital. |

The three-market file uses the published precision of each input series. On December 11, 2024 the PJM value differs from its higher-precision seven-market value by less than half a cent.
