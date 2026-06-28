# Part 4 — Tableau Executive Dashboard & Data Storytelling

## Business Problem Summary
The retail leadership team needs a single executive dashboard to monitor sales performance, profitability, customer segments, category performance, shipping performance, discount impact, and return patterns — and to surface concrete business opportunities and risks rather than a disconnected set of charts.

## Dataset Description
**File:** `data/dashboard_sales_data.xlsx`
**Size:** 4,200 orders, 20 fields, covering January 1, 2024 – December 31, 2025.

| Field | Type | Description |
|---|---|---|
| order_id | String (unique key) | Unique order identifier |
| order_date | Date | Date order was placed |
| ship_date | Date | Date order was shipped |
| customer_id | String | Customer identifier |
| customer_segment | Categorical | Consumer, Corporate, or Home Office |
| region | Categorical | Business region (North/South/East/West) — kept as a plain string; no geographic role assigned since it's used only for a sorted bar chart, not a map |
| state | Categorical (Geographic) | State (19 distinct states); Tableau auto-assigns a geographic role to this field, though it isn't used on a map in the current dashboard |
| city | Categorical (Geographic) | City |
| category | Categorical | Product category (Furniture, Office Supplies, Technology) |
| sub_category | Categorical | Product sub-category (13 distinct) |
| product_name | String | Product name |
| ship_mode | Categorical | Shipping mode (Standard/Second/First Class, Same Day) |
| sales | Numerical (measure) | Sales amount |
| quantity | Numerical (measure) | Units sold |
| discount | Numerical (measure) | Discount as a decimal (0.0–0.35) |
| profit | Numerical (measure) | Profit amount (can be negative) |
| return_flag | Binary/flag | 1 if the order was returned, else 0 |
| delivery_days | Numerical (measure) | Days between order date and ship date |
| customer_rating | Numerical (measure) | Customer rating, 1–5 |
| campaign_channel | Categorical | Acquisition/campaign channel |

A `data_dictionary` sheet with the same field descriptions is included in the workbook itself.

## Tableau Workbook Description
`tableau/executive_dashboard.twbx` is a packaged workbook containing the source data extract plus the following sheets: **Sales Trend**, **Regional Performance**, **Category Profitability**, **Customer Segment**, **shipping performance**, **Discount vs. Profit**, **Return Analysis**, four KPI sheets (**KPI - Total Sales**, **Total Profit**, **Overall Margin**, **Return Rate**), and one combined dashboard tab (**Dashboard 1**, displaying the title "Retail executive sales dashboard"). A couple of earlier draft sheets (an extra "Category Profitability" copy and an extra "Shipping Performance" copy) remain in the workbook as unused leftovers from iteration — they are not placed on the dashboard and can be deleted for tidiness.

## Calculated Fields Created
| Field | Formula | Logic |
|---|---|---|
| Profit Margin | `SUM([profit]) / SUM([sales])` | Profit as a % of sales |
| Cost | `[sales] - [profit]` | Implied cost per order |
| Average Order Value | `SUM([sales]) / COUNTD([order_id])` | Sales per order (each row = one unique order) |
| Return Rate | `SUM([return_flag]) / COUNTD([order_id])` | Share of orders returned |
| Shipping Delay Bucket | `IF [delivery_days] <= 1 THEN "0-1 Days (Fast)" ELSEIF [delivery_days] <= 3 THEN "2-3 Days (Standard)" ELSEIF [delivery_days] <= 5 THEN "4-5 Days (Slow)" ELSE "6+ Days (Very Slow)" END` | Categorizes delivery speed into business-meaningful tiers |
| Order Margin (additional) | `[profit] / [sales]` | Row-level margin, used for the discount-vs-profit scatter plot |
| Discount Bucket (additional) | `IF [discount] = 0 THEN "0%" ELSEIF [discount] <= 0.1 THEN "0-10%" ELSEIF [discount] <= 0.2 THEN "10-20%" ELSEIF [discount] <= 0.3 THEN "20-30%" ELSE "30%+" END` | Groups discount levels for the discount-impact analysis |

Full explanation of why each field matters is in `outputs/business_insights.md`.

## Dashboard Components
- Dashboard title: "Retail executive sales dashboard"
- 7 chart views: Sales Trend, Regional Performance, Category Profitability, Customer Segment, Return Rate by Shipping Delay, Discount vs. Profit, Return Rate by Category & Customer Segment
- 4 KPI cards: Total Sales, Total Profit, Overall Margin, Return Rate
- Color usage: Regional Performance and Category Profitability are color-encoded by the Profit Margin calculated field (sequential gradient, not arbitrary categorical color); Return Rate by Category & Customer Segment is color-encoded by the Return Rate field (red sequential palette)

## Filters and Interactions Used
- Region (checklist filter, applied to all worksheets using this data source)
- Order Date (date filter, applied to all worksheets using this data source)
- Customer Segment (checklist filter, applied to all worksheets using this data source)
- Dashboard action: selecting a mark on the Customer Segment view filters every other sheet on the dashboard (filter action, source = Customer Segment, target = entire dashboard)

## Key Business Insights
See `outputs/business_insights.md` for the full write-up. Headlines:
- Technology drives 71% of profit at an 18.2% margin; Furniture drags margin down to 6.9%.
- Discounts above ~20% turn unprofitable; loss-making orders average 27% discount vs. 13.7% company-wide.
- Furniture has roughly double the return rate of Technology, concentrated in Bookcases and Chairs.
- East region is the slowest-shipping, highest-return region.

## Dashboard Story Summary
See `outputs/dashboard_story.md` for the full leadership narrative. In short: the business is growing in revenue but not proportionally in profit, because discount-driven losses in Furniture are offsetting gains in Technology. The recommended path is tighter discount governance on Furniture and continued investment in Technology, particularly Phones and Accessories.

## Assumptions and Limitations
- Each row in the dataset represents one unique order (`order_id` is unique across all 4,200 rows), so Average Order Value is calculated per order, not per customer.
- `customer_rating` has 32 missing values and `campaign_channel` has 24 missing values out of 4,200 rows; these are excluded automatically by Tableau aggregations rather than imputed.
- `delivery_days` is described in the data dictionary as the gap between order and ship date, not order-to-delivery; it is treated here as a proxy for shipping/fulfillment speed.
- Return reasons are not captured — only a binary flag — so root causes behind return-rate differences are inferred from correlated patterns, not direct evidence.
- The dataset covers two years (2024–2025) and 19 Indian states; findings should be validated against a longer time window before being used for multi-year planning.

## Screenshots Included
- `screenshots/full_dashboard.png` — complete executive dashboard
- `screenshots/sales_trend_view.png` — sales trend chart
- `screenshots/regional_performance_view.png` — regional/state performance
- `screenshots/category_profitability_view.png` — category/sub-category profitability
- `screenshots/filter_interaction_view.png` — evidence of filter/action interaction