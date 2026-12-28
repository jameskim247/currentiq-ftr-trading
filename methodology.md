# How to read the records

Each linked market reports a historical simulation. FTRs, CRRs, TCRs and TCCs are market-specific transmission rights. The reported series measures modeled net trading income by delivery period, including estimated execution and settlement effects. The market pages document the assumptions and uncertainty.

Annualized P&L equals twelve times mean monthly P&L. Sharpe divides the mean by monthly sample standard deviation and multiplies by the square root of twelve. ROC divides annualized P&L by modeled funding. Maximum drawdown measures the largest decline from a prior month-end peak, starting with zero.

The correlation matrix uses Pearson correlations of monthly trading dollars from January 2023 through August 2026. Missing months stay blank. Each product stands alone. The directory records the exact commits used. MISO’s November 2026 funding adjustment remains provisional. PJM and ISO-NE lack complete daily attribution.

## Monthly references

Each product’s [monthly file](data/markets.csv) includes a `decision_id`. It identifies the private set of orders for one market and delivery month, including orders from multiple auction dates or rounds. These references are independent of settlement amounts. A month without orders has a reference to an empty set. A blank in the comparison table indicates that the market’s record does not cover that month.
