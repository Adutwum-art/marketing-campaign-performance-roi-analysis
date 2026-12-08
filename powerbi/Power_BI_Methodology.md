# Power BI Methodology --- Marketing Campaign Performance & ROI Analysis

## 1. Purpose

Power BI was used to present the campaign analysis in an interactive,
management-facing report. The report brings together overall performance
indicators, comparisons across campaign dimensions, weekly trends, and
evidence-based recommendations.

The analysis focuses on recorded advertising spend, recorded
conversions, and estimated weighted return on advertising spend (ROAS).

## 2. Data source

The Power BI report uses the campaign dataset:

`Coffeeshop_Personalization_Campaign_Data.csv`

The dataset contains 1,872 records and 11 columns, covering 36 campaigns
over 52 weekly dates, from 4 August 2024 to 27 July 2025.

The fields used in the report include:

-   Campaign_ID
-   Date
-   Funnel
-   Retargeting
-   Audience
-   Creative
-   Audience_Size
-   CTR
-   Conversions
-   ROAS
-   Spend

## 3. Data preparation in Power Query

The CSV file was imported into Power BI Desktop using Power Query.

The column data types were checked and assigned as follows:

  Field           Data type
  --------------- ----------------
  Campaign_ID     Text
  Date            Date
  Funnel          Text
  Retargeting     Text
  Audience        Text
  Creative        Text
  Audience_Size   Whole number
  CTR             Decimal number
  Conversions     Whole number
  ROAS            Decimal number
  Spend           Decimal number

The prepared data was loaded into the Power BI data model for reporting.

## 4. DAX measures

Four measures were created to support the report:

1.  **Total Spend** --- sums advertising spend in the current filter
    context.
2.  **Total Conversions** --- sums recorded conversions in the current
    filter context.
3.  **Estimated Weighted ROAS** --- calculates the spend-weighted ROAS
    using the sum of `Spend × ROAS` divided by total spend.
4.  **Cost per Recorded Conversion** --- divides total spend by total
    recorded conversions.

The formulas, calculation explanations, business purposes, and
interpretation notes are documented separately in
[`DAX_Measures.md`](DAX_Measures.md).

## 5. Report structure

The Power BI report contains four pages.

### Page 1 --- Campaign Performance

**Purpose:** Provide an overview of campaign performance and compare the
cost of generating recorded conversions across campaigns.

**Visuals and measures:** - KPI cards for Total Spend, Total
Conversions, Estimated Weighted ROAS, and Cost per Recorded
Conversion. - A campaign-level bar chart showing Cost per Recorded
Conversion by Campaign, sorted from highest to lowest.

**Business use:** Helps identify campaigns with relatively high or low
cost per recorded conversion for further investigation. Cost per
recorded conversion should be considered alongside estimated ROAS and
conversion volume.

### Page 2 --- Audience & Funnel Analysis

**Purpose:** Compare estimated weighted ROAS across retargeting
approaches, funnel stages, and audience groups.

**Visuals and measures:** - Estimated Weighted ROAS by Retargeting. -
Estimated Weighted ROAS by Funnel Stage. - Estimated Weighted ROAS by
Audience.

**Business use:** Helps identify descriptive differences between
campaign segments and areas that may warrant further investigation.
Small differences should not be overstated as decisive performance
advantages.

### Page 3 --- Campaign Trends

**Purpose:** Examine how advertising spend, recorded conversions, and
estimated weighted ROAS vary over the 52-week period.

**Visuals and measures:** - Weekly Estimated Weighted ROAS Trend. -
Weekly Advertising Spend. - Weekly Recorded Conversions.

**Business use:** Helps management observe changes and fluctuations over
time. The trends alone do not establish why performance changed or prove
that spend caused changes in conversions or ROAS.

### Page 4 --- Insights & Recommendations

**Purpose:** Summarise the main findings and translate them into
practical areas for management review.

**Content:** - KPI summary. - Key findings on retargeting, funnel-stage
comparisons, and campaign-level differences. - Recommendations to review
retargeting performance and investigate campaigns with weaker estimated
returns. - A data note describing important limitations.

**Business use:** Provides a concise management summary based on the
analysis presented in the other report pages.

## 6. Analytical interpretation and limitations

The report should be interpreted with the following limitations in mind:

-   **No separate verified revenue field:** The dataset contains ROAS
    but no independent revenue column. Any revenue implied by
    `Spend × ROAS` is estimated and has not been independently verified.
-   **ROAS methodology not documented:** The source data does not
    explain the attribution basis or calculation methodology behind the
    supplied ROAS values.
-   **Currency not specified:** The dataset does not identify the
    currency or unit used for Spend. The report therefore displays spend
    without a currency symbol.
-   **Conversion event not defined:** The dataset does not specify what
    counts as a conversion. The report uses the term **recorded
    conversions**, rather than assuming these represent purchases,
    customers, or leads.
-   **Descriptive analysis:** The report identifies patterns and
    differences. It does not establish causal relationships.
-   **Category definitions are limited:** The dataset does not define
    the detailed meaning of all category labels, such as Creative or
    Retargeting subtypes. Interpret these labels as supplied.

## 7. Tools used

-   **Power BI Desktop:** Data import, data preparation through Power
    Query, DAX measures, visualisation, and report development.
-   **DAX:** Calculation of the report's core performance measures.

## 8. Report deliverables

The Power BI project folder contains:

-   The editable Power BI report (`.pbix`).
-   A PDF export of the report.
-   Dashboard screenshots for the four report pages.
-   DAX measure documentation.
-   This methodology document.
