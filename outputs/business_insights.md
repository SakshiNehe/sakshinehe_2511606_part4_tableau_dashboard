# Business Insights — Executive Sales Dashboard

Dataset: `dashboard_sales_data.xlsx` | 4,200 orders | Jan 1, 2024 – Dec 31, 2025 | 4 regions, 3 categories, 13 sub-categories, 3 customer segments

---

### 1. Sales Trend
**Observation:** Overall sales grew from 2024 to 2025, but growth is slowing and shows clear seasonal dips.
**Data evidence:** Total sales rose from ₹106.2M (2024) to ₹110.8M (2025), a 4.3% YoY increase, while profit grew only 2.2% YoY (₹16.47M → ₹16.83M). Monthly sales repeatedly dip in spring (e.g., April–May) and recover in summer/year-end months.
**Business interpretation:** Revenue is growing, but profit is not keeping pace with revenue — costs/discounts are eating into the gains. The seasonal dip pattern suggests a recurring demand cycle rather than random noise.
**Recommended action:** Investigate what is driving the profit-growth lag (likely discounting — see Insight 5), and plan targeted promotions or inventory pushes ahead of the recurring low-demand months.

---

### 2. Regional Performance
**Observation:** South is the strongest region by revenue; East lags on both delivery speed and margin.
**Data evidence:** South leads with ₹64.7M in sales (margin 15.4%), followed by North (₹54.6M, 15.2%) and West (₹48.9M, 15.1%). East is smallest by sales (₹48.9M) and has the highest average delivery time (4.28 days vs. ~3.4 days elsewhere) and the highest return rate (4.9%).
**Business interpretation:** East's combination of slower fulfillment and more returns points to a regional logistics or warehousing gap rather than a demand problem.
**Recommended action:** Audit East region's fulfillment/distribution setup; piloting a faster shipping partner there could lift both satisfaction and margin.

---

### 3. Category / Sub-Category Profitability
**Observation:** Technology drives the business' profit; Furniture is barely profitable and actively destroys value in some sub-categories.
**Data evidence:** Technology generates ₹153.9M in sales at an 18.2% margin. Furniture generates ₹51.6M in sales but only a 6.9% margin — within Furniture, Bookcases (5.7% margin) and Tables (5.7% margin) are the weakest, and these two sub-categories alone account for 189 of the 288 orders that lost money company-wide.
**Business interpretation:** Furniture is being sold at volumes that don't translate into profit, largely because of high average discounting in that category (16.2% vs. 13.7% company-wide).
**Recommended action:** Review Furniture pricing and discount policy specifically for Bookcases and Tables; consider a discount cap for these sub-categories.

---

### 4. Customer Segment Behavior
**Observation:** Home Office customers spend the most per segment but also return the most.
**Data evidence:** Home Office leads in sales (₹74.5M) and has the highest return rate of the three segments (5.7% vs. 3.9% for Consumer and 4.0% for Corporate). Within Furniture specifically, Home Office returns spike to 9.1%, well above Furniture's 6.8–7.0% return rate for the other two segments.
**Business interpretation:** Home Office buyers are a high-value but higher-risk segment — likely sensitive to product fit/quality expectations for home furniture purchases.
**Recommended action:** Add clearer product sizing/quality information for Furniture items targeted at Home Office buyers to reduce return-driven losses on this segment's biggest category.

---

### 5. Discount Impact
**Observation:** Discounting above ~20% systematically destroys profit; the relationship is strong and consistent.
**Data evidence:** Orders with 0% discount carry a 20.6% margin; this falls steadily to 13.6% (10–20% discount), 8.0% (20–30% discount), and turns **negative (-5.0% margin)** for discounts of 30%+. The correlation between discount level and per-order margin is -0.60. Of the 288 loss-making orders in the dataset, the average discount applied was 27.3% — roughly double the company-wide average of 13.7%.
**Business interpretation:** Discounting is the single clearest, most quantifiable driver of unprofitable orders in this dataset.
**Recommended action:** Set an internal guardrail (e.g., approval required above 20% discount) and re-evaluate which products/sub-categories are routinely discounted past that threshold.

---

### 6. Shipping / Delivery Performance
**Observation:** Standard Class is the dominant shipping mode but also the slowest; delivery speed itself does not appear to drive returns.
**Data evidence:** Standard Class accounts for 2,435 of 4,200 orders (58%) and averages 4.7 delivery days, far above Same Day (0.4 days) and First Class (1.8 days). However, the correlation between delivery days and return rate is essentially zero (-0.0001), and Same Day delivery actually has the lowest return rate (2.5%) of all modes despite having the fewest orders.
**Business interpretation:** Slow delivery is a cost/efficiency issue, not a returns-driver — so fixing delivery speed won't, by itself, reduce returns. But Same Day's low return rate is worth understanding (it may correlate with smaller/local orders rather than mode itself).
**Recommended action:** Treat delivery speed and return rate as two separate problems. Consider whether expanding Same Day eligibility could both speed fulfillment and replicate its low-return profile, but validate with a controlled test rather than assuming causation.

---

### 7. Return Pattern
**Observation:** Returns are concentrated almost entirely in Furniture, especially among Home Office and Consumer buyers.
**Data evidence:** Furniture's return rate (7.7%) is roughly double Technology's (3.0%) and more than double Office Supplies' (3.7%). Within Furniture, Bookcases (8.4%) and Chairs (8.0%) have the highest return rates of any sub-category in the dataset.
**Business interpretation:** Returns are not a broad, dataset-wide problem — they are a specific, addressable Furniture-category issue, likely tied to the same high-discount, lower-quality-expectation dynamic flagged in Insights 3 and 5.
**Recommended action:** Run a root-cause review (damage in transit, sizing/fit mismatch, or quality issues) specifically for Bookcases and Chairs before making any company-wide returns-policy change.

---

### 8. Business Risk / Opportunity
**Observation:** The business has a concentrated risk (Furniture's discount-driven losses) and a concentrated opportunity (Technology's scalable margin).
**Data evidence:** Technology already delivers the highest margin (18.2%) on the largest revenue base (₹153.9M) with the lowest return rate (3.0%) of any category — and within it, Phones (18.5% margin) and Accessories (18.3% margin) are the strongest performers. Furniture, by contrast, contributes 24% of company sales but only 11% of company profit, and contains the sub-categories responsible for the majority of loss-making orders.
**Business interpretation:** Reallocating marketing/inventory investment from low-margin Furniture sub-categories toward proven Technology sub-categories is a lower-risk path to profit growth than trying to fix Furniture's structural discount problem.
**Recommended action:** Leadership should evaluate a deliberate sales-mix shift — protect and grow Technology (especially Phones/Accessories), while tightening discount governance on Furniture rather than expanding it.

---

*Note: All figures above are computed directly from `dashboard_sales_data.xlsx`. Replace/extend with screenshot-specific callouts once the Tableau dashboard is built, if your view surfaces additional detail (e.g., a specific state or month).*
