# Task 3 - Management KPI Dashboard

## Overview
A Jupyter notebook dashboard built on retail sales data. It shows 4 KPI cards, a monthly trend, category margin, a regional comparison, and Region and Month filters. Numbers reconcile to Task 02.

## Dashboard screenshot
![Dashboard screenshot](dashboard-both-screenshots.png)

## Files
- `kpi-dashboard.ipynb` - cleaning, dashboard and validation tests
- `retail-sales-raw-6.csv` - raw input data
- `data-dictionary-2.csv` - column definitions
- `validation-template-3.csv` - validation test results
- `dashboard-validation.xlsx` - validation workbook provided with the task
- `dashboard-both-screenshots.png` - screenshots of the dashboard

## How to run
1. Install: `pip install pandas matplotlib ipywidgets ipykernel`
2. Open `kpi-dashboard.ipynb` in VS Code (or Jupyter).
3. Select a Python 3.13 kernel and click Run All.
4. Use the Region and Month dropdowns to filter.

## Data cleaning
| Step | Rows |
|------|------|
| Raw rows | 525 |
| Duplicates removed | 25 |
| Invalid dates removed | 9 |
| Missing unit_price removed | 8 |
| Clean rows | 483 |
| Returned orders excluded | 39 |
| Sales rows used for KPIs | 444 |

Category names are standardised (for example "home" becomes "Home").

## KPI definitions
- **Net Sales** = sum of quantity x unit_price (returned orders excluded)
- **Total Profit** = Net Sales - sum of quantity x unit_cost
- **Profit Margin** = Total Profit / Net Sales x 100
- **Orders** = number of sales rows after cleaning

## Results (Region = All, Month = All)
- Net Sales: 699,180
- Total Profit: 244,663
- Profit Margin: 35.0%
- Orders: 444

## Reconciliation to Task 02
Net Sales of 699,180 and 444 sales rows match the Task 02 analysis.

## Validation tests
| ID | Test case | Result |
|----|-----------|--------|
| T01 | Normal input (net sales matches Task 02) | PASS |
| T02 | Missing or empty input (no missing date or price after cleaning) | PASS |
| T03 | Constraint violation (quantity, price, cost and returned flag valid) | PASS |
| T04 | Filter reconciliation (sum of regions equals total) | PASS |

Details are in `validation-template-3.csv`.

## Assumptions
- Returned orders (returned = 1) are excluded from sales.
- Rows with invalid dates or missing unit_price are removed.