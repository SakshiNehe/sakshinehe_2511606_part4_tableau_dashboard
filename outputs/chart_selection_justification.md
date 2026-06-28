# Chart Selection Justification

For each major view in the executive dashboard, this document explains the business question it answers, why the chart type was chosen, which fields drive color/size/label/filter, the design principle applied, and the mistake that choice avoids.

---

### 1. Sales Trend View — Line Chart, Colored by Profit
- **Question answered:** How is sales performing over time, and where in that trend is profit strongest or weakest?
- **Why this chart:** A line chart is the standard, least-distorting way to show a continuous time series. Coloring the line by Profit (rather than drawing a second profit line) keeps the view to a single trajectory while still surfacing where in time profit ran high vs. low — useful since sales and profit don't always move together.
- **Fields used:** Columns = `order_date` (continuous, monthly); Rows = `SUM(sales)`; Color = `SUM(profit)` (continuous gradient along the line).
- **Design principle applied:** Show trend over time with a continuous axis, not discrete bars, so the eye reads a trajectory rather than disconnected categories; added a second variable (profit) through color instead of a second axis, avoiding the visual competition of dual axes.
- **Mistake avoided:** Did not truncate the Y-axis (which would visually exaggerate small monthly fluctuations) and did not force a second line/dual axis, which often misleads by implying two measures share a comparable scale when they don't.

### 2. Regional Performance View — Horizontal Bar Chart
- **Question answered:** Which regions drive sales, and how do they compare?
- **Why this chart:** With only 4 regions, a sorted horizontal bar chart gives an immediate, precise ranking — simpler and clearer than a map for this few categories, and avoids the geographic-role setup a map would require for limited added value at this level of granularity.
- **Fields used:** Rows = `region` (sorted descending by sales); Columns = `SUM(sales)` (also shown as the bar label); Color = `Profit Margin` calculated field (sequential gradient).
- **Design principle applied:** Sorted by value rather than alphabetically, and switched from arbitrary categorical coloring to a single meaningful gradient — avoids accidentally implying a "good/bad" judgment through unrelated hue choices (e.g., red vs. green) on what is just a ranking.
- **Mistake avoided:** Avoided introducing a geographic map purely for visual novelty when it wasn't needed to answer the business question — added complexity (geographic roles, projection distortion at state level) without added clarity for a 4-region comparison.

### 3. Category Profitability View — Dual Horizontal Bar Chart (Sub-Category: Sales + Profit Margin)
- **Question answered:** Which categories and sub-categories drive profit, and which destroy it?
- **Why this chart:** Two side-by-side horizontal bar panes — one for `SUM(sales)`, one for `Profit Margin` — sharing the same `sub_category` rows. A treemap was tried first, but rejected: with 13 sub-categories ranging from ~₹2M to ~₹40M in sales, treemap tile size is driven by sales, which buries the smaller-but-critical sub-categories (Bookcases, Tables) behind the much larger Technology tiles. The dual-bar layout shows every sub-category's margin at equal visual weight regardless of its dollar size.
- **Fields used:** Rows = `sub_category`; Columns = `SUM(sales)` and `Profit Margin` (calculated field) as two separate bar panes; rows sorted ascending by Profit Margin so the lowest-margin, highest-risk sub-categories (Bookcases, Tables) surface at the top.
- **Design principle applied:** Equal visual weight per category regardless of size, plus sorting by the metric that matters most to the business question (margin), not by sales volume or alphabetical order.
- **Mistake avoided:** Avoided letting a size-encoded chart (treemap) hide the very sub-categories the business insight is about — a chart can be technically correct (size = sales is a valid encoding) while still failing the business question if the answer ends up invisible. Also avoided a pie chart for 13 sub-categories, which would be far harder to compare than 5+ slices.

### 4. Customer Segment View — Three Side-by-Side Bar Panes
- **Question answered:** How do Consumer, Corporate, and Home Office segments compare on sales, margin, and return rate?
- **Why this chart:** With only 3 segments and 3 metrics, three small bar panes sharing the same segment rows let you compare all three metrics at a glance without forcing them onto a single shared axis (sales is in ₹, margin and return rate are percentages — putting them on one axis would be misleading).
- **Fields used:** Rows = `customer_segment`; Columns = `SUM(sales)`, `Profit Margin`, `Return Rate` (three separate panes via Measure Names/Measure Values); Color = `Measure Names`, giving each metric one consistent, fixed color across all three segments (not a data-driven gradient).
- **Design principle applied:** Used color to distinguish *which metric* a bar belongs to, not to imply good/bad — avoids accidentally suggesting magnitude judgments where none of the three metrics share a scale.
- **Mistake avoided:** Avoided cramming segment × category × region into one chart — that comparison is better made through dashboard filters, not by overloading a single visual. Also avoided putting ₹ sales and % rates on a shared axis, which would distort both.

### 5. Shipping Performance View — Bar Chart (Return Rate by Shipping Delay Bucket)
- **Question answered:** Does slower delivery correlate with more returns?
- **Why this chart:** A bar chart is the right choice for comparing a rate (Return Rate) across a small number of ordered categories (the 4 delay buckets) — simple, precise, and easy to scan left-to-right from fastest to slowest.
- **Fields used:** Columns = `Shipping Delay Bucket` calculated field; Rows = `Return Rate` calculated field.
- **Design principle applied:** Used the bucketed field (fast → very slow) rather than raw `delivery_days`, so the business-relevant grouping is what the viewer compares, not 10 individual day-values.
- **Mistake avoided:** Did not force a correlation narrative that isn't in the data — the bars come out close to flat across buckets (4.3–5.1%), and the chart is left to show that honestly rather than being redesigned to manufacture a trend. *(Note: a separate ship-mode-vs-delivery-time bar chart exists as a supporting sheet in the workbook but isn't placed on the dashboard, to keep this view focused on one clear question.)*

### 6. Discount vs. Profit View — Scatter Plot
- **Question answered:** How does discount level relate to order profit, and where does discounting stop being worthwhile?
- **Why this chart:** A scatter plot is the correct chart for showing the relationship between two continuous measures (discount, profit) at the order level — this is explicitly the right tool for this question per standard visualization practice.
- **Fields used:** Columns = `discount`; Rows = `profit`; Color = `category` (Furniture stands out as the cluster of negative-profit points).
- **Design principle applied:** Added a reference line at profit = 0 so loss-making orders are immediately visible as points below the line, not something the viewer has to infer.
- **Mistake avoided:** Avoided a trend line presented without the underlying point cloud — showing all individual orders avoids hiding the spread/outliers behind a single summary statistic.

### 7. Return Analysis View — Highlight Table
- **Question answered:** Which category/segment/region combinations carry the highest return risk?
- **Why this chart:** A highlight table (matrix) is the right tool for comparing a rate (return rate) across two categorical dimensions at once (e.g., category × segment) — it reads like a heat map but keeps exact values visible.
- **Fields used:** Rows = `category`; Columns = `customer_segment`; Color/Label = `Return Rate` calculated field.
- **Design principle applied:** Used a single sequential color scale (light → dark, or green → red) so the highest-risk cell (Furniture × Home Office) is immediately the most visually prominent cell in the table.
- **Mistake avoided:** Avoided a stacked bar chart for this comparison, which would have made the highest-risk combination harder to isolate than a direct table/heat map does.

### KPI Summary Cards
- **Question answered:** What are the headline numbers leadership should see in the first three seconds?
- **Why this format:** Big-number KPI cards (Total Sales, Total Profit, Overall Margin, Return Rate) are the standard executive-dashboard convention — they don't need a chart, just clear numbers with labels.
- **Design principle applied:** Limited to 3–4 KPIs with clear units (₹) and one decimal point for percentages, avoiding a wall of numbers.
- **Mistake avoided:** Did not duplicate every chart's data in KPI form — only the handful of metrics every leader needs regardless of which filter they apply.