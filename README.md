<a href="https://currentiq.app/"><img src="assets/currentiq.png" width="150" alt="CurrentIQ"></a>

# Day-ahead power trading across ERCOT, SPP and MISO

**Modeled performance · March 3, 2023 – December 27, 2026 · 1,396 common days**

| Annualized trading P&L | Annualized trading ROC | Maximum drawdown |
|---:|---:|---:|
| **$7.99M** | **86.6%** | **−5.24%** |

The portfolio combines [ERCOT PTP Long + Short](https://github.com/jameskim247/ptp-track-record/blob/main/data/portfolios/long-short/daily.csv), [SPP Virtual Long + Short](https://github.com/jameskim247/spp-track-record/blob/main/data/portfolios/long-short/daily.csv) and [MISO Virtual Balanced](https://github.com/jameskim247/miso-track-record/blob/main/data/strategies/balanced/daily.csv) in three separately funded accounts.

**[ERCOT Virtual Long + Short](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/data/portfolios/long-short/daily.csv)** is also available for evaluation. It is excluded from this total because combining both ERCOT products would require a shared auction and credit calculation.

[Daily portfolio results](data/featured-daily.csv) · [Methodology and verification](methodology.md) · [Discuss hosting](mailto:info@currentiq.app)

Results include modeled price impact and market charges. The strategies were selected using this history. Actual fills, costs and losses can differ.

**Latest month** · December 1, 2026 through December 27, 2026 · **−$201,866.27**

**[Platform comparison](data/trio-daily.csv)** · ERCOT PTP and SPP with PJM Virtual and UTC in place of MISO · January 1, 2023 – December 26, 2026

$9.08M annualized P&L · 96.1% annualized trading ROC · −4.53% maximum drawdown. The portfolios overlap and should be evaluated separately.

## All nine products

Each link opens the selection used in the correlation chart. This comparison uses MISO Short and ERCOT Virtual Balanced. The featured selections above are linked separately.

| Market and product | Results through | Strategy or portfolio | Resources |
|:---|:---|:---|:---|
| [ERCOT PTP](https://github.com/jameskim247/ptp-track-record/blob/main/README.md) | 2026-12-27 | [Long + Short](https://github.com/jameskim247/ptp-track-record/blob/main/data/portfolios/long-short/daily.csv) | [Brief](https://github.com/jameskim247/ptp-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/ptp-track-record/blob/main/methodology.md) |
| [ERCOT Virtual](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/README.md) | 2026-12-27 | [Balanced](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/data/strategies/balanced/daily.csv) | [Brief](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/methodology.md) |
| [SPP](https://github.com/jameskim247/spp-track-record/blob/main/README.md) | 2026-12-27 | [Long + Short](https://github.com/jameskim247/spp-track-record/blob/main/data/portfolios/long-short/daily.csv) | [Brief](https://github.com/jameskim247/spp-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/spp-track-record/blob/main/methodology.md) |
| [PJM Virtual](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/README.md) | 2026-12-27 | [Balanced](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/data/strategies/balanced/daily.csv) | [Brief](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/methodology.md) |
| [PJM UTC](https://github.com/jameskim247/pjm-utc-track-record/blob/main/README.md) | 2026-12-27 | [Balanced](https://github.com/jameskim247/pjm-utc-track-record/blob/main/data/strategies/balanced/daily.csv) | [Brief](https://github.com/jameskim247/pjm-utc-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/pjm-utc-track-record/blob/main/methodology.md) |
| [MISO](https://github.com/jameskim247/miso-track-record/blob/main/README.md) | 2026-12-27 | [Short](https://github.com/jameskim247/miso-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/miso-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/miso-track-record/blob/main/methodology.md) |
| [CAISO](https://github.com/jameskim247/caiso-paper-track-record/blob/main/README.md) | 2026-12-26 | [Short](https://github.com/jameskim247/caiso-paper-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/caiso-paper-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/caiso-paper-track-record/blob/main/methodology.md) |
| [ISO-NE](https://github.com/jameskim247/isone-track-record/blob/main/README.md) | 2026-12-27 | [Short](https://github.com/jameskim247/isone-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/isone-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/isone-track-record/blob/main/methodology.md) |
| [NYISO](https://github.com/jameskim247/nyiso-track-record/blob/main/README.md) | 2026-12-27 | [Short](https://github.com/jameskim247/nyiso-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/nyiso-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/nyiso-track-record/blob/main/methodology.md) |

## Daily correlation by product

**March 3, 2023 – December 26, 2026 · 1,395 shared days**

**34 of 36 pairs** had a daily P&L correlation below 0.20 in absolute value. Within ERCOT, PTP and Virtual had a correlation of **+0.51**. Within PJM, Virtual and UTC were at **+0.36**.

![Daily P&L correlation across nine simulated products. The linked table gives every value.](assets/product-correlation.png)

On **292 days**, five or more products lost money. Trading the products together can change fills, prices and funding needs.

[View the table](methodology.md#product-correlations) · [Download correlations](data/product-correlation.csv) · [Download daily P&L](data/product-daily.csv)

## Drawdown across seven markets

**March 3, 2023 – December 26, 2026 · 1,395 shared days**

The median maximum drawdown was **8.8%** across individual accounts and **4.8%** across 35 three-market combinations. The full seven-market group had a **2.9%** drawdown. Each added market also increases total funding.

![Maximum drawdown as a share of separately funded accounts](assets/drawdown.png)

This comparison uses ERCOT PTP alone for ERCOT and the two PJM strategies cleared together in one account.

[Daily seven-market results](data/daily.csv) · [Market correlations](data/correlation.csv) · [All drawdowns](data/drawdown.csv)

## Hosting a strategy or portfolio

A trading desk can evaluate a complete strategy or portfolio at its proposed size. We would replay rounded orders and review depth, fees, collateral and daily cash requirements before a pilot.

[James Kim, PhD](mailto:info@currentiq.app) · [CurrentIQ](https://currentiq.app/)
