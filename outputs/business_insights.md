# Business Insights — Part 4: Tableau Executive Dashboard
**Student:** Jinesh R Jain | **ID:** 2511270

---
## Calculated Fields Used
| Field | Formula | Purpose |
|-------|---------|---------|
| Profit Margin | profit / sales | Measures profitability per order |
| Cost | sales - profit | Derived cost per order |
| Avg Order Value | {FIXED customer_id: AVG(sales)} | Per-customer spending |
| Return Rate | return_flag | 1 = returned, 0 = not |
| Shipping Delay Bucket | IF delivery_days <= 2... | Categorises delivery speed |

---
## Business Insights

### 1. Sales Trend
**Observation:** Monthly sales show clear seasonality with peaks in certain months.
**Evidence:** Sales trend chart shows Q4 spikes consistent with festive/holiday demand.
**Interpretation:** The business is heavily seasonal — plan inventory and staffing accordingly.
**Action:** Pre-stock top-selling sub-categories before peak months.

### 2. Regional Performance
**Observation:** North leads in total sales volume.
**Evidence:** Regional bar chart shows sales distribution.
**Interpretation:** High-performing regions have better footfall or marketing investment.
**Action:** Replicate successful strategies from top region in underperforming ones.

### 3. Category Profitability
**Observation:** Electronics generates high sales but category margins vary by sub-category.
**Evidence:** Sub-category profit margin chart shows clear winners and losers.
**Interpretation:** Some sub-categories may be sold at near-zero margin.
**Action:** Review pricing strategy for low-margin sub-categories.

### 4. Customer Segment Behaviour
**Observation:** Corporate segment has higher average order value but also higher return rate.
**Evidence:** Segment × Region heatmap and return rate bar chart.
**Interpretation:** Corporate customers buy more but are also more selective.
**Action:** Improve product descriptions and quality checks for Corporate orders.

### 5. Discount Impact
**Observation:** Higher discounts strongly correlate with lower or negative profit.
**Evidence:** Discount vs Profit scatter plot shows downward trend above 20% discount.
**Interpretation:** Excessive discounting hurts profitability without proportional volume gains.
**Action:** Cap discounts at 20% for non-clearance items. Use targeted promotions instead of blanket discounts.

### 6. Shipping Performance
**Observation:** Standard Class has the highest average delivery days; Same Day has the lowest.
**Evidence:** Shipping performance bar chart.
**Interpretation:** Customers choosing Standard Class accept longer delivery — but delays beyond expected SLA can cause returns.
**Action:** Monitor Standard Class delivery SLA breaches; consider improving logistics partners.

### 7. Return Pattern
**Observation:** Return rates differ meaningfully across segments and regions.
**Evidence:** Return rate by segment chart shows Home Office has the highest return rate at 5.7%.
**Interpretation:** Certain segments may have unmet expectations or product mismatch.
**Action:** Add post-purchase surveys for high-return segments to identify root causes.

### 8. Business Risk
**Observation:** Orders with discount > 30% account for a disproportionate share of returns.
**Evidence:** Cross-filter of discount bucket × return_flag.
**Interpretation:** Deeply discounted items may attract price-sensitive customers with high return intent.
**Action:** Implement discount governance policy; track return rates per discount tier monthly.
