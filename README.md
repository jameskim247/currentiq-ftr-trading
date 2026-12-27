<a href="https://currentiq.app/"><img src="assets/currentiq.png" width="150" alt="CurrentIQ"></a>

# Transmission rights across seven U.S. power markets

**Seven separate simulated trading records** · [Download the directory](data/markets.csv) · [CurrentIQ](https://currentiq.app/)

Choose a market to see how the strategy performed, what it assumes about auction awards, and which delivery months remain provisional. Each link follows the latest version in that market’s public repository.

| Market | Product | Track record | Results in USD | Research |
|:---|:---|:---|:---|:---|
| CAISO | CRR | [Overview](https://github.com/jameskim247/caiso-crr-paper-track-record) | [Monthly](https://github.com/jameskim247/caiso-crr-paper-track-record/blob/main/data/core/monthly.csv) · [Daily](https://github.com/jameskim247/caiso-crr-paper-track-record/blob/main/data/core/daily.csv) · [Annual](https://github.com/jameskim247/caiso-crr-paper-track-record/blob/main/data/core/summary.csv) | [Brief](https://github.com/jameskim247/caiso-crr-paper-track-record/blob/main/data/docs/currentiq-caiso-crr-investor-brief.pdf) |
| ERCOT | CRR | [Overview](https://github.com/jameskim247/ercot-crr-paper-track-record) | [Monthly](https://github.com/jameskim247/ercot-crr-paper-track-record/blob/main/data/core/monthly.csv) · [Daily](https://github.com/jameskim247/ercot-crr-paper-track-record/blob/main/data/core/daily.csv) · [Annual](https://github.com/jameskim247/ercot-crr-paper-track-record/blob/main/data/core/summary.csv) | [Brief](https://github.com/jameskim247/ercot-crr-paper-track-record/blob/main/data/docs/currentiq-ercot-crr-investor-brief.pdf) |
| ISO-NE | FTR | [Overview](https://github.com/jameskim247/isone-ftr-paper-track-record) | [Monthly](https://github.com/jameskim247/isone-ftr-paper-track-record/blob/main/data/core/monthly.csv) · [Daily](https://github.com/jameskim247/isone-ftr-paper-track-record/blob/main/data/core/daily.csv) · [Annual](https://github.com/jameskim247/isone-ftr-paper-track-record/blob/main/data/core/summary.csv) | [Brief](https://github.com/jameskim247/isone-ftr-paper-track-record/blob/main/data/docs/currentiq-isone-ftr-investor-brief.pdf) |
| MISO | FTR | [Overview](https://github.com/jameskim247/miso-ftr-paper-track-record) | [Monthly](https://github.com/jameskim247/miso-ftr-paper-track-record/blob/main/data/core/monthly.csv) · [Daily](https://github.com/jameskim247/miso-ftr-paper-track-record/blob/main/data/core/daily.csv) · [Annual](https://github.com/jameskim247/miso-ftr-paper-track-record/blob/main/data/core/summary.csv) | [Brief](https://github.com/jameskim247/miso-ftr-paper-track-record/blob/main/data/docs/currentiq-miso-ftr-investor-brief.pdf) |
| NYISO | TCC | [Overview](https://github.com/jameskim247/nyiso-tcc-paper-track-record) | [Monthly](https://github.com/jameskim247/nyiso-tcc-paper-track-record/blob/main/data/core/monthly.csv) · [Daily](https://github.com/jameskim247/nyiso-tcc-paper-track-record/blob/main/data/core/daily.csv) · [Annual](https://github.com/jameskim247/nyiso-tcc-paper-track-record/blob/main/data/core/summary.csv) | [Brief](https://github.com/jameskim247/nyiso-tcc-paper-track-record/blob/main/data/docs/currentiq-nyiso-tcc-investor-brief.pdf) |
| PJM | FTR | [Overview](https://github.com/jameskim247/pjm-ftr-paper-track-record) | [Monthly](https://github.com/jameskim247/pjm-ftr-paper-track-record/blob/main/data/core/monthly.csv) · [Daily](https://github.com/jameskim247/pjm-ftr-paper-track-record/blob/main/data/core/daily.csv) · [Annual](https://github.com/jameskim247/pjm-ftr-paper-track-record/blob/main/data/core/summary.csv) | [Brief](https://github.com/jameskim247/pjm-ftr-paper-track-record/blob/main/data/docs/currentiq-pjm-ftr-investor-brief.pdf) |
| SPP | TCR | [Overview](https://github.com/jameskim247/spp-tcr-paper-track-record) | [Monthly](https://github.com/jameskim247/spp-tcr-paper-track-record/blob/main/data/core/monthly.csv) · [Daily](https://github.com/jameskim247/spp-tcr-paper-track-record/blob/main/data/core/daily.csv) · [Annual](https://github.com/jameskim247/spp-tcr-paper-track-record/blob/main/data/core/summary.csv) | [Brief](https://github.com/jameskim247/spp-tcr-paper-track-record/blob/main/data/docs/currentiq-spp-tcr-investor-brief.pdf) |

## Reading the records

The products are financial transmission rights (FTR), congestion revenue rights (CRR), transmission congestion contracts (TCC) and transmission congestion rights (TCR). Their auction calendars, credit requirements and payout rules differ.

- **Monthly** shows results by delivery period. The annual table includes a full-period total.
- **Daily** shows the path of simulated profit and drawdown. Delivery accruals can differ from cash settlement dates.
- **Brief** describes the market and assumptions. Read the linked repository’s current disclosures alongside the figures. A provisional entry can change when official data arrive.

These records are hypothetical. The underlying strategies were developed using historical data. Execution, market capacity, costs and required capital may differ in live trading. Each record stands on its own. No combined portfolio return is presented.

[Day-ahead power trading](https://github.com/jameskim247/currentiq-power-trading) · [Contact CurrentIQ](mailto:info@currentiq.app)
