# Financial Performance Dashboard (Power BI)

This repository contains an interactive Power BI financial dashboard built for The Finance Group case study. It covers P&L performance, cash flow, budget variance, and working capital over a 24-month period (January 2023 to December 2024).

## Project Structure

```
.
├── data/
│   └── financial_case_study_data.csv                 # 480 monthly records
├── dashboard/
│   ├── Financial_Dashboard.pbix                      # Power BI dashboard file
│   └── ExecutiveFinanceTheme.json                    # Custom Power BI color theme
├── reports/
│   ├── Financial_Dashboard_Executive_Summary.pdf
│   └── Financial_Dashboard_Executive_Summary.docx
├── docs/
│   └── PowerBI_Case_Study.docx                       # Original case study brief
└── README.md
```

## Data Preparation and Assumptions

- Validated all 480 monthly records (4 Regions x 5 Products/Services x 24 Months) with zero missing values and zero duplicates.
- Verified accounting consistency for Gross Profit (`Revenue - COGS`) and EBITDA (`Gross Profit - Opex`).
- Converted numeric month values (1 to 12) into a sorted Month Name column (Jan to Dec) using calendar sort order so trend visuals and slicers appear chronologically.
- Calculated Net Cash Flow dynamically as `Cash Inflows - Cash Outflows` since it was not stored as a separate column.

## KPI and DAX Measures

- Gross Margin %: `DIVIDE(SUM('Gross Profit'), SUM(Revenue), 0)` (ratio of sums instead of averaging row percentages)
- EBITDA %: `DIVIDE(SUM(EBITDA), SUM(Revenue), 0)`
- Net Cash Flow: `SUM('Cash Inflows') - SUM('Cash Outflows')`
- Budget Variance %: `DIVIDE(SUM(Revenue) - SUM('Revenue Budget'), SUM('Revenue Budget'), 0)` (formatted green for >= 0% and red for < 0%)
- Avg Receivables Ageing: `AVERAGE('Receivables Ageing (Days)')`

## Headline Metrics (Jan 2023 - Dec 2024)

- Total Revenue: $23.61M
- Gross Margin %: 45.55%
- EBITDA %: 24.81%
- Net Cash Flow: +$688K
- Budget Variance %: -24.23%

## Key Insights and Recommendations

- Budget shortfall across all regions (-24.23%): Actual revenue ($23.61M) trailed the $31.16M budget in every region. North came closest to plan (-19.62%, $6.05M revenue, 26.36% EBITDA margin), while South missed the most (-27.15%, $5.76M revenue, 23.59% EBITDA margin).
- Product and service mix: Product C generated the highest revenue ($4.91M, 25.10% EBITDA margin), while Service X delivered the strongest operating margin (25.66% on $4.80M). Product A lagged on both volume ($4.53M) and margin (23.10%) and should be reviewed for pricing or cost improvements.
- Cash flow and working capital: Net cash stayed positive overall (+$688K), peaking in May 2024 (+$55.6K) and tightening in Jan 2024 (+$7.5K). Receivables ageing averaged 28.2 days in East versus 30.0 days in South, so tightening collections in South can free up working capital.

## How to View the Dashboard

1. Open `dashboard/Financial_Dashboard.pbix` in Power BI Desktop.
2. If prompted for the source file location, select `data/financial_case_study_data.csv` and refresh the dataset.
3. Read `reports/Financial_Dashboard_Executive_Summary.pdf` for the one-page summary.

## Tools Used

Microsoft Power BI Desktop, DAX, Power Query, JSON theme customization, CSV.
