# Excel Analysis – Marketing Campaign Performance & ROI

## About this stage

I used Microsoft Excel to explore the marketing campaign dataset and examine how advertising spend, recorded conversions and reported ROAS varied across campaigns and marketing segments.

The analysis used PivotTables, summary tables and calculated metrics to identify differences in campaign performance and highlight areas that may need further investigation.

## What I worked on

- Explored the original campaign dataset and reviewed its structure.
- Used PivotTables to summarise weekly advertising spend, recorded conversions and average ROAS.
- Compared performance across individual campaigns.
- Analysed audience segments across different funnel stages.
- Compared Dynamic and Standard retargeting performance.
- Calculated cost per recorded conversion (CPA) at campaign level.
- Examined weekly performance to look for changes and patterns over the reporting period.
- Used calculated metrics to support campaign comparisons and identify potential areas for improvement.

## Some findings

- Total advertising spend was 433,804.48.
- Total recorded conversions were 2,237.
- Overall average ROAS across the dataset was approximately 2.432.
- Dynamic retargeting had a higher average ROAS (approximately 2.976) than Standard retargeting (approximately 1.889).
- ROAS varied across audience and funnel combinations. For example, LAL5 in the TOFU stage had an average ROAS of approximately 2.570.
- Campaigns showed differences in advertising spend, recorded conversions and cost per recorded conversion.
- Weekly summaries showed variation in spend, conversions and average ROAS over the reporting period, rather than one consistent upward or downward pattern.

## Files in this folder

- `Excel Stage.xlsx` – The Excel workbook containing the original dataset, PivotTables, summaries and campaign performance analysis.
- `Marketing_Campaign_Performance_ROI_Excel_Stage_Documentation.docx` – Supporting documentation explaining the Excel analysis and its findings.

## A note on the analysis

The ROAS comparisons in this Excel stage use average ROAS values from the dataset. These arithmetic averages should not be confused with the estimated weighted ROAS calculated in the SQL and Python stages.

The dataset does not contain a separate verified revenue column, and the definition of ROAS is not fully documented. Therefore, the analysis should not be interpreted as verified revenue or profit.

The findings are descriptive. They identify patterns and differences in campaign performance but do not establish that a particular audience, funnel stage or retargeting strategy caused better results.
