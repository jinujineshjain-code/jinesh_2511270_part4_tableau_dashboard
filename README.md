# Part 4: Tableau Executive Dashboard & Data Storytelling
**Student:** Jinesh R Jain | **ID:** 2511270 | **Module:** 6

---
## Business Problem
Build an executive dashboard for a retail leadership team to monitor sales performance, profitability, segment behaviour, shipping performance, discount impact, and return patterns.

## Tools Used
Tableau Public, Excel, Claude AI

## Dataset
- **File:** dashboard_sales_data.xlsx | **Rows:** 4,200 | **Columns:** 28
- Key fields: order_date, sales, profit, discount, region, category, sub_category, customer_segment, ship_mode, return_flag, delivery_days

## Tableau Workbook
- **File:** `tableau/executive_dashboard.twbx`
- Opens with Tableau Desktop 2023.3+
- Contains all views and dashboard with filter interactions

## Calculated Fields Created
| Field | Formula |
|-------|---------|
| Profit Margin | profit / sales |
| Cost | sales - profit |
| Avg Order Value | {FIXED customer_id: AVG(sales)} |
| Return Rate | return_flag (binary) |
| Shipping Delay Bucket | Categorised by delivery_days |

## Dashboard Components
1. **Sales Trend** — Line chart: monthly sales & profit over time
2. **Regional Performance** — Bar charts: sales and margin by region
3. **Category Profitability** — Horizontal bars: sub-category sales and margins
4. **Segment Analysis** — Heatmap: segment × region; bar: return rate by segment
5. **Discount vs Profit** — Scatter plot: relationship between discount and profit
6. **Shipping Performance** — Bar chart: avg delivery days by ship mode
7. **Return Analysis** — Bar chart: return rate by customer segment
8. **KPI Cards** — Total Sales, Total Profit, Profit Margin, Order Count

## Filters Available
- Region, Category, Customer Segment, Date, Ship Mode

## Key Business Insights
1. Sales are seasonal — peak in Q4 requires advance inventory planning
2. Discounts above 20% significantly compress profit margins
3. Corporate segment has high order value but also higher return rate
4. Standard Class shipping SLA is the weakest delivery experience
5. South and West regions show strong growth potential
6. Several sub-categories operate at near-zero profit margins
7. Return rates differ by segment — targeted intervention needed
8. Off-season revenue troughs represent a growth opportunity

## Dashboard Story Summary
₹217.0M in total sales, 15.3% margin. Key risks: discount creep, seasonal concentration, return rates. Key actions: discount cap policy, logistics investment, off-season campaigns.

## Assumptions & Limitations
- Return_flag is binary — return reasons unknown
- No external benchmark data for market share comparison
- Tableau workbook requires Tableau Desktop or Tableau Reader to open

## Screenshots
- `screenshots/full_dashboard.png` — Complete executive dashboard
- `screenshots/sales_trend_view.png` — Monthly sales trend
- `screenshots/regional_performance_view.png` — Regional sales and margin
- `screenshots/category_profitability_view.png` — Category/sub-category analysis
- `screenshots/filter_interaction_view.png` — Segment × region heatmap + return rate
