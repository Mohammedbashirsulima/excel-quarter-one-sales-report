# Q1 Sales Report and Cancellation Analysis (Excel)

**How did Q1 2023 sales compare with Q1 2022, and why were so many Road Bike orders cancelled?**

An Excel workbook built from a messy bike-store order file (245 order lines, January to March of 2022 and 2023). I cleaned the data, filled in the Q1 year-over-year report, and investigated a 47.6% cancellation rate on Road Bikes. Every number in the report and the analysis is a live formula.

## Screenshots

| Q1 report | Cancellation analysis |
|---|---|
| ![Q1 report](images/q1-report.png) | ![Cancellation analysis](images/cancellation-analysis.png) |

## Key findings

**Q1 2022 vs Q1 2023** (Cancelled lines excluded, revenue before tax)

| | 2022 | 2023 | Increase |
|---|---|---|---|
| January | $75,700 | $111,200 | 46.9% |
| February | $87,300 | $105,900 | 21.3% |
| March | $84,300 | $121,500 | 44.1% |
| **Q1 revenue** | **$247,300** | **$338,600** | **36.9%** |
| **Q1 units sold** | 127 | 178 | 40.2% |

**Road Bike cancellations**

- 31 of 245 order lines were cancelled (12.7%). 30 of them were Road Bikes (30 of 63 lines, 47.6%).
- Every cancelled line has an order quantity of 3 (31 of 31), and no line with quantity 3 was shipped.
- Road Bikes look worst because they hold 30 of the 31 quantity-3 lines. Road Bike lines with quantity 1 or 2 were never cancelled (0 of 33).
- The 30 cancelled Road Bike lines all share: quantity 3, size M, Credit Card payment, a "1000" model, and only 5 customers.
- The cancelled lines are worth $166,800 before tax, 22.2% of all order value.
- Subcategory does not explain it: Aero, Cyclocross, Gravel, Racing and Touring all sit at about 50%.

**Caveat:** quantity 3, size M, Credit Card, the 1000 series and the 5 customers overlap perfectly, and the file has no cancellation-reason column. The data shows where to look, not what the cause is. Suggested next steps: get the cancellation reason for those 5 orders, check whether orders of 3 or more units need approval or hit a card limit, and check stock of size M 1000-series bikes.

## What I did

**1. Cleaned the data**

| Problem in the original file | Fix |
|---|---|
| "Product Category" header sat above an empty column, away from its data | Moved the header, removed the empty column |
| Month and Year columns empty | Formulas from Order Date |
| Total (Before Tax) and Tax Due empty, so Order Total was 0 on every row | Rebuilt: Retail x Quantity, tax from one input cell, Order Total |
| 20 wholesale prices with rounding noise (for example 896.9999999) | Rounded to 2 decimals |
| One retail price below its wholesale price (EnduroMaster 2000: 1,600 vs 1,872) | Corrected to 2,600, the price on the other 9 rows. Original kept in a cell note |
| Header with a leading space | Trimmed |
| Order IDs reused (48 unique across 245 lines) | Flagged, not changed. The analysis counts order lines |

**2. Built the Q1 report** with SUMIFS formulas that exclude Cancelled lines, plus a chart.

**3. Analysed the cancellations** with COUNTIFS tables by category, order quantity, size, payment method, model series, subcategory and customer, plus charts and written findings.

Every change is listed in the workbook's **Cleaning Log** sheet.

## Workbook contents

| Sheet | Purpose |
|---|---|
| Summary | Cleaned data (columns E to X), Q1 report tables and chart (columns A to D) |
| Cancellations | Headline numbers, six breakdown tables, two charts, findings |
| Cleaning Log | Every issue found, the action taken and where |

## Assumptions

- Revenue = Retail Price x Order Quantity, before tax. Cancelled lines are excluded.
- The file has no tax rate. The tax rate cell (Summary!B17, yellow) is set to 0%. Enter your rate and Tax Due and Order Total update.

## Tools

Microsoft Excel: SUMIFS, COUNTIFS, CHOOSE, charts, filters, data validation of results against an independent calculation.

## Repository contents

```
├── 1_Quarter-One-Report_Cleaned.xlsx
├── README.md
└── images/
    ├── q1-report.png
    └── cancellation-analysis.png
```

## Author

**Mohamed Bashier**, entry-level Data Analyst
LinkedIn: https://www.linkedin.com/in/mohamedbashirh-dabi
