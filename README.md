# Marketing Campaign Analysis

**Which customers say yes to a marketing campaign, and who should the next one target?** An analysis of 2,240 customers: **14.9% accepted the latest campaign, and customers who accepted earlier campaigns are far more likely to say yes again** (8.2% with none, 31.1% with one, 50.6% with two). A baseline logistic regression ranks responders with **ROC-AUC 0.868**.

![Response rate by number of previous campaigns accepted](docs/images/response-by-previous-campaigns.png)

## Recommendation

Target customers with a previous campaign acceptance, high spend, no children at home and a recent purchase first. Favour catalogue and web, whose purchase counts track response more closely than store purchases do (see the channel finding below).

## Key findings

- **Response rate:** 14.91% (334 of 2,240 customers), higher than any earlier campaign on its own.
- **Previous engagement is the strongest signal:** 8.2% response with no earlier acceptance, 31.1% with one, 50.6% with two, 79.5% with three (groups of 325, 83 and 44 customers for one, two and three acceptances, and only 11 customers with four, so treat the top end as directional). Correlation with response: 0.43.
- **Value matters:** the top spend quartile responded at 30.0% vs 5.5% for the lowest. The highest income segment responded at 26.9%.
- **Household:** no children at home 26.5% vs one child 10.3%.
- **Education:** PhD 20.8% vs Basic 3.7% (Basic has only 54 customers).
- **Recency and channel:** recent buyers respond more (correlation -0.20 with days since last purchase). Purchase counts link to response most for catalogue (0.22), then web (0.15), and barely for store (0.04). These are correlations with how many purchases a customer made in each channel, not response rates by channel.
- **Spend mix:** wine (50.2%) and meat (27.6%) are about 78% of product spending.

| Response by spend segment | Response by income segment |
|---|---|
| ![Response rate by spending segment](docs/images/response-by-spend-segment.png) | ![Response rate by income segment](docs/images/response-by-income-segment.png) |

## Baseline model

Logistic regression with balanced class weights on a held-out set of 560 customers: **ROC-AUC 0.868**, recall 0.75, precision 0.39 for responders (62 of 83 responders found, 95 false positives).

A model that picks customers at random would find about 15% responders, so precision 0.39 is about 2.6 times better than random. This is a baseline to confirm the segment findings, not a tuned production model.

## Data quality notes

- 24 missing Income values (1.1%) and one extreme income (666,666), both flagged.
- Three birth years imply ages above 110 and were treated with caution.
- Income was stored as a currency string and converted to numeric.

## Limitations

- Associations only: this is not a causal analysis or an experiment.
- Single train/test split; no cross-validation or hyperparameter tuning.
- Several segments are small, so their rates are noisy.

## How to run

Python 3.13 or newer (tested on 3.14).

```bash
git clone https://github.com/gbeminiyiprecious721-cmd/Marketing-Campaign-Analysis.git
cd Marketing-Campaign-Analysis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Marketing_project.ipynb
```

Run the notebook from the repository root so it finds `marketing_data.csv`. It should reproduce the ROC-AUC of 0.868.

## Files

- `Marketing_project.ipynb`: full analysis with charts
- `marketing_data.csv`: customer data (2,240 rows)
- `docs/images/`: charts used in this README
- `requirements.txt`: tested package versions
