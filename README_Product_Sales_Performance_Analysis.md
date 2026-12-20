# Product Sales Performance & Pricing Analysis

## Project Overview

This project investigates the daily sales performance and profitability
of a single retail product using a simulated retail dataset. The aim was
to move beyond reporting sales totals and understand whether changes in
selling price and sales volume translated into sustainable gross profit.

The analysis was completed as a sales case study using SQL for data
inspection, metric development and business analysis, Excel for data
preparation, and Power BI for interactive reporting.

## Business Problem

The business generated substantial sales revenue and sold a large number
of units, but its cost of sales exceeded revenue over the observation
period. The analysis therefore focused on understanding:

-   How the product's selling price and cost per unit changed over time.
-   Whether higher sales volume resulted in better profitability.
-   How a potential promotional price reduction affected demand and
    gross profit.
-   When revenue and profitability were strongest or weakest.
-   What actions management could consider to improve performance.

## Dataset

The supplied simulated dataset contains daily trading information for
one product sold by a large retail store.

-   **Records:** 1,053 daily observations
-   **Grain:** One record per trading day for the product
-   **Fields supplied:** Date, Sales, Cost Of Sales and Quantity Sold
-   **Currency:** South African rand (R)

The dataset covers 1,053 trading days from late 2013 to 2016. The 2016
annual result represents a partial year and should not be compared with
full-year results without that qualification.

> The source dataset was provided for the case study and is not included
> in this repository unless permission to redistribute it has been
> granted.

## Tools and Technologies

-   **Databricks SQL:** Data inspection, validation, calculations,
    analytical view creation and business analysis.
-   **Microsoft Excel:** Date preparation and review of the exported
    analytical dataset.
-   **Microsoft Power BI:** KPI cards, interactive date and year
    slicers, trend analysis and dashboard reporting.

## Analysis Workflow

### 1. Data inspection and validation

The source table was inspected to understand its structure, data types
and level of detail. Validation included:

-   Checking the total record count.
-   Reviewing the date range and column data types.
-   Checking for null values and duplicate records.
-   Checking whether dates were unique.
-   Checking for negative or zero sales, cost and quantity values.

The checks confirmed 1,053 records, with one observation per date and no
duplicate dates or missing values in the inspected source fields.

### 2. Metric development

An analytical view, `product_sales.analysis.daily_metrics`, was created
to calculate the main daily metrics:

  -----------------------------------------------------------------------
  Metric                              Calculation
  ----------------------------------- -----------------------------------
  Daily unit selling price            Sales / Quantity Sold

  Daily unit cost                     Cost Of Sales / Quantity Sold

  Daily gross profit                  Sales - Cost Of Sales

  Daily gross profit percentage       (Sales - Cost Of Sales) / Sales ×
                                      100

  Daily gross profit percentage per   Unit gross profit / Unit selling
  unit                                price × 100
  -----------------------------------------------------------------------

`NULLIF` was used in division calculations to protect against division
by zero.

### 3. Exploratory and business analysis

The analysis examined:

-   Overall revenue, cost of sales and gross profit.
-   Daily and average unit selling prices.
-   Unit cost and unit profitability.
-   Daily revenue and quantity fluctuations.
-   Monthly and annual revenue performance.
-   Gross profit and gross profit margin trends.
-   Profitable versus loss-making trading days.
-   High- and low-revenue days.

A seven-day rolling revenue average was also calculated to help
distinguish underlying movements from daily fluctuations.

### 4. Promotional pricing and price elasticity

A potential promotional period was investigated between **26 August and
8 September 2014**. The analysis compared three phases:

-   Before: 20--25 August 2014
-   Potential promotion: 26 August--8 September 2014
-   After: 9--15 September 2014

Average selling price, average daily quantity sold, gross profit and
gross profit margin were compared across the phases. Price elasticity of
demand (PED) was estimated using the midpoint percentage-change method.

The results suggested that demand was highly responsive to price
changes. During the potential promotion, average price decreased from
approximately **R33.33 to R30.82**, while average daily quantity sold
increased from approximately **8,486 to 13,500 units**. However,
profitability deteriorated during the lower-price period.

This is an observational comparison. The dataset does not explicitly
identify promotions, so the period is treated as a *potential
promotion*, not a confirmed campaign. Other factors may also have
influenced sales volume.

## Key Findings

The following headline results are based on the full 1,053-day analysis:

  KPI                                         Result
  -------------------------------- -----------------
  Total revenue                      R186.91 million
  Total cost of sales                R194.03 million
  Total gross profit                  -R7.12 million
  Overall gross profit margin                 -3.81%
  Total quantity sold                5,279,872 units
  Average daily revenue                  R177,502.21
  Average daily selling price                 R37.07
  Weighted average selling price              R35.40
  Profitable days                       446 (42.36%)
  Loss-making days                      607 (57.64%)

### Business insights

1.  **Revenue did not translate into profitability.** Total cost of
    sales exceeded total revenue, resulting in an overall gross loss of
    approximately R7.12 million.
2.  **Loss-making days were more frequent.** More than half of the
    observed trading days generated a gross loss.
3.  **The product's selling price varied.** Daily selling prices ranged
    from approximately R30.70 to R43.81, creating an opportunity to
    examine the relationship between price, volume and margin.
4.  **The potential promotion increased volume but weakened
    profitability.** Average daily units sold increased during the
    lower-price period, but gross profit performance deteriorated.
5.  **Revenue and sales volume fluctuated.** Daily and monthly
    performance was inconsistent, and higher sales activity did not
    necessarily mean stronger gross profit.
6.  **Annual revenue declined after 2014.** Revenue decreased from
    approximately R75 million in 2014 to R64 million in 2015. The 2016
    figure is partial-year data and must be interpreted accordingly.

## Power BI Dashboard

The Power BI report contains three pages:

### Page 1 --- Sales Performance Overview

Provides a high-level view of revenue, cost, gross profit, gross profit
margin and quantity sold. It includes date and year slicers, monthly
revenue trends, revenue versus cost of sales, gross profit trends and
profitable versus loss-making days.

### Page 2 --- Profitability & Cost Analysis

Focuses on gross profit performance, monthly profitability breakdown,
gross profit margin trends and the cost-to-revenue ratio. This page
helps identify periods where costs placed pressure on profitability.

### Page 3 --- Sales Drivers & Business Insights

Explores annual revenue, monthly sales volume, profitable versus
loss-making days, and the relationship between average unit selling
price and unit cost. It also communicates key business insights and
management recommendations.

## Recommendations

Based on the findings, management should consider:

-   Reviewing product pricing against unit costs to protect gross profit
    margins.
-   Evaluating promotions using both incremental volume and incremental
    gross profit, rather than revenue alone.
-   Investigating periods with unusually high costs or sustained losses.
-   Monitoring unit selling price, unit cost, gross profit margin and
    loss-making days regularly.
-   Investigating the causes of revenue and sales-volume fluctuations
    before making decisions based only on sales totals.

## Limitations

-   The dataset is simulated and represents only one product, not the
    full store or its entire product range.
-   The data is aggregated daily, so customer-level behaviour and
    transaction-level detail are unavailable.
-   Promotional activity is not explicitly labelled. The selected period
    is a potential promotion inferred from price and volume patterns.
-   The observed relationship between price and quantity does not
    establish that price changes alone caused the change in demand.
-   The 2016 annual result covers only part of the year and should not
    be treated as a full-year result.
-   Gross profit analysis uses the supplied cost of sales; other
    operating expenses are not available in the dataset.

## Repository Contents

Suggested repository structure:

``` text
product-sales-performance-analysis/
├── README.md
├── notebooks/
│   └── product_sales_analysis_daily.ipynb
├── powerbi/
│   └── Product Sales Daily Analysis.pbix
├── reports/
│   └── Product Sales Daily Analysis.pdf
└── images/
    ├── sales-performance-overview.png
    ├── profitability-cost-analysis.png
    └── sales-drivers-business-insights.png
```

Only include files and folders that are actually uploaded to the
repository. Do not upload the source dataset if it is confidential or
redistribution is not permitted.

## How to Explore the Project

1.  Open the notebook to follow the SQL inspection, metric calculations,
    promotional analysis and business findings.
2.  Open the Power BI `.pbix` file in Power BI Desktop to interact with
    the report and use the date and year slicers.
3.  Refer to the PDF export for a static view of the dashboard.

## Conclusion

This project demonstrates how daily sales data can be transformed into
business metrics and used to investigate commercial performance. The
central finding is that strong revenue and sales volume do not
automatically produce profitability. Pricing, product costs and
promotional decisions must be evaluated together to support sustainable
business performance.
