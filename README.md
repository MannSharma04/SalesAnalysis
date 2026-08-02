#  USA Regional Sales Analysis — Exploratory Data Analysis

An exploratory data analysis (EDA) project on Acme Co.'s 2014–2018 regional sales data. The goal is to uncover the key drivers of revenue and profit across products, channels, and regions, and to surface seasonal trends, pricing risks, and outliers that can inform pricing, promotion, and market-expansion decisions.

## Problem Statement

Analyze Acme Co.'s 2014–2018 sales data to identify key revenue and profit drivers across products, channels, and regions; uncover seasonal trends and outliers; and align performance against budgets. Use these insights to optimize pricing, promotions, and market expansion for sustainable growth and reduced concentration risk.

##  Objective

- Identify top-performing products, channels, and regions driving revenue and profit
- Uncover seasonal trends and anomalies for optimized planning
- Spot pricing and margin risks from outlier transactions
- Inform pricing, promotion, and market-expansion strategies

These findings are intended to guide the design of a Power BI dashboard for ongoing, strategic decision-making.

##  Repository Contents

| File | Description |
|---|---|
| `sales_eda_final.ipynb` | Main EDA notebook — data inspection, univariate/outlier analysis, and business deep-dives, with comments and insights on every step |
| `sales_cleaned.csv` | Cleaned dataset used in the analysis (nulls/duplicates removed, irrelevant `budget` column dropped) |
| `README.md` | This file |

##  Tools & Libraries

- Python 3
- pandas, numpy — data handling
- matplotlib, seaborn — visualization
- Jupyter Notebook

##  Analysis Overview

The notebook is organized into the following sections:

1. **Setup & Configuration** — imports and data loading
2. **Initial Data Inspection** — shape, dtypes, missing values, duplicates, unique value counts
3. **Categorical Variables Exploration** — channel, product, region, month distributions
4. **Univariate Analysis & Outlier Detection** — revenue distribution, IQR-based outlier checks on unit price, cost, and profit
5. **Business Insights — Deep Dive**
   - Revenue distribution
   - Monthly sales trend
   - Revenue by region
   - Revenue by sales channel
   - Top customers by revenue
   - Profit by region
6. **Summary of Key Findings**

##  Key Findings

- No missing values or duplicate rows — the dataset was clean and analysis-ready.
- **Wholesale** is the dominant sales channel, driving the majority of both transaction volume and total revenue.
- The **West** region leads on both revenue and profit; the **Northeast** lags on both — suggesting the gap is driven by sales volume rather than margin differences.
- Revenue peaks in **January/February**, dips to its lowest in **April**, then stabilizes for the rest of the year.
- **Product 25** and **Product 26** are the best-selling products and also dominate the high-value/high-profit transactions.
- About 5% of transactions are outliers driving disproportionately high cost/profit — concentrated in the Wholesale channel — and are worth monitoring closely.
- The top 10 customers each contribute a large share of revenue, indicating some customer concentration risk.

## Getting Started

1. Clone this repository
   ```bash
   git clone <your-repo-url>
   cd <your-repo-name>
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch the notebook
   ```bash
   jupyter notebook sales_eda_final.ipynb
   ```

##  Next Steps

- Extend the analysis with **multivariate techniques** (e.g. a correlation heatmap, region + channel combined breakdowns) to understand how multiple factors interact.
- Feed these insights into a **Power BI dashboard** for ongoing monitoring.
- Explore **customer segmentation** and **profit-margin-by-product** modeling.

##  License

Add a license of your choice (e.g. MIT) if you plan to make this repository public.
