# Sales and Profit Analysis Dashboard

Sales and Profit Analysis Dashboard using Power BI | Interactive Business Intelligence & Data Visualization

## About the Project
An end-to-end Power BI business intelligence project analyzing sales, profit, quantity, and regional performance across Superstore data—covering regional splits, monthly trends, state-level filtering, and product sub-categories.

## Dashboard Preview
<img width="1007" height="608" alt="Sales and Profit Dashboard" src="https://github.com/user-attachments/assets/7d9f5b4e-e970-41be-9981-6dca88710fdb" />

## Key KPIs & Regional Snapshot
- **Total Sales:** ~$2.30M (from dashboard summary)
- **Regional Sales Share:** West (~$725.46K / 31.58%), East (~$678.78K / 29.55%), Central (~$501.24K / 21.82%), South (~$391.72K / 17.05%)
- **Seasonality:** November leads sales volume; Phones top product sub-category demand

## Key Features
- **Sales & Profit by Region:** Side-by-side regional comparison to spot revenue leaders and margin gaps.
- **Monthly Trends:** Tracks sales and profit seasonality across the calendar year.
- **Quantity Analysis:** Compares unit volume by region to separate volume drivers from pricing effects.
- **Sub-Category Breakdown:** Highlights top-performing product lines (e.g., Phones).
- **Interactive State Filtering:** Cross-filters visuals dynamically by state for root-cause checks.

## Data Prep, Modeling & DAX
- **Power Query:** Standardized column types, handled missing/null values, removed duplicates, and prepared clean date/region fields.
- **Data Modeling:** Structured relationships around fact sales data and lookup dimensions (replace with star-schema notes if you added a dedicated `Calendar` table).
- **Example DAX Measures:**
  - `Total Sales = SUM(Orders[Sales])`
  - `Total Profit = SUM(Orders[Profit])`
  - `Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)`

## Key Insights & Recommendations
- **West leads overall:** Highest sales and profit contribution; replicate best-performing promotions and fulfillment practices.
- **November peak:** Peak seasonal demand; lock in inventory and staffing ahead of Q4.
- **Phones lead sub-categories:** Protect stock availability and bundle high-margin accessories.
- **Central lags in profit:** Audit discounting, shipping costs, and returns before scaling volume campaigns.

## Repository Contents
- `Sales and profit BI Project.pbix` — Interactive Power BI report
- `Superstore Row data.xls` — Source dataset
- `sales and profit Dashboard.png` — Static dashboard export
- `README.md` — Project documentation

## Tools Used
- Microsoft Power BI
- Power Query
- DAX

## Project Outcome
Built practical skills in data cleaning, data modeling, DAX reporting, visual hierarchy, and turning raw retail figures into actionable business recommendations.
