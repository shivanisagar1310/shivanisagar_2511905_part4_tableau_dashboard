### Buisness Insights

## Explanation for Calculated Fields 
Required 5 Fields
1. Profit Margin - SUM([Profit]) / SUM([Sales])
This tells what percentage of revenue is actual profit for the company.  It answers how efficiently is the organization converting revenue into profit? A region or category with high sales but low margin is a warning sign.

2. Cost - SUM([Sales]) - SUM([Profit])
The given dataset doesn't have a cost column directly, so we are deriving it. Cost = what was spent to deliver the product (manufacturing + shipping + overhead). It answers how much did it cost the organization to generate this revenue?

3. Average Order Value (AOV) - SUM([Sales]) / COUNTD([Order Id])
This is the average rupee value per order. COUNTD means Count Distinct - it counts unique order IDs so the same order isn't counted twice. It answers how much does a typical customer spend per order? Corporate segment usually has higher AOV than Consumer.

4. Return Rate - SUM([Return Flag]) / COUNT([Order Id])
Since return_flag is 0 or 1, summing it gives total returned orders. Dividing by total orders gives the percentage. It answers what proportion of orders are being returned?" A high return rate in a specific category or region is a red flag.

5. Shipping Delay Bucket - IF/THEN formula
Converts the raw number (0-9 days) into a readable label. Raw numbers are hard to filter and color-code in Tableau. Buckets lets to use them as categories on charts and filters. It answers how fast or slow is our shipping?

Additional Fields
6. Discount Band - IF/THEN on [Discount]
Discount is stored as a decimal (0.2 = 20%). This groups it into No Discount / Low / Medium / High / Very High. Without this, the scatter plot just shows scattered decimal values. With this, we can color-code bars and immediately see orders with Very High discount - are they profitable? Spoiler: they usually aren't.

7. Profit Flag - IF [Profit] < 0 THEN "Loss" ELSE "Profit" END
The simplest but most powerful field. Tags every single order as either making money or losing money. Use this as a color on any chart to immediately highlight loss-making orders in red. It answers which products, regions, or segments are actually losing us money?

8. Revenue per Unit - SUM([Sales]) / SUM([Quantity])
This is the effective selling price per unit. Different from AOV - AOV is per order, this is per item. It answers what is the average price the company is actually selling at after discounts? If this drops over time, discounting is eroding the pricing power.

9. Rating Band - IF/THEN on [Customer Rating]
Groups the 2.1-5.0 rating into Excellent / Good / Average / Poor buckets. Raw ratings are hard to summarize on a chart. Bands let to show what % of orders got Poor ratings? and cross it with shipping delay or return flag to find the root cause of dissatisfaction.

10. High Value Order - IF [Sales] > 100000 THEN "High Value" ELSE "Standard" END
Flags orders above 100 million as premium. Use this to filter and analyze the most important orders separately. It answers does the high value orders have better or worse profit margins and return rates? - critical insight for account management.


## Task 4
1. How are sales changing over time? 
2024  peaks in February and September. In 2025 sales starts lower in January (₹8.5M) but is more stable throughout the year. Both years show a dip in April-May period
2025 generally outperforms 2024 in the second half of the year
Sales are growing in 2025 vs 2024, particularly in the second half. August 2024 was the worst performing month. February is consistently a strong month.

2. Which region performs best?
Rajasthan is the best performing state in the given years. Southern region shows good performance along with few Eastern and North western States. 

3. Which categories drive profit or losses? 
Technology is the clear profit leader with Accessories ($7.3M), Phones ($7.1M), Copiers ($6.4M) are the top three bars. 
Furniture market shows moderate profit, while office supplies market has the lowest profit sub-categories. 
Business answer: Technology drives the most profit. Office supplies is the weakest category. Office Supplies sub-categories has to be viewed for pricing

4. How does discount relate to profit?
No Discount orders have the highest profit margin (~0.53 combined across categories). Low discount also performs well. 
Very High discount (30%+) shows negative profit margin, the blue bar goes below zero. Office Supplies has highest discount but lowest profit. Furniture shows moderate profit despite significant discounting
Trend line slopes downward confirming higher discount = lower profit

5. Which segment has higher return risk?
Consumer segment Chairs has the highest return rate at 0.1373 (13.7%), along with furnishing at 0.0909
Corporate segment - Bookcases at 0.0875, Furnishings at 0.0762
Home Office segment - Bookcases at 0.0989, Furnishings at 0.0787
Across all segments, Furniture sub-categories (Chairs, Bookcases, Furnishings) dominate the high-return boxes
Business answer: Consumer segment carries the highest return risk, particularly for Chairs. Furniture as a category has return problems across all three segments. Home Office shows relatively lower return rates overall.

6. Which shipping mode causes delay?
Standard Class has longest bar, with 7.254 being the Very Slow (7+ days) portion
Second Class also long, 7.000 in the Very Slow bucket
First Class much shorter, avg around 10 days total, mostly Fast and Standard buckets
Same Day shortest bar, avg ~4.3 days total, only Fast and Standard buckets
Business answer: Standard Class and Second Class are causing the most delays with a significant portion of orders falling into the Very Slow (7+ days) bucket. First Class and Same Day perform as expected. If the business wants to improve customer satisfaction, it should either shift volume to First Class or set better delivery expectations for Standard Class customers.

## Retail Sales Performance Dashboard | 2024–2025

---

## Insight 1: Sales Trend - 2025 Second Half Outperforms 2024 Significantly

### Observation
The Sales Trend line chart shows two clearly different patterns between
2024 (blue line) and 2025 (orange line). While 2024 starts strong and
collapses in the second half, 2025 shows the opposite - a stronger
and more consistent second half performance.

### Data Evidence
- **August 2024**: $6,303,794 - the single worst month across both years
- **August 2025**: $10,861,499 - one of the best months in both years
- **February 2024**: $10,485,002 - 2024 peak month
- **September 2024**: $10,485,601 - strong recovery after August 2024 collapse
- **Total 2024 Sales**: $106,241,026
- **Total 2025 Sales**: $110,776,626
- Year-over-year growth of approximately $4.5M (+4.3%) from 2024 to 2025
- 2025 shows notably stronger July ($10,661,968) and August ($10,861,499)
  compared to 2024's July ($7,426,785) and August ($6,303,794)

### Business Interpretation
The dramatic August 2024 dip ($6.3M) suggests either a supply disruption, a seasonal slowdown, or an operational issue that was resolved by 2025.
The 2025 business has better month-to-month stability in H2, which is a positive sign for demand consistency and operational maturity.

### Recommended Action
Investigate what caused the August 2024 dip specifically - was it inventory shortage, demand seasonality, or a one-time operational issue?
If seasonal, plan inventory and marketing campaigns proactively for July-August 2026 to prevent a repeat. Also identify what drove the strong July-August 2025 performance and replicate those conditions.

---

## Insight 2: Regional Performance - South Region Leads but Rajasthan is the #1 State

### Observation
The regional choropleth map shows Rajasthan as the darkest (highest sales) state on the map. However at the business region level, South region leads overall in total sales despite not having the single highest state.

### Data Evidence
- **South Region**: $64,693,706 - highest region (29.8% of total sales)
- **North Region**: $54,555,800 - second highest
- **Top 5 States by Sales**:
  1. Rajasthan: $20,836,623 - single highest state (North region)
  2. Telangana: $14,922,829 (South region)
  3. Tamil Nadu: $12,866,942 (South region)
  4. Karnataka: $12,537,577 (South region)
  5. Kerala: $12,464,888 (South region)
- South region's strength comes from multiple high-performing states (Telangana, Tamil Nadu, Karnataka, Kerala, Andhra Pradesh)
- Rajasthan alone accounts for 9.6% of total company revenue

### Business Interpretation
Rajasthan is an outlier - a single state driving $20.8M in the North region almost single-handedly. South region's lead is built on a broader base of multiple strong states, making it more resilient. East region despite covering a large geography (West Bengal, Bihar, Assam, Odisha) is the weakest performer, suggesting untapped market potential.

### Recommended Action
1. Investigate why Rajasthan alone outperforms all other individual states - is it one large corporate account, a distribution hub, or genuine consumer demand? This concentration in one state is a risk.
2. Develop a targeted growth strategy for East region, starting with West Bengal ($11,665,945) and Bihar ($10,523,408) which show promise.
3. Replicate South region's multi-state penetration model in other regions.

---

## Insight 3: Category Profitability - Technology Dominates While Office Supplies Underperforms

### Observation
The Category Profitability bar chart shows a dramatic gap between Technology sub-categories and all other categories. All four Technology sub-categories produce profits in the $6.4M-$7.3M range while the best Furniture sub-category are around the range of $1M.

### Data Evidence
**Technology - Total Profit: $28,043,309 | Margin: 18.22%**
- Copiers: $7,310,055 - highest single sub-category profit
- Accessories: $7,186,862 - second highest
- Phones: $7,097,290 - third highest
- Machines: $6,449,101 - fourth highest

**Furniture - Total Profit: $3,557,835 | Margin: 6.89%**
- Chairs: $1,058,574
- Furnishings: $1,055,994
- Tables: $731,533
- Bookcases: $711,733

**Office Supplies - Total Profit: $1,705,167 | Margin: 14.85%**
- Labels: $368,127
- Art: $350,434
- Storage: $342,231
- Binders: $325,668
- Paper: $318,706 - lowest single sub-category profit

### Business Interpretation
Technology generates 84.2% of total profit ($28M out of $33.3M total) despite being just one of three categories. Office Supplies has 5 sub-categories but collectively generates only $1.7M profit - less than a single Technology sub-category. Bookcases and Tables in Furniture are the weakest performers: Bookcases earns $711,733 on $12,468,764 in sales (5.7% margin) and Tables earns $731,533 on $12,895,344 in sales (5.7% margin) - dangerously thin margins.

### Recommended Action
1. Increase Technology product range and stock depth - especially Copiers and Accessories which lead profit contribution.
2. Review pricing strategy for Bookcases and Tables - both sit at 5.7% margin which leaves no buffer for discounts or cost increases.
3. Consider whether all 5 Office Supplies sub-categories are worth the catalog complexity given their combined profit ($1.7M) is less than Machines alone ($6.4M) in Technology.

---

## Insight 4: Customer Segment - Home Office Has Highest Margin but Highest Return Risk

### Observation
The Customer Segment treemap shows all three segments (Consumer, Corporate, Home Office) have broadly similar sales volumes. However the data reveals important differences in profitability and return behavior between segments.

### Data Evidence
| Segment | Total Sales | Total Profit | Profit Margin | Orders | Returns | Return Rate |
|---|---|---|---|---|---|---|
| Consumer | $71,886,173 | $11,030,581 | 15.34% | 1,355 | 53 | 3.91% |
| Corporate | $70,630,732 | $10,720,684 | 15.18% | 1,399 | 56 | 4.00% |
| Home Office | $74,500,746 | $11,555,047 | 15.51% | 1,446 | 82 | 5.67% |

- Home Office has the highest sales ($74.5M), highest profit ($11.5M),  and highest margin (15.51%)
- Home Office also has the highest return rate at 5.67% - nearly 45%  higher than Consumer segment's 3.91%
- Home Office generated 82 returns out of 1,446 orders
- Consumer segment has the lowest return rate at 3.91% (53 out of 1,355)
- All three segments have very close profit margins (15.18%–15.51%)

### Business Interpretation
Home Office buyers are the most valuable segment by revenue and margin but they are also the most likely to return products. This suggests Home Office buyers may be making poorly considered purchases - possiblybuying products that do not fit their workspace needs. Their higher willingness to pay (margin 15.51%) is partially offset by the return cost and logistics burden of 82 returned orders.

### Recommended Action
1. For Home Office segment: implement better product fit tools online  (size guides, compatibility checkers) to reduce returns at purchase.
2. For Consumer segment: study what drives their low return rate (3.91%) and apply those learnings - better product descriptions, accurate
   imagery, and clear specifications.
3. Corporate segment: at 4.00% return rate and 15.18% margin, it is the most stable segment - offer loyalty programs to grow this base.

---

## Insight 5: Discount Impact - Very High Discounts Destroy Profit and Office Supplies is Over-Discounted

### Observation
The Discount vs Profit scatter plot shows a clear downward trend line across the three category dots. Office Supplies sits at the far right
(highest total discount $220.75) with the lowest profit ($1,705,167). The trend line slope is steep and negative confirming the relationship.

### Data Evidence
**By Category - Total Discount vs Total Profit:**
| Category | Total Discount | Total Profit | Profit Margin |
|---|---|---|---|
| Technology | $170.05 | $28,043,309 | 18.22% |
| Furniture | $186.00 | $3,557,835 | 6.89% |
| Office Supplies | $220.75 | $1,705,167 | 14.85% |

**By Discount Band - Profit Margin Impact:**
| Discount Band | Orders | Total Profit | Profit Margin |
|---|---|---|---|
| No Discount | 1,024 | $13,519,757 | 20.56% |
| Low (1–10%) | 979 | $9,800,245 | 17.01% |
| Medium (11–20%) | 1,047 | $6,634,009 | 13.63% |
| High (21–30%) | 1,086 | $3,454,794 | 8.05% |
| Very High (30%+) | 64 | **-$102,494** | **-4.95%** |

### Business Interpretation
Every incremental discount band reduces profit margin significantly.The most alarming finding is that Very High discount orders (30%+) are collectively loss-making - 64 orders generated a net loss of $102,494.No Discount orders achieve a 20.56% margin versus only 8.05% for High discount orders - a 12.5 percentage point difference. Office Supplies receives the highest total discount across the business yet generates the least total profit, confirming that discounting in this category is not driving meaningful volume growth to justify the margin sacrifice.

### Recommended Action
1. Immediately cap all discounts at 30% maximum - orders above this threshold are provably loss-making ($102,494 lost across 64 orders).
2. Review all 64 Very High discount orders - identify which products, customers, and sales representatives are associated with them.
3. For Office Supplies: reduce discount authority and test whether removing discounts materially impacts volume.
4. Reward no-discount and low-discount sales performance in sales team incentive structures - no-discount orders earn 20.56% margin vs 8.05% for high-discount orders.

---

## Insight 6: Shipping Performance - Standard Class Carries 58% of Orders but Has the Longest Delays

### Observation
The Shipping Performance stacked bar chart shows Standard Class and Second Class have significantly longer average delivery times than First Class and Same Day. Standard Class shows the largest green (Very Slow 7+ days) segment across all four ship modes.

### Data Evidence
| Ship Mode | Avg Delivery Days | Orders | % of Orders | Returns | Return Rate |
|---|---|---|---|---|---|
| Same Day | 0.40 days | 241 | 5.74% | 6 | 2.49% |
| First Class | 1.77 days | 630 | 15.00% | 32 | 5.08% |
| Second Class | 2.68 days | 894 | 21.29% | 41 | 4.59% |
| Standard Class | 4.71 days | 2,435 | 57.98% | 112 | 4.60% |

- Standard Class handles 2,435 orders - 57.98% of all shipments
- Same Day has the lowest return rate at 2.49% (6 returns from 241 orders)
- First Class has the highest return rate at 5.08% (32 returns from 630 orders) despite being the second fastest mode
- Standard Class and Second Class have nearly identical return rates (4.60% vs 4.59%) despite a 2-day average delivery difference

### Business Interpretation
The business is heavily dependent on Standard Class (57.98% of orders) which has the slowest average delivery of 4.71 days. Same Day shippinghas the lowest return rate (2.49%), suggesting faster delivery reduces returns - customers who receive products quickly are less likely to change their minds. First Class having the highest return rate (5.08%) despite fast delivery is counterintuitive and warrants investigation into whether specific product categories or customer segments are driving First Class returns.

### Recommended Action
1. Analyze whether shifting 10–15% of Standard Class orders to Second Class would improve customer satisfaction while remaining cost-effective.
2. Investigate why First Class has a higher return rate (5.08%) than Same Day (2.49%) and Second Class (4.59%) - identify which product category or customer segment is driving First Class returns specifically.
3. Set a target to reduce Standard Class average delivery from 4.71 days to under 4 days through logistics and fulfillment optimization.

---

## Insight 7: Return Pattern - Home Office Chairs Has the Highest Return Rate in the Business

### Observation
The Return Rates treemap shows Furniture sub-categories dominate the largest boxes across all three customer segments. The single highest return  rate combination in the entire business is Home Office - Chairsat 13.73%, meaning nearly 1 in 7 Chair orders from Home Office customers is returned.

### Data Evidence
**Top 10 Highest Return Rate Combinations:**
| Sub-Category | Segment | Orders | Returns | Return Rate |
|---|---|---|---|---|
| Chairs | Home Office | 102 | 14 | **13.73%** |
| Bookcases | Consumer | 91 | 9 | 9.89% |
| Furnishings | Home Office | 88 | 8 | 9.09% |
| Bookcases | Corporate | 80 | 7 | 8.75% |
| Furnishings | Consumer | 89 | 7 | 7.87% |
| Furnishings | Corporate | 105 | 8 | 7.62% |
| Storage | Home Office | 113 | 8 | 7.08% |
| Bookcases | Home Office | 114 | 8 | 7.02% |
| Tables | Home Office | 101 | 7 | 6.93% |
| Labels | Home Office | 108 | 7 | 6.48% |

- Furniture sub-categories (Chairs, Bookcases, Furnishings, Tables) occupy 7 of the top 10 highest return rate positions
- Home Office segment appears in 6 of the top 10 combinations
- Overall business return rate is 4.55% (191 returns out of 4,200 orders)
- Chairs - Home Office return rate of 13.73% is 3× the overall average

### Business Interpretation
Furniture products being returned at high rates by Home Office customers strongly suggests a product-market fit problem. Home Office buyers purchasing Chairs at a 13.73% return rate likely indicates size mismatch, comfort dissatisfaction, or assembly difficulties in a home workspace setting. The fact that Chairs is the worst performer across all segmentspoints to either product quality issues or inaccurate product descriptions setting wrong expectations.

### Recommended Action
1. Audit all Chair product listings - ensure dimensions, weight capacity, assembly instructions, and ergonomic specifications are clearly stated.
2. Add customer reviews and real-use photos to Furniture listings to help Home Office buyers make better purchase decisions.
3. Investigate whether returns cluster around specific Chair products or are spread across the sub-category - a few problematic SKUs may
   be driving the entire 13.73% return rate.
4. Consider an extended return window or "try before you buy" option specifically for Chairs and Bookcases to proactively manage return
   logistics and costs.

---

## Insight 8: Business Risk and Opportunity - Heavy Concentration in Technology and Rajasthan

### Observation
Combining findings from the profitability, regional, and category views
reveals significant concentration risk - the business is heavily
dependent on Technology products and the state of Rajasthan for a
disproportionate share of its profit and revenue respectively.

### Data Evidence
**Profit Concentration in Technology:**
- Technology profit: $28,043,309 = **84.2% of total profit** ($33,306,313)
- Furniture + Office Supplies combined profit: $5,263,002 = only 15.8%
- A 20% decline in Technology profit = loss of $5,608,662 (16.8% of
  total profit wiped out from one category declining moderately)

**Revenue Concentration in Rajasthan:**
- Rajasthan: $20,836,623 = **9.6% of total revenue** from one state
- Second highest state (Telangana): $14,922,829 - $5.9M behind Rajasthan
- East region total ($48,859,164) barely exceeds Rajasthan alone ($20,836,623) × 2 - four states generating what two Rajasthans would

**Positive Opportunities Identified:**
- No Discount orders: 20.56% margin vs Very High discount: -4.95% margin
  - a 25.5 percentage point spread showing strong pricing power exists
- Same Day shipping return rate: 2.49% - lowest of all modes, showing customer experience and returns improve significantly with speed
- Home Office segment: $74,500,746 in sales with 15.51% margin - the largest and most profitable segment worth further investment

### Business Interpretation
The business faces two structural risks: over-reliance on Technology for 84.2% of profit and over-reliance on Rajasthan for 9.6% of revenue.
A single supply chain disruption in Technology or a competitive intensification in Rajasthan could materially damage performance.
On the positive side, the 20.56% margin achieved on No Discount orders proves the business has genuine pricing power and does not need to discount to compete - discounting is happening out of habit or sales pressure rather than market necessity.

### Recommended Action
1. **Diversification**: Invest in growing Furniture margins through   better supplier negotiations and premium product lines to reduce Technology profit dependency below 70%.
2. **Geographic expansion**: Prioritize East region (West Bengal $11,665,945; Bihar $10,523,408; Assam $10,234,334; Odisha $7,712,581) with dedicated sales resources to reduce Rajasthan concentration risk.
3. **Pricing discipline**: Implement a strict discount approval process requiring manager sign-off for any discount above 20%, and ban all discounts above 30% given the proven -4.95% loss-making impact.
4. **Home Office investment**: Grow the Home Office segment with curated premium product selections and white-glove delivery to leverage their $74.5M revenue base and 15.51% margin - while reducing the 5.67% return rate through better product information.
5. **Same Day expansion**: Given Same Day's 2.49% return rate versus the overall 4.55%, explore expanding Same Day delivery availability to more cities - faster delivery demonstrably reduces returns and improves customer satisfaction.

---

## Summary of Key Verified Metrics

| Metric | Verified Value |
|---|---|
| Total Sales | $217,017,652 |
| Total Profit | $33,306,313 |
| Overall Profit Margin | 15.35% |
| Overall Return Rate | 4.55% (191 out of 4,200 orders) |
| Average Order Value | $51,671 |
| Best Performing Region | South ($64,693,706) |
| Best Performing State | Rajasthan ($20,836,623 - 9.6% of total) |
| Best Performing Category | Technology ($28,043,309 profit - 84.2% of total) |
| Worst Return Combination | Home Office + Chairs (13.73% - 14 of 102 orders) |
| Loss-Making Discount Band | Very High 30%+ (-4.95% margin, -$102,494 total loss) |
| Largest Ship Mode | Standard Class (2,435 orders - 57.98% of all orders) |
| Best Return Rate Ship Mode | Same Day (2.49% - 6 returns from 241 orders) |
| 2024 Total Sales | $106,241,032 |
| 2025 Total Sales | $110,776,620 |
| YoY Sales Growth | +$4,535,588 (+4.3%) |
