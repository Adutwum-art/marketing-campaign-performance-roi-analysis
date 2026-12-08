\# Python Analysis – Marketing Campaign Performance \& ROI



\## About this stage



I used Python to take a closer look at the marketing campaign data and understand how the campaigns were performing. The aim was to check the quality of the data, calculate campaign-level performance and identify areas that might need further investigation.



I used Pandas for data cleaning, calculations and analysis, and NumPy to help compare the Python results with the SQL analysis.



\## What I worked on



\- Loaded the campaign dataset and checked its structure.

\- Converted the campaign dates into the correct date format.

\- Checked for missing values, duplicate records and campaign coverage.

\- Calculated the cost per recorded conversion.

\- Looked at records where advertising spend generated zero recorded conversions.

\- Compared performance across the 36 campaigns.

\- Identified campaigns with low estimated weighted ROAS and high cost per recorded conversion.

\- Compared the Python results with the SQL summary to check that the main calculations were consistent.



\## Some findings



\- The dataset contained 1,872 records covering 36 campaigns.

\- Total advertising spend was 433,804.48.

\- The campaigns generated 2,237 recorded conversions.

\- Overall cost per recorded conversion was 193.92.

\- About 30.14% of total advertising spend was associated with records that had zero recorded conversions.

\- Six campaigns were flagged for further investigation because they had estimated weighted ROAS below 2.0 and cost per recorded conversion above 250.



\## Files in this folder



\- `marketing\_campaign\_performance\_analysis.ipynb` – The Jupyter Notebook containing the analysis, calculations and findings.

\- `Coffeeshop\_Personalization\_Campaign\_Data.csv` – The original campaign dataset used for the analysis.

\- `campaign\_sql\_summary.csv` – The SQL results used to cross-check the Python calculations.



\## A note on the analysis



The dataset does not provide a separate revenue column or explain exactly how ROAS and conversions were defined. For that reason, estimated weighted ROAS is based on the supplied ROAS values and advertising spend. It should not be treated as verified revenue or profit.



The findings are descriptive. They help identify patterns and campaigns worth investigating, but they do not prove what caused the differences in performance.

