# PR18 Data Analytics Practical

## Overview
This project was generated from the uploaded `PR18.ipynb` notebook.

The notebook performs:
1. CSV data loading
2. Feature engineering
3. Revenue normalization
4. Pivot restructuring
5. Branch-level aggregation

## Dataset Used
`PR18.csv` was referenced in the notebook, but the CSV file was not uploaded.
To complete the deliverables, the dataset was **reconstructed from the notebook's printed output**.

## Reconstructed Input Data
| Branch | Month | Revenue | Operating_Costs |
|---|---|---:|---:|
| East | Jan | 5000 | 3000 |
| West | Jan | 4500 | 2800 |
| North | Jan | 7100 | 4000 |
| South | Jan | 4800 | 2900 |
| East | Feb | 6200 | 3200 |
| West | Feb | 3900 | 3100 |
| North | Feb | 6800 | 3800 |
| South | Feb | 5100 | 3000 |
| East | Mar | 6400 | 3300 |
| West | Mar | 4200 | 3000 |
| North | Mar | 7200 | 4100 |
| South | Mar | 5300 | 3100 |

## Transformations Performed
### 1. Feature Engineering
- **Profit** = `Revenue - Operating_Costs`
- **Margin_%** = `(Profit / Revenue) * 100`

### 2. Quality Improvement
- **Rev_Score** created using Min-Max normalization:
  `Rev_Score = (Revenue - min(Revenue)) / (max(Revenue) - min(Revenue))`

### 3. Restructuring
- Profit pivot table with:
  - Rows: `Branch`
  - Columns: `Month`
  - Values: `Profit`

### 4. Aggregation
Final branch summary includes:
- Total Revenue
- Total Profit
- Average Margin

## Key Results
- **Total Revenue:** 66,500
- **Total Profit:** 27,200
- **Average Margin:** 39.73%
- **Top Branch by Profit:** North

## Final Aggregated Summary
| Branch | Revenue | Profit | Avg_Margin |
|---|---:|---:|---:|
| East | 17,600 | 8,100 | 45.61% |
| North | 21,100 | 9,200 | 43.61% |
| South | 15,200 | 6,200 | 40.76% |
| West | 12,600 | 3,700 | 28.95% |

## Files Generated
- `PR18_Analysis_Workbook.xlsx` → Excel workbook with formulas, summary, pivot matrix, dashboard sheet, and Power BI notes
- `PR18_output_dashboard.png` → dashboard-style PNG output
- `PR18_powerbi_data.csv` → clean dataset for Power BI import
- `PR18_PowerBI_Dashboard_Guide.md` → Power BI dashboard build guide

## How to Use
### Excel
Open `PR18_Analysis_Workbook.xlsx` to view:
- raw data
- calculated columns
- branch summary
- profit matrix
- dashboard layout

### Power BI
1. Import `PR18_powerbi_data.csv` or the Excel workbook
2. Create measures from the Power BI guide
3. Build cards, bar charts, and a matrix visual

## Note
If you upload the original `PR18.csv`, I can regenerate everything directly from the source file too.
