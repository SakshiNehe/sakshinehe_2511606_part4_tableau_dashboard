# Executive Dashboard Story

## Executive Summary
Over 2024–2025, the business processed 4,200 orders worth ₹217.0M in sales and ₹33.3M in profit (15.3% overall margin). Revenue grew 4.3% year-over-year, but profit grew only 2.2% — the gap is explained almost entirely by one factor: heavy discounting on a specific product category. The business is healthy at the portfolio level, but margin is being quietly eroded in a way leadership can act on directly.

## What Is Performing Well
**Technology is the engine of the business.** It generates 71% of total profit (₹28.0M of ₹33.3M) from 70% of sales, carries the highest margin of any category (18.2%), and has the lowest return rate (3.0%). Within it, Phones and Accessories are the standout sub-categories, each running margins above 18%. The South and North regions are the strongest performers, combining high sales volume with healthy margins and below-average return rates. Same Day shipping, while a small share of volume, shows the best return performance of any shipping mode — a signal worth investigating further rather than a coincidence to ignore.

## What Is Underperforming
**Furniture is the drag on profitability.** It accounts for 24% of sales but only 11% of profit, with an overall margin of just 6.9% — roughly a quarter of Technology's margin. Bookcases and Tables are the weakest sub-categories in the entire dataset, and together they account for two-thirds of all loss-making orders company-wide. The East region also underperforms on operational metrics: it has the slowest average delivery time (4.3 days vs. ~3.4 elsewhere) and the highest return rate (4.9%) of any region.

## Risks Visible in the Data
The clearest risk is discount governance. Margin declines steadily and predictably as discount level rises — from 20.6% margin at 0% discount down to a **negative** margin once discounts exceed 30%. Loss-making orders carry an average discount of 27%, roughly double the company average. This is not a one-off; it is a consistent pattern across 288 orders. Left unmanaged, continued discounting at this level in Furniture will keep generating sales volume that does not convert into profit. A secondary risk is Furniture's elevated return rate (7.7%, nearly double Technology's), concentrated in Bookcases and Chairs — returns processing and restocking costs are not visible in this dataset but are a likely additional drag beyond the margin numbers shown.

## Opportunities Visible in the Data
The flip side of the Furniture risk is a clear reallocation opportunity: shifting marketing spend and inventory investment toward Technology sub-categories with proven, scalable margins (Phones, Accessories, Copiers) is a lower-risk growth lever than trying to rescue Furniture's economics. There is also a segment-specific opportunity — Home Office customers are the highest-spending segment and represent room for growth, provided the Furniture return issue affecting that segment specifically (9.1% return rate, the highest cell in the entire segment × category matrix) is addressed first so growth doesn't simply scale the loss.

## Recommended Business Actions
1. Introduce a discount approval threshold (e.g., manager sign-off required above 20%), starting with Furniture.
2. Review pricing and promotional cadence specifically for Bookcases and Tables.
3. Open a logistics review for the East region to close the delivery-time gap with other regions.
4. Protect and reinvest in Technology — particularly Phones and Accessories — as the primary profit growth lever.
5. Investigate the root cause of Furniture returns (quality, sizing/fit expectations, shipping damage) before scaling Home Office-targeted Furniture marketing.

## Limitations of the Dashboard
This dashboard reflects two years of historical order-level data; it does not include cost-of-goods detail beyond what's implied by sales minus profit, marketing spend by channel, or inventory/stock-out information, so some recommendations (e.g., discount caps) should be validated against those systems before being finalized. Return reasons are not captured (only a binary return flag), so the "why" behind Furniture's return rate is inferred, not directly evidenced. Geographic detail is limited to 19 states across 4 regions, which may mask city-level variation.

## Suggested Next Analysis
A deeper dive into discount thresholds by sub-category (rather than category-wide) to find the exact tipping point where margin turns negative, paired with a request to Operations for return-reason codes on Furniture orders, would convert today's "what" findings into a concrete "why" and "how to fix it."
