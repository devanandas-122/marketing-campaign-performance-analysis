# Marketing Campaign Performance Analysis

Python, SQL and Looker Studio analysis of Google, Meta and TikTok ad campaigns.

## Objective
Compare paid-ad performance across platforms, countries and campaign types, and find where spend is and isn't turning into revenue.

## Dataset
- Source: "Global Ads Performance (Google, Meta, TikTok)" on Kaggle (by nudratabbas)
- Simulated public dataset: 1,800 ad campaign records across Google Ads, Meta Ads and TikTok Ads
- Columns include date, platform, campaign type, industry, country, impressions, clicks, ad spend, conversions and revenue
- The dataset is not included in this repo. Download it from Kaggle and run the notebook.

## Tools
Python (pandas), SQL (DuckDB), Google Colab, Looker Studio

## What I did
1. **Data checks:** reviewed data types, missing values and duplicate rows before analysis.
2. **Metrics:** recalculated CTR, CPC, CPA and ROAS from platform totals instead of averaging row-level values, so each platform is compared fairly.
3. **Validation:** compared my recalculated CTR and CPC with the dataset's own values; the differences were tiny (max CTR difference about 0.00018).
4. **SQL (DuckDB):** wrote 4 queries comparing performance by platform, country and campaign type. The results matched the pandas analysis.
5. **Dashboard:** built a Looker Studio dashboard with 5 visuals and 2 KPI cards.

## Key findings
- Google Ads took **57.2% of ad spend** but generated only **40.7% of revenue**.
- TikTok Ads had the **highest ROAS (7.62)**.
- Google had the highest CPC (about 2.16), against about 1.32 for Meta and 1.02 for TikTok.
- TikTok had the highest CTR (about 5.5%), against about 4.0% for Google and 2.5% for Meta.

## Business takeaway
Google gets the largest budget but returns a smaller share of revenue. Testing a shift of some spend toward higher-ROAS platforms such as TikTok could improve overall return. This is based on simulated data, so the recommendation is illustrative.

## Dashboard
![Dashboard](dashboard.png.png)

## Files
- `campaign_analysis.ipynb`: data checks, metric calculations and SQL queries
