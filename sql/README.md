# SQL Analysis – Marketing Campaign Performance & ROI

## About this stage

For this part of the project, I used PostgreSQL to analyse the marketing campaign data and answer questions about advertising spend, conversions and campaign performance.

I created a database, imported the campaign dataset and wrote SQL queries to compare results across campaigns, audiences, funnel stages and retargeting strategies.

## What I worked on

- Created a PostgreSQL database and campaign table.
- Imported the campaign dataset containing 1,872 records.
- Checked the number of campaigns and the reporting period.
- Used aggregate functions such as `SUM()`, `AVG()` and `COUNT()` to summarise campaign performance.
- Used `GROUP BY` to compare performance across different campaign categories.
- Calculated cost per recorded conversion (CPA).
- Compared Dynamic and Standard retargeting performance.
- Analysed weekly advertising spend and recorded conversions.
- Ranked campaigns using estimated weighted ROAS.
- Identified campaigns that may need further investigation.

## Some findings

- Total advertising spend was 433,804.48.
- Total recorded conversions were 2,237.
- Overall estimated weighted ROAS was approximately 2.423.
- Dynamic retargeting had a higher average ROAS than Standard retargeting in the dataset.
- Campaigns showed considerable differences in estimated returns and cost per recorded conversion.
- CAMP_18, CAMP_26, CAMP_25, CAMP_17 and CAMP_05 were among the campaigns with the lowest estimated weighted ROAS.

## Files in this folder

- `Marketing_Campaign_Performance_SQL_Queries.docx` – Documentation containing the SQL queries used to analyse the campaign data.
- `campaign_sql_summary.csv` – Campaign-level results exported from PostgreSQL.

## A note on the analysis

The dataset does not contain a separate revenue column. The estimated weighted ROAS calculation uses advertising spend multiplied by the supplied ROAS values. The resulting figure is an estimate based on the available data, not verified revenue or profit.

The comparisons show patterns in the campaign data, but they do not establish that a particular audience, funnel stage or retargeting strategy caused better performance.
