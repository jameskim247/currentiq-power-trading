# How we measured trading returns and risk

[Overview](README.md) · [Three-market daily results](data/trio-daily.csv) · [Seven-market daily results](data/daily.csv)

**All results are simulations.** We developed the strategies and chose the combination with knowledge of 2023–2026. The analysis includes modeled own-price impact and trading charges. It excludes cash interest, overhead and partner compensation. Neither live fills nor future returns are established.

## The three-market portfolio

The example combines ERCOT point-to-point trades, SPP virtual trades and one PJM account covering Virtual Balanced and UTC Balanced together. Each market uses its own capital. Multiple strategies in the same market enter the auction together, so their combined result can differ from the sum of the individual strategies.

From January 1, 2023 through November 30, 2026, the three accounts earned **$36,432,137.24** in the model. All calculations use the same 1,430 daily observations.

| Measure | Calculation | Result |
|:---|:---|---:|
| Annualized trading P&L | Total P&L × 365 ÷ 1,430 | $9,299,111.95 |
| Annualized trading ROC | Annualized trading P&L ÷ $9,436,855.92 | 98.54% |
| Maximum drawdown | Largest decline from a prior peak ÷ $9,436,855.92 | −3.54% |

We sum daily trading P&L across the three accounts, starting at zero. The largest decline was **$333,852.32** from September 25 to September 30, 2024. The portfolio recovered its prior peak on October 9. The worst single day was June 5, 2026, with a loss of **$246,803.60**. Historical losses do not set a limit on future losses.

## Reference funding

| Market | Account | Modeled capital |
|:---|:---|---:|
| ERCOT | PTP Long + Short | $2,698,924.49 |
| SPP | Long + Short | $4,106,467.02 |
| PJM | Virtual Balanced + UTC Balanced | $2,631,464.41 |
| MISO | Short | $1,638,921.86 |
| CAISO | Short | $1,374,512.88 |
| ISO-NE | Short | $1,639,242.68 |
| NYISO | Short | $1,137,438.29 |

We use separate funding for each market. The three-account total is **$9,436,855.92** and the seven-account total is **$15,226,971.63** before rounding the individual rows. We assume no transfers of excess collateral between markets. Operating cash covers peak posted credit, unsettled obligations and declines in settled cash, with a $1 million planning floor per account. The reserve adds twice each account’s maximum trading drawdown. Cash and reserve estimates depend on history and could not have been known in advance.

The planning floor is an internal assumption. A desk hosting a smaller allocation needs a separate replay using its own rules for collateral and settlement. In the ERCOT PTP Long + Short sizing test, a $250,000 budget left no orders after applying the tested credit allowance and 1 MW minimum. That result applies only to that sizing rule and portfolio.

## PJM combined account

The [joint PJM ledger](data/pjm-joint.csv) captures both products in one model. The December 11, 2024 reconstruction excludes a terminated pricing node and uses recovered prices for the remaining affected orders. We verified daily arithmetic and reconstructed collateral, cash obligations and the shared risk reserve. The joint series lacks independent award verification for every order.

The model checked the categories separately. Peak counts were 2,993 virtual entries and 2,938 UTC entries. Together they exceeded 3,000 on 1,086 dates. The results assume both categories could be filed as modeled. A host must confirm the applicable participant and submission limits before relying on the example. See [PJM Manual 11, sections 2.3.2.2 and 2.3.2.3](https://www.pjm.com/-/media/DotCom/documents/manuals/m11.ashx).

In a separate PJM stress test, we reduced market depth to 60% of the reference level and cut profitable days by 20%. Under those assumptions, the PJM account alone had a Sharpe ratio of 3.33, annualized trading ROC of 65.1% and modeled capital of $2,785,168. This test does not establish execution capacity.

## December observations

The three-market and seven-market calculations stop on November 30, 2026, the latest common date. ERCOT PTP Long + Short lost $156,351 in its December 1–25 simulation. The ERCOT reference funding estimate is unchanged when the calculation ends on November 30.

A preliminary internal reconstruction suggests an SPP Short loss of about $139,000 on December 1–15. The underlying orders and settlements have yet to be reconciled with the historical version. This figure is excluded from all return, risk and correlation calculations. The SPP account in both comparisons uses Long + Short. Its joint December result cannot be inferred from Short alone, and no portfolio result is shown for December.

## Seven-market comparison

The seven-market comparison starts on March 3, 2023, when all seven histories overlap. It ends on November 30, 2026. This shorter window includes 1,369 days. The chart summarizes seven individual accounts, every three-market combination and the single seven-market group. Maximum drawdown ranged from 2.9% to 11.8% across the 35 trios. Comparisons use daily Pearson correlations in USD, with one account per market. A broader set of accounts requires more total funding. Low correlations can change during market stress.

## Data guide

| File | Contents |
|:---|:---|
| [Three markets](data/trio-daily.csv) | Delivery date, trading P&L for each account, total daily P&L, cumulative P&L and drawdown from the running peak in USD. Drawdowns are negative. |
| [PJM combined account](data/pjm-joint.csv) | Delivery date and joint trading P&L in USD, rounded to cents. |
| [Seven markets](data/daily.csv) | Delivery date and trading P&L in USD for each market on common dates. |
| [Daily correlations](data/correlation.csv) | Pairwise Pearson correlation coefficients for the seven accounts. |
| [Drawdowns](data/drawdown.csv) | Markets, count and maximum drawdown as a positive percentage of combined capital. |

The three-market file uses the published precision of each input series. On December 11, 2024 the PJM value differs from its higher-precision seven-market value by less than half a cent.
