<a href="https://currentiq.app/"><img src="assets/currentiq.png" width="150" alt="CurrentIQ"></a>

# Transmission rights across seven U.S. power markets

**Simulated results · January 2023 – November 2026**  
ISO-NE ends in August 2026. MISO includes a provisional November funding deduction.

Each market has one strategy and its own modeled capital. Results include modeled auction execution and settlement charges. Historical selection and uncertain auction capacity can overstate future returns.

[Monthly results](data/product-monthly.csv) · [Market directory](data/markets.csv) · [Methodology](methodology.md) · [Day-ahead trading](https://github.com/jameskim247/currentiq-power-trading)

> **PJM correction · December 28, 2026.** Rebuilding historical decisions with dated inputs reduced simulated annual profit. The [updated study](https://github.com/jameskim247/pjm-ftr-paper-track-record/blob/main/methodology.md) fails the historical shock and multiple-testing checks. Its original $3.9M budget gives 28.31% ROC. The $4.6M indicated by the shock rule gives 24.00%.

## All seven products

| Market | Months | P&L / year | Sharpe | ROC | Max month-end drawdown | Downloads |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| [CAISO CRR](https://github.com/jameskim247/caiso-crr-paper-track-record) | 47 | $1,162,255 | 3.15 | 61.17% | −$93,628 | [Monthly](https://github.com/jameskim247/caiso-crr-paper-track-record/blob/main/data/strategies/core/monthly.csv) · [Brief](https://github.com/jameskim247/caiso-crr-paper-track-record/blob/main/investor-brief.pdf) |
| [ERCOT CRR](https://github.com/jameskim247/ercot-crr-paper-track-record) | 47 | $1,514,459 | 2.54 | 36.88% | −$325,319 | [Monthly](https://github.com/jameskim247/ercot-crr-paper-track-record/blob/main/data/strategies/core/monthly.csv) · [Brief](https://github.com/jameskim247/ercot-crr-paper-track-record/blob/main/investor-brief.pdf) |
| [SPP TCR](https://github.com/jameskim247/spp-tcr-paper-track-record) | 47 | $1,054,588 | 2.79 | 36.37% | −$189,319 | [Monthly](https://github.com/jameskim247/spp-tcr-paper-track-record/blob/main/data/strategies/core/monthly.csv) · [Brief](https://github.com/jameskim247/spp-tcr-paper-track-record/blob/main/investor-brief.pdf) |
| [MISO FTR](https://github.com/jameskim247/miso-ftr-paper-track-record) | 47 | $883,665 | 2.05 | 26.78% | −$428,618 | [Monthly](https://github.com/jameskim247/miso-ftr-paper-track-record/blob/main/data/strategies/core/monthly.csv) · [Brief](https://github.com/jameskim247/miso-ftr-paper-track-record/blob/main/investor-brief.pdf) |
| [PJM FTR](https://github.com/jameskim247/pjm-ftr-paper-track-record) | 47 | $1,104,135 | 1.94 | 28.31% | −$491,461 | [Monthly](https://github.com/jameskim247/pjm-ftr-paper-track-record/blob/main/data/strategies/core/monthly.csv) · [Brief](https://github.com/jameskim247/pjm-ftr-paper-track-record/blob/main/investor-brief.pdf) |
| [NYISO TCC](https://github.com/jameskim247/nyiso-tcc-paper-track-record) | 47 | $722,001 | 2.09 | 26.60% | −$168,704 | [Monthly](https://github.com/jameskim247/nyiso-tcc-paper-track-record/blob/main/data/strategies/core/monthly.csv) · [Brief](https://github.com/jameskim247/nyiso-tcc-paper-track-record/blob/main/investor-brief.pdf) |
| [ISO-NE FTR](https://github.com/jameskim247/isone-ftr-paper-track-record) | 44 | $438,759 | 3.10 | 36.56% | −$95,512 | [Monthly](https://github.com/jameskim247/isone-ftr-paper-track-record/blob/main/data/strategies/core/monthly.csv) · [Brief](https://github.com/jameskim247/isone-ftr-paper-track-record/blob/main/investor-brief.pdf) |

Annualized P&L and return on capital (ROC) use each market’s available months. Drawdowns use month-end balances. Intramonth losses can be larger. Select a market for annual results, methodology and the full record.

## How the markets moved together

![Correlation of historical monthly P&L across all seven products](assets/product-correlation.png)

The comparison uses the 44 months with complete coverage in all seven markets. Low correlation can coexist with large simultaneous losses. [Download correlations](data/product-correlation.csv)

[Contact CurrentIQ](mailto:info@currentiq.app) · [CurrentIQ](https://currentiq.app/)
