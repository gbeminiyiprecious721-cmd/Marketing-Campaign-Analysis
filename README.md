# Marketing Campaign Analysis

An end-to-end Python data analysis project that explores customer behaviour, product spending, purchase channels, and marketing campaign response. The project identifies which customers are most likely to accept a campaign and turns raw marketing data into clear business recommendations.

## Project Overview

This project analyses a marketing campaign dataset containing customer demographics, income, household information, product spending, purchase behaviour, previous campaign acceptance, and final campaign response.

The target variable is `Response`:

- `1` = the customer accepted the latest marketing campaign
- `0` = the customer did not accept the latest marketing campaign

The analysis is written as a notebook-style Python script using `# %%` cells, so it can be opened in VS Code, Jupyter, or copied directly into a notebook.

## What Problem This Solves

Marketing campaigns are expensive when they are sent to every customer without targeting. A business needs to know which customers are most likely to respond so it can improve campaign performance, reduce wasted marketing spend, and increase return on investment.

This project solves that problem by answering:

- Which customer groups are most likely to accept a campaign?
- Do high-income or high-spending customers respond more often?
- Does previous campaign acceptance predict future response?
- Which product categories and purchase channels are linked with response?
- Which customer segments should be prioritised in future campaigns?

## Project Statement

The company wants to improve the success rate of future marketing campaigns. To do this, it needs to understand the characteristics of customers who responded to the latest campaign compared with customers who did not respond.

This project uses exploratory data analysis, visualisation, segmentation, correlation analysis, and an optional predictive model to identify the strongest response drivers.

## Goals

The main goal is to discover patterns that explain campaign response and produce actionable marketing recommendations.

## Objectives

1. Clean and prepare the customer marketing dataset.
2. Convert income values into numeric format.
3. Create useful features such as age, total spend, total purchases, children at home, and previous campaign acceptance.
4. Analyse the overall response rate.
5. Compare responders and non-responders.
6. Analyse spending by product category.
7. Analyse purchases by channel.
8. Segment customers by income, spending, education, marital status, and household structure.
9. Identify variables most strongly related to response.
10. Build an optional logistic regression model to estimate campaign response.
11. Summarise findings into clear business recommendations.

## Business Questions

This project investigates:

1. What is the overall campaign response rate?
2. How do responders differ from non-responders?
3. Which product categories generate the most revenue?
4. Which purchase channels are used most often?
5. Are customers who accepted previous campaigns more likely to respond again?
6. Are high-income customers more likely to respond?
7. Are high-spending customers more likely to respond?
8. Does the number of children at home affect response?
9. Which demographic groups have the highest response rates?
10. Which customers should be prioritised in future campaigns?

## Hypotheses

The analysis tests the following hypotheses:

1. Customers who accepted previous campaigns are more likely to accept the latest campaign.
2. Customers with higher total spending are more likely to respond.
3. Customers with higher income are more likely to respond.
4. Customers with fewer or no children at home are more likely to respond.
5. Customers who purchased more recently are more likely to respond.
6. Customers who use catalog or web channels may be more responsive than other customers.

## Dataset

## Dataset

Expected dataset file:

```text
data/marketing_data.csv
```

The script also includes a local fallback path for the original file location used during development.

## Main Columns

| Column | Description |
|---|---|
| `id` | Customer ID |
| `YearBirth` | Customer birth year |
| `Education` | Education level |
| `MaritalStatus` | Marital status |
| `Income` | Customer income |
| `Kidhome` | Number of children at home |
| `Teenhome` | Number of teenagers at home |
| `DtCustomer` | Customer enrollment date |
| `Recency` | Days since last purchase |
| `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProducts` | Product category spending |
| `NumDealsPurchases`, `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases` | Purchase channel counts |
| `AcceptedCmp1` to `AcceptedCmp5` | Previous campaign acceptance flags |
| `Response` | Latest campaign response |
| `Complain` | Whether the customer complained |
| `Country` | Customer country |

## End-to-End Example Workflow

The project follows a complete input-to-output workflow:

```text
Input
  marketing_data.csv
  Customer demographics, income, spending, purchase channels, and campaign response

Processing
  1. Load CSV with pandas
  2. Clean Income column
  3. Parse date column
  4. Create derived features:
     - Age
     - Children
     - TotalSpend
     - TotalPurchases
     - PreviousAccepted
  5. Check missing values and outliers
  6. Calculate campaign response rate
  7. Compare responders vs non-responders
  8. Analyse spending, channels, demographics, and customer segments
  9. Create visualisations
  10. Run optional logistic regression model

Output
  Visual charts, summary tables, response insights, hypothesis results,
  and business recommendations for future campaign targeting
```

## Example Insight Flow

```text
Customer records
  -> calculate TotalSpend and PreviousAccepted
  -> group customers by response
  -> compare average spend and previous campaign history
  -> identify high-value responders
  -> recommend targeting customers with high spend and previous engagement
```

## Project Structure

```text
.
├── README.md
├── requirements.txt
├── marketing_campaign_analysis_notebook.py
└── data/
    └── marketing_data.csv
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Create a Virtual Environment

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the Dataset

Create a `data` folder and place the CSV file inside it:

```text
data/marketing_data.csv
```

## Dependencies

The project uses:

- Python 3.9+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

Example `requirements.txt`:

```text
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
scikit-learn>=1.3
jupyter>=1.0
```

## How to Run

### Option 1: Run as a Jupyter Notebook

Start Jupyter:

```bash
jupyter notebook
```

Then copy the contents of `marketing_campaign_analysis_notebook.py` into a notebook, or open it in an editor that supports Python cells.

### Option 2: Run in VS Code

Open `marketing_campaign_analysis_notebook.py` in VS Code. The file uses `# %%` cell markers, so each section can be run like notebook cells.

### Option 3: Run as a Python Script

```bash
python marketing_campaign_analysis_notebook.py
```

## Visualisations Included

The analysis includes:

- Campaign response count chart
- Total spend by product category
- Product spending share pie chart
- Purchases by channel
- Campaign acceptance rate chart
- Boxplots comparing responders and non-responders
- Response rate by education
- Response rate by marital status
- Response rate by children at home
- Response rate by previous campaign acceptance
- Response rate by income segment
- Response rate by spending segment
- Correlation heatmap
- Correlation with response bar chart
- Income vs total spend scatter plot

## Key Results

Important findings from the analysis:

- The latest campaign response rate is **14.91%**.
- Responders spend more on average than non-responders.
- Previous campaign acceptance is the strongest response signal.
- Customers with no children at home have a higher response rate.
- High-spending and high-income customers respond more often.
- Wine is the largest spending category.
- Store purchases are the most common purchase channel.
- Catalog purchases have a stronger relationship with response than store purchases.
- Customers who purchased more recently are more likely to respond.

## Hypothesis Results

| Hypothesis | Result |
|---|---|
| Previous campaign acceptance increases response likelihood | Supported |
| Higher total spending increases response likelihood | Supported |
| Higher income increases response likelihood | Supported |
| Fewer or no children at home increases response likelihood | Supported |
| More recent purchases increase response likelihood | Supported |
| Catalog or web channel usage is related to response | Partially supported |

## Business Recommendations

Future campaigns should prioritise customers who:

- Accepted at least one previous campaign
- Have high total spending
- Have higher income
- Have no children at home
- Purchased recently
- Use catalog or web purchase channels

These customers are more likely to respond and are likely to generate stronger marketing returns.

## Limitations

- Some income values are missing.
- The dataset contains outliers, including one extremely high income value.
- Some birth years produce unrealistic ages above 110.
- Correlation does not prove causation.
- The optional model is a simple baseline model and should not be treated as a production-ready prediction system.

## Future Improvements

- Export all charts into an `images/` folder for GitHub display.
- Add a fully executed `.ipynb` notebook.
- Test additional models such as random forest, gradient boosting, or XGBoost.
- Add model explainability using feature importance or SHAP.
- Build a customer scoring system for campaign targeting.
- Create a dashboard using Streamlit or Power BI.

## Conclusion

This project shows that campaign response is strongly linked to previous campaign engagement, total spending, income, recency, and household structure. The best future campaign targets are high-value customers who have responded before, purchased recently, and show strong spending behaviour.

By using these insights, the business can move from broad campaign targeting to a more focused, data-driven marketing strategy.
