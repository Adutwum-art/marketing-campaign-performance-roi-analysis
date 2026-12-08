# Marketing Campaign Performance & ROI Analysis

## Project Overview

This project analyses advertising campaign performance using Excel, PostgreSQL, Python and Power BI. The objective is to evaluate advertising efficiency, recorded conversions, campaign returns and opportunities for improvement.

## Business Questions

- Which advertising strategies deliver the strongest returns?
- Are campaigns generating conversions efficiently?
- How is advertising spend distributed?
- How does performance change over time?
- Which campaigns require further investigation?
- What actions can management take to improve performance?

## Tools Used

| Tool | Purpose |
|---|---|
| Excel | Exploratory analysis and PivotTables |
| PostgreSQL | Data aggregation and campaign comparisons |
| Python | Data quality checks and campaign analysis |
| Power BI | Interactive reporting and visualisation |

## Project Structure

- `excel/` – Excel workbook and analysis documentation.
- `sql/` – SQL query documentation and campaign summary.
- `python/` – Python notebook, dataset and analysis files.
- - `powerbi/` – Power BI dashboard, PDF export, DAX measures, methodology and dashboard screenshots.

## Important Findings

- Total advertising spend: 433,804.48.
- Total recorded conversions: 2,237.
- Overall cost per recorded conversion: 193.92.
- Approximately 30.14% of advertising spend was associated with records that generated zero recorded conversions.
- Campaign performance varied considerably, highlighting areas for further investigation.

## Important Data Limitations

The dataset does not define the conversion event or the attribution methodology behind ROAS. Estimated weighted ROAS is calculated using the supplied spend and ROAS values; it is not independently verified revenue or profit. The analysis is descriptive and does not establish causation.

## Conclusion

The project demonstrates an end-to-end analytical workflow, from data preparation and SQL analysis to Python-based investigation and business intelligence reporting. It translates campaign data into findings that can support more informed advertising decisions.
