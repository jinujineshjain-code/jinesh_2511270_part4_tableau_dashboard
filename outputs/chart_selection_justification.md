# Chart Selection Justification — Part 4
**Student:** Jinesh R Jain | **ID:** 2511270

---
## Chart Choices and Justifications

| Chart | Business Question | Chart Type | Why Appropriate |
|-------|-----------------|------------|-----------------|
| Monthly Sales & Profit Trend | How are sales changing over time? | Line chart | Lines show continuity and trends; dual-line compares sales vs profit simultaneously |
| Sales by Region | Which region performs best? | Horizontal bar chart | Bars make magnitude comparison easy; horizontal layout fits long region names |
| Profit Margin by Region | Which region is most profitable? | Bar chart | Direct comparison of a single KPI across categories |
| Sales by Sub-Category | Which products drive sales? | Horizontal bar chart (sorted) | Sorted order reveals ranking immediately |
| Profit Margin by Sub-Category | Which products are profitable? | Diverging bar chart | Positive/negative values make green/red distinction natural |
| Discount vs Profit | Does discounting hurt profit? | Scatter plot | Shows relationship/correlation between two continuous variables |
| Shipping Performance | Which ship mode is fastest? | Horizontal bar chart | Ordered bars reveal ranking clearly |
| Return Rate by Segment | Which segment returns most? | Bar chart | Simple comparison across a few categories |
| Segment × Region Sales | Where is each segment strongest? | Heat map | Shows interaction of two dimensions at once |

---
## Design Principles Applied

1. **Data-ink ratio** — Removed gridlines, top/right spines, unnecessary borders
2. **Colour consistency** — Same colour palette throughout; red = negative/risk, green = positive
3. **Sorting** — All bar charts sorted to make ranking immediately clear
4. **Labels** — Data labels on bars so users don't need to reference axes
5. **Hierarchy** — KPI cards at top give headline numbers; charts below give detail

---
## Mistakes Avoided

- No 3D charts (distort perception)
- No pie charts with many slices (hard to compare)
- No dual axes on the same chart unless clearly labelled
- No misleading truncated y-axis
- No chart types used purely for decoration
