<a href="https://currentiq.app/"><img src="assets/currentiq.png" width="150" alt="CurrentIQ"></a>

# Day-ahead power trading across ERCOT, SPP and PJM

**Simulated results · January 1, 2023 – December 26, 2026 · 1,456 shared days**

| Annualized trading P&L | Annualized return on capital | Maximum drawdown |
|---:|---:|---:|
| **$9.08M** | **96.1%** | **−4.53%** |

ERCOT PTP and SPP each use Long + Short. PJM combines Virtual Balanced and UTC Balanced in one auction. Each market has its own funding. All three lost money on **57 days**.

Results include modeled price impact and estimated charges. We selected the strategies and combination after reviewing 2023–2026. Live execution and PJM filing capacity remain unverified.

[Daily three-market results](data/trio-daily.csv) · [How we measured returns and risk](methodology.md) · [Discuss hosting](mailto:info@currentiq.app)

### December 2026

From December 1, 2026 through December 26, 2026, the simulated result was **−$203,106.29**. ERCOT PTP contributed −$145,191.63, SPP −$115,733.92 and PJM $57,819.26.

## All nine products

Each row links to the daily record used in the correlation chart.

| Market and product | Results through | Strategy or portfolio | Resources |
|:---|:---|:---|:---|
| [ERCOT PTP](https://github.com/jameskim247/ptp-track-record/blob/main/README.md) | 2026-12-26 | [Long + Short](https://github.com/jameskim247/ptp-track-record/blob/main/data/portfolios/long-short/daily.csv) | [Brief](https://github.com/jameskim247/ptp-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/ptp-track-record/blob/main/methodology.md) |
| [ERCOT Virtual](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/README.md) | 2026-12-26 | [Balanced](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/data/strategies/balanced/daily.csv) | [Brief](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/methodology.md) |
| [SPP](https://github.com/jameskim247/spp-track-record/blob/main/README.md) | 2026-12-26 | [Long + Short](https://github.com/jameskim247/spp-track-record/blob/main/data/portfolios/long-short/daily.csv) | [Brief](https://github.com/jameskim247/spp-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/spp-track-record/blob/main/methodology.md) |
| [PJM Virtual](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/README.md) | 2026-12-26 | [Balanced](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/data/strategies/balanced/daily.csv) | [Brief](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/methodology.md) |
| [PJM UTC](https://github.com/jameskim247/pjm-utc-track-record/blob/main/README.md) | 2026-12-26 | [Balanced](https://github.com/jameskim247/pjm-utc-track-record/blob/main/data/strategies/balanced/daily.csv) | [Brief](https://github.com/jameskim247/pjm-utc-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/pjm-utc-track-record/blob/main/methodology.md) |
| [MISO](https://github.com/jameskim247/miso-track-record/blob/main/README.md) | 2026-12-26 | [Short](https://github.com/jameskim247/miso-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/miso-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/miso-track-record/blob/main/methodology.md) |
| [CAISO](https://github.com/jameskim247/caiso-paper-track-record/blob/main/README.md) | 2026-12-26 | [Short](https://github.com/jameskim247/caiso-paper-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/caiso-paper-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/caiso-paper-track-record/blob/main/methodology.md) |
| [ISO-NE](https://github.com/jameskim247/isone-track-record/blob/main/README.md) | 2026-12-26 | [Short](https://github.com/jameskim247/isone-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/isone-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/isone-track-record/blob/main/methodology.md) |
| [NYISO](https://github.com/jameskim247/nyiso-track-record/blob/main/README.md) | 2026-12-26 | [Short](https://github.com/jameskim247/nyiso-track-record/blob/main/data/strategies/short/daily.csv) | [Brief](https://github.com/jameskim247/nyiso-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/nyiso-track-record/blob/main/methodology.md) |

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
