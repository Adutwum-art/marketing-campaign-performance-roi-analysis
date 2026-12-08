# DAX Measures --- Marketing Campaign Performance & ROI Analysis

This document records the four DAX measures used in the Power BI report.
The measures support the report's campaign performance, audience and
funnel, and weekly trend analysis.

## 1. Total Spend

``` dax
Total Spend =
SUM('Coffeeshop_Personalization_Campaign_Data'[Spend])
```

**What it calculates**

Adds the `Spend` values for the records currently included by the
report's filters.

**Why it is useful**

It provides the advertising investment baseline. Management can use it
to understand how much was spent overall or within a selected campaign,
audience, funnel stage, retargeting approach, or period.

**How to interpret it**

A higher value means more advertising spend was recorded for the
selected data. Spend alone does not indicate whether that investment
performed well.

## 2. Total Conversions

``` dax
Total Conversions =
SUM('Coffeeshop_Personalization_Campaign_Data'[Conversions])
```

**What it calculates**

Adds the recorded `Conversions` values for the records currently
included by the report's filters.

**Why it is useful**

It shows the volume of recorded conversion events associated with the
selected campaigns or segments. It can be compared with advertising
spend to assess conversion efficiency.

**How to interpret it**

The dataset does not define the conversion event. Therefore, this
measure should be described as recorded conversions, not necessarily
purchases, customers, or leads.

## 3. Estimated Weighted ROAS

``` dax
Estimated Weighted ROAS =
DIVIDE(
    SUMX(
        'Coffeeshop_Personalization_Campaign_Data',
        'Coffeeshop_Personalization_Campaign_Data'[Spend] *
        'Coffeeshop_Personalization_Campaign_Data'[ROAS]
    ),
    [Total Spend]
)
```

**What it calculates**

For the records currently included by the report's filters, it
multiplies each record's spend by its ROAS, adds those products, and
divides the result by total spend.

In other words:

\[ `\text{Estimated Weighted ROAS}`{=tex} =
`\frac{\sum(\text{Spend} \times \text{ROAS})}{\sum(\text{Spend})}`{=tex}
\]

**Why it is useful**

It provides a spend-weighted ROAS measure for comparing campaigns and
segments. Records with more spend contribute more to the overall result
than records with less spend.

**How to interpret it**

A value of 2.42 means the spend-weighted ROAS in the dataset is
approximately 2.42. The dataset does not provide a separate verified
revenue field or document the ROAS attribution basis. Any revenue
implied by multiplying spend by ROAS is therefore an estimate, not
independently verified revenue. Do not describe ROAS as profit or
profitability.

## 4. Cost per Recorded Conversion

``` dax
Cost per Recorded Conversion =
DIVIDE(
    [Total Spend],
    [Total Conversions]
)
```

**What it calculates**

Divides total advertising spend by the number of recorded conversions
for the records currently included by the report's filters.

**Why it is useful**

It provides an efficiency measure that helps compare the spend required
to generate recorded conversions across campaigns and other segments.

**How to interpret it**

A lower value indicates less recorded spend per recorded conversion. It
should be considered alongside estimated weighted ROAS and conversion
volume rather than used as the sole measure of campaign success.

## Important data and interpretation notes

-   The dataset does not specify the currency or unit for `Spend`; this
    report therefore displays spend without a currency symbol.
-   The dataset does not define what qualifies as a conversion. The
    report uses the term **recorded conversions**.
-   The dataset does not contain a separate verified revenue column.
    ROAS-based revenue calculations are estimates based on
    `Spend × ROAS`.
-   The source does not document the ROAS attribution methodology.
    Interpret ROAS comparisons cautiously.
-   The findings are descriptive. They identify patterns and differences
    but do not establish that a campaign characteristic caused an
    outcome.

## Where the measures are used

  -----------------------------------------------------------------------
  Measure                             Main use in the report
  ----------------------------------- -----------------------------------
  Total Spend                         Overall performance KPIs and weekly
                                      advertising spend

  Total Conversions                   Overall performance KPIs and weekly
                                      recorded conversions

  Estimated Weighted ROAS             Overall KPI; retargeting, funnel,
                                      audience, and weekly ROAS
                                      comparisons

  Cost per Recorded Conversion        Overall KPI and campaign-level cost
                                      comparison
  -----------------------------------------------------------------------
