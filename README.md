# Marketing Campaign Analysis

Which customers say yes to a marketing campaign, and who should the next one target? An end-to-end Python analysis of 2,240 customers: cleaning, feature engineering, segment analysis, correlation and a baseline logistic regression model.

## Key findings
- **Response rate:** 14.91% (334 of 2,240 customers accepted the latest campaign), higher than any earlier campaign on its own.
- **Previous engagement is the strongest signal:** customers who accepted no earlier campaign responded at 8.2%; one earlier acceptance 31.1%; two 50.6%; three 79.5% (small groups at three or more, so treat as directional). Correlation with response: 0.43.
- **Value matters:** the top spend quartile responded at 30.0% vs 5.5% for the lowest; the highest income segment responded at 26.9%.
- **Household:** customers with no children at home responded at 26.5% vs 10.3% with one child.
- **Education:** PhD 20.8% vs Basic 3.7% (Basic has only 54 customers).
- **Recency and channel:** recent buyers respond more (correlation -0.20 with days since last purchase); catalogue purchases are more strongly linked to response (0.22) than store purchases (0.04).
- **Spend mix:** wine (50.2%) and meat (27.6%) make up about 78% of product spending.

## Baseline model
Logistic regression with balanced class weights on a held-out set of 560 customers: **ROC-AUC 0.868**, recall 0.75 and precision 0.39 for responders (62 of 83 responders found, 95 false positives). It is a baseline to confirm the segment findings, not a tuned production model.

## Recommendation
Target customers with previous campaign acceptance, high spend, no children at home and recent purchases first. Use catalogue and web channels where response is strongest.

## Data quality notes
- 24 missing Income values (1.1%) and one extreme income (666,666), both flagged.
- Three birth years imply ages above 110 and were treated with caution.
- Income was stored as a currency string and converted to numeric.

## Method
Load and clean data, engineer features (Age, Children, TotalSpend, TotalPurchases, PreviousAccepted), check data quality, compare responders with non-responders, analyse spend, channels and segments, correlation analysis, logistic regression baseline.

## Limitations
- Associations only: this is not a causal analysis or an experiment.
- Single train/test split; no cross-validation or hyperparameter tuning.
- Several segments are small, so their rates are noisy.

## Files
- `Marketing_project.ipynb`: full analysis with charts
- `marketing_data.csv`: dataset

## Tools
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter
