<a href="https://currentiq.app/"><img src="assets/currentiq.png" width="150" alt="CurrentIQ"></a>

# Day-ahead power trading across ERCOT, SPP and PJM

**Simulated results · January 1, 2023 – December 15, 2026 · 1,445 shared days**

| Annualized trading P&L | Annualized return on capital | Maximum drawdown |
|---:|---:|---:|
| **$9.15M** | **96.9%** | **−4.54%** |

ERCOT PTP and SPP each use Long + Short. PJM combines Virtual Balanced and UTC Balanced in one auction. Each market has its own funding. All three lost money on **56 days**.

Results include modeled price impact and trading charges. We selected the strategies and combination after reviewing 2023–2026. Live execution and PJM filing capacity remain unverified.

[Daily three-market results](data/trio-daily.csv) · [How we measured returns and risk](methodology.md) · [Discuss hosting](mailto:info@currentiq.app)

### December 2026

The three-market simulation returned **−$218,907.94** for December 1–15. That includes −$129,168.62 for SPP Long + Short.

ERCOT PTP Long + Short lost **$156,351** from December 1–25. Only the first 15 days enter the combined result. [Calculation details](methodology.md#december-observations)

## Comparing seven markets

**March 3, 2023 – November 30, 2026 · 1,369 shared days**

The median maximum drawdown was **8.8%** across individual accounts and **4.5%** across 35 three-market combinations. The full seven-market group had a **2.0%** drawdown. Each added market also increases total funding.

![Maximum drawdown as a share of separately funded accounts](assets/drawdown.png)

### Daily P&L correlation

Daily correlations ranged from **−0.06 to +0.16**. Four or more accounts lost money together on **269 days**.

| Market | ERCOT | SPP | PJM | MISO | CAISO | ISO-NE | NYISO |
|:---|---:|---:|---:|---:|---:|---:|---:|
| ERCOT | — | +0.06 | 0.00 | +0.05 | 0.00 | 0.00 | 0.00 |
| SPP | +0.06 | — | -0.02 | +0.16 | +0.03 | -0.01 | -0.06 |
| PJM | 0.00 | -0.02 | — | -0.01 | -0.02 | +0.04 | +0.13 |
| MISO | +0.05 | +0.16 | -0.01 | — | +0.02 | +0.06 | -0.04 |
| CAISO | 0.00 | +0.03 | -0.02 | +0.02 | — | +0.01 | -0.04 |
| ISO-NE | 0.00 | -0.01 | +0.04 | +0.06 | +0.01 | — | +0.04 |
| NYISO | 0.00 | -0.06 | +0.13 | -0.04 | -0.04 | +0.04 | — |

[Daily seven-market results](data/daily.csv) · [Daily correlations](data/correlation.csv) · [All drawdowns](data/drawdown.csv)

## All nine products

| Market and product | Results through | Resources |
|:---|:---|:---|
| [ERCOT PTP](https://github.com/jameskim247/ptp-track-record/blob/main/README.md) | 2026-12-25 | [Brief](https://github.com/jameskim247/ptp-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/ptp-track-record/blob/main/methodology.md) |
| [ERCOT Virtual](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/README.md) | 2026-12-25 | [Brief](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/ercot-virtual-track-record/blob/main/methodology.md) |
| [SPP](https://github.com/jameskim247/spp-track-record/blob/main/README.md) | 2026-12-15 | [Brief](https://github.com/jameskim247/spp-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/spp-track-record/blob/main/methodology.md) |
| [PJM Virtual](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/README.md) | 2026-12-17 | [Brief](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/pjm-virtual-track-record/blob/main/methodology.md) |
| [PJM UTC](https://github.com/jameskim247/pjm-utc-track-record/blob/main/README.md) | 2026-12-17 | [Brief](https://github.com/jameskim247/pjm-utc-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/pjm-utc-track-record/blob/main/methodology.md) |
| [CAISO](https://github.com/jameskim247/caiso-paper-track-record/blob/main/README.md) | 2026-12-25 | [Brief](https://github.com/jameskim247/caiso-paper-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/caiso-paper-track-record/blob/main/methodology.md) |
| [MISO](https://github.com/jameskim247/miso-track-record/blob/main/README.md) | 2026-12-18 | [Brief](https://github.com/jameskim247/miso-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/miso-track-record/blob/main/methodology.md) |
| [ISO-NE](https://github.com/jameskim247/isone-track-record/blob/main/README.md) | 2026-12-20 | [Brief](https://github.com/jameskim247/isone-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/isone-track-record/blob/main/methodology.md) |
| [NYISO](https://github.com/jameskim247/nyiso-track-record/blob/main/README.md) | 2026-12-25 | [Brief](https://github.com/jameskim247/nyiso-track-record/blob/main/investor-brief.pdf) · [Methods](https://github.com/jameskim247/nyiso-track-record/blob/main/methodology.md) |

## Hosting a strategy or portfolio

A trading desk can evaluate a complete strategy or portfolio at its proposed size. We would replay rounded orders and review depth, fees, collateral and daily cash requirements before a pilot.

[James Kim, PhD](mailto:info@currentiq.app) · [CurrentIQ](https://currentiq.app/)
