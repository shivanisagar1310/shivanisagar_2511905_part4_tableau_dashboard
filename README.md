# Connect and Inspect Data

1. Data fields are checked. Each data column header was cross-verified for Tableau's preferred data type. 
2. All data columns were assinged to correct data types as String, Date, Numbers as decimal and whole number 
3. 32 Nulls identified in customer_rating and 24 nulls identified in campaign_channel. These entries were left as it is. 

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


## Tableau Executive Dashboard | 2024-2025

---

## 1. Business Problem Summary

The retail leadership team needed a single executive dashboard to monitor and understand business performance across multiple dimensions simultaneously.
Key questions the business needed to answer were:

- Are sales growing year over year and which months are strongest?
- Which regions and states drive the most revenue?
- Which product categories and sub-categories are profitable and which are not?
- How do different customer segments behave in terms of spending and returns?
- Is discounting helping or hurting profitability?
- Which shipping modes are causing delays and increasing return rates?
- Where are returns concentrated and which combinations of segment and
  product carry the highest return risk?

Without a unified dashboard, leadership was making decisions based on fragmented reports. This dashboard consolidates all of the above into one interactive view that supports data-driven decision making.

---

## 2. Dataset Description

**File:** `dashboard_sales_data.xlsx`
**Sheet:** `dashboard_sales_data`
**Rows:** 4,200 orders
**Period:** January 2024 - December 2025 (2 full years)
**Currency:** USD ($)

### Fields in the Dataset

| Field | Type | Description |
|---|---|---|
| order_id | String | Unique identifier for each order |
| customer_id | String | Unique identifier for each customer |
| order_date | Date | Date the order was placed |
| ship_date | Date | Date the order was shipped |
| customer_segment | String | Consumer, Corporate, or Home Office |
| region | String | North, South, East, or West |
| state | String | Indian state where order was delivered |
| city | String | City where order was delivered |
| category | String | Furniture, Office Supplies, or Technology |
| sub_category | String | 13 sub-categories across 3 categories |
| product_name | String | Name of the product ordered |
| ship_mode | String | First Class, Same Day, Second Class, Standard Class |
| campaign_channel | String | Paid, Social, Organic, Email, Direct (24 nulls) |
| sales | Number | Total sale value of the order in USD |
| quantity | Number | Number of units ordered |
| discount | Number | Discount applied (0 to 1 decimal, e.g. 0.2 = 20%) |
| profit | Number | Profit earned on the order (can be negative) |
| delivery_days | Number | Number of days between order and delivery |
| return_flag | Number | 1 if order was returned, 0 if not |
| customer_rating | Number | Customer satisfaction rating (2.1 to 5.0, 32 nulls) |

### Key Dataset Statistics

| Metric | Value |
|---|---|
| Total Sales | $217,017,651 |
| Total Profit | $33,306,312 |
| Overall Profit Margin | 15.35% |
| Total Returns | 191 orders (4.55%) |
| Average Order Value | $51,671 |
| Date Range | Jan 2024 - Dec 2025 |
| Regions | 4 (North, South, East, West) |
| States | 19 Indian states |
| Categories | 3 (Furniture, Office Supplies, Technology) |
| Sub-Categories | 13 |
| Customer Segments | 3 (Consumer, Corporate, Home Office) |
| Ship Modes | 4 |

---

## 3. Tableau Workbook Description

**File:** `executive_dashboard.twbx`
**Tool:** Tableau Desktop Public Edition
**Type:** Packaged Workbook (.twbx) - includes embedded data source

The workbook contains the following sheets and one executive dashboard:

| Sheet Name | Chart Type | Purpose |
|---|---|---|
| Sales Trend | Line Chart | Month-over-month sales for 2024 vs 2025 |
| Regional Performance | Choropleth Map | State-level sales distribution across India |
| Category Profitability | Grouped Bar Chart | Profit by category and sub-category |
| Customer Segment | Treemap | Sales by customer segment and sub-category |
| Shipping Performance | Stacked Bar Chart | Average delivery days by ship mode and delay bucket |
| Discount Vs Profit | Scatter Plot | Relationship between discount and profit by category |
| Return Rates | Treemap | Return rates by sub-category and customer segment |
| Sales (KPI) | Text/Number | Total Sales KPI card |
| Profit Margin (KPI) | Text/Number | Overall Profit Margin KPI card |
| Return Rate (KPI) | Text/Number | Overall Return Rate KPI card |
| Average Order Value (KPI) | Text/Number | Average Order Value KPI card |
| Dashboard 1 | Executive Dashboard | All views combined into one interactive dashboard |

---

## 4. Calculated Fields Created

All calculated fields were created via Analysis → Create Calculated Field in Tableau.

### Required Calculated Fields

| Field Name | Formula | Purpose |
|---|---|---|
| Profit Margin | `SUM([Profit]) / SUM([Sales])` | Percentage of revenue retained as profit |
| Cost | `SUM([Sales]) - SUM([Profit])` | Derived cost since no cost column exists |
| Average Order Value | `SUM([Sales]) / COUNTD([Order Id])` | Average revenue per unique order |
| Return Rate | `SUM([Return Flag]) / COUNT([Order Id])` | Proportion of orders returned |
| Shipping Delay Bucket | IF/THEN on Delivery Days | Groups delivery days into readable categories |

**Shipping Delay Bucket Formula:**
```
IF [Delivery Days] = 0 THEN "Same Day"
ELSEIF [Delivery Days] <= 2 THEN "Fast (1-2 days)"
ELSEIF [Delivery Days] <= 4 THEN "Standard (3-4 days)"
ELSEIF [Delivery Days] <= 6 THEN "Slow (5-6 days)"
ELSE "Very Slow (7+ days)"
END
```

### Additional Calculated Fields

| Field Name | Formula | Purpose |
|---|---|---|
| Discount Band | IF/THEN on Discount | Groups discount decimals into business labels |
| Profit Flag | `IF [Profit] < 0 THEN "Loss" ELSE "Profit" END` | Tags each order as profit or loss |
| Revenue Per Unit | `SUM([Sales]) / SUM([Quantity])` | Average selling price per unit |
| Year | `YEAR([Order Date])` | Extracts year for YoY comparison |
| Month-Year | `DATE(DATETRUNC('month', [Order Date]))` | Groups dates to month level for trend chart |
| Quarter | `"Q" + STR(DATEPART('quarter', [Order Date]))` | Groups data by business quarter |
| Rating Band | IF/THEN on Customer Rating | Groups ratings into Excellent/Good/Average/Poor |
| High Value Order | `IF [Sales] > 100000 THEN "High Value" ELSE "Standard" END` | Flags premium orders |
| Channel Group | `IF ISNULL([Campaign Channel]) THEN "Unknown" ELSE [Campaign Channel] END` | Handles 24 null campaign values |

**Discount Band Formula:**
```
IF [Discount] = 0 THEN "No Discount"
ELSEIF [Discount] <= 0.1 THEN "Low (1-10%)"
ELSEIF [Discount] <= 0.2 THEN "Medium (11-20%)"
ELSEIF [Discount] <= 0.3 THEN "High (21-30%)"
ELSE "Very High (30%+)"
END
```

---

## 5. Dashboard Components

**Dashboard Name:** Retail Sales Performance Dashboard | 2024-2025

KPI Cards (4):

Total Sales - $217,017,651
Profit Margin - 15.35%
Return Rate - 4.55%
Average Order Value - $51,671

Charts (7):

Sales Trend - Line chart showing month by month sales for 2024 and 2025 as two separate colored lines for year over year comparison
Regional Performance - Choropleth map of India showing state level sales with darker green indicating higher sales
Category Profitability - Grouped bar chart showing profit for all 13 sub categories grouped under Furniture, Office Supplies, and Technology
Customer Segment View - Treemap showing sales split by Consumer, Corporate, and Home Office segments with sub categories inside each segment block
Shipping Performance - Stacked bar chart showing average delivery days for each ship mode broken down by delay bucket (Fast, Standard, Slow, Very Slow)
Discount Vs Profit - Scatter plot with three dots representing Furniture, Office Supplies, and Technology showing the relationship between total discount and total profit with a downward trend line
Return Rates - Treemap showing return rates for each sub category within each customer segment with box size representing return rate

### Layout Structure

```
┌──────────────────────────────────────────────────────────────────┐
│          Retail Sales Performance Dashboard | 2024-2025           │
├────────────┬─────────────┬──────────────┬────────────────────────┤
│ Total Sales│Profit Margin│ Return Rate  │  Average Order Value   │
│  $217M     │   15.3%     │   4.55%      │      $51,671           │
├────────────┴─────────────┴──────────────┴────────────────────────┤
│  Customer Segment Treemap    │  Regional Map   │  Sales Trend     │
│  (Sales by Segment +         │  (State-level   │  (2024 vs 2025   │
│   Sub-Category)              │   choropleth)   │   line chart)    │
├──────────────────────────────┴─────────────────┤                  │
│  Category Profitability Bar  │ Shipping Perf.  │                  │
│  (Profit by Category +       │ (Avg Delivery   │                  │
│   Sub-Category)              │  Days by Mode)  │                  │
├──────────────────────────────┴─────────────────┤                  │
│         Return Rates Treemap (full width)       │                  │
│   (Return Rate by Sub-Category + Segment)       │                  │
└─────────────────────────────────────────────────┴──────────────────┘
```

### KPI Cards (4 total)

| KPI Card | Value | What It Shows |
|---|---|---|
| Total Sales | $217,017,651 | Overall revenue for Jan 2024 - Dec 2025 |
| Profit Margin | 15.35% | Percentage of revenue retained as profit |
| Return Rate | 4.55% | Percentage of orders returned (191 of 4,200) |
| Average Order Value | $51,671 | Average revenue per unique order |

---

## 6. Filters and Interactions Used

The dashboard has four interactive filters and one action filter.
All filters are set to apply to all worksheets using the same data source.

---

### Filter 1 - Regional Map (Action Filter - Click Interaction)

**Type:** Dashboard Action Filter
**Source:** Regional Performance (choropleth map)
**Trigger:** Click on any state on the map
**Target:** All other sheets on the dashboard

**What happens when you use it:**
When you click on a state on the India map, every other chart on the dashboard instantly filters to show data only for that selected state.

- The **Sales Trend** line chart updates to show only that state's monthly sales pattern for 2024 and 2025
- The **Category Profitability** bar chart updates to show which sub-categories are most profitable in that state
- The **Customer Segment** treemap updates to show which segments and sub-categories drive sales in that state
- The **Shipping Performance** chart updates to show the average delivery days and delay distribution for orders shipped to that state
- The **Return Rates** treemap updates to show which sub-categories and segments have the highest return rates in that state
- The **KPI cards** (Total Sales, Profit Margin, Return Rate, AOV) all update to reflect that state's numbers

To clear the filter and return to the full national view, click the selected state again or click on an empty area of the map.

**Business use case:** Leadership can click on Rajasthan to immediately understand why it is the top state - which categories, segments, and
products drive its $20.8M in sales - and compare that to a weaker state like Odisha ($7.7M) to identify gaps.

---

### Filter 2 - Category Filter (Quick Filter)

**Type:** Quick Filter (dropdown or multi-select)
**Field:** Category
**Applied to:** All worksheets

**What happens when you use it:**
When you select one or more categories (Furniture, Office Supplies, Technology) from the filter, the entire dashboard updates to show only orders belonging to that category.

- Selecting **Technology only**: The Category Profitability chart shows only Machines, Phones, Accessories, and Copiers bars.
  The Customer Segment treemap shows only Technology sub-category boxes. The Return Rates treemap shows only Technology sub-category return rates. The KPI cards update - Profit Margin jumps to 18.2% reflecting Technology's superior margin.

- Selecting **Furniture only**: The dashboard immediately reveals Furniture's weak margin (6.89%). The Category Profitability chart  shows Chairs and Furnishings as the top sub-categories.
  The Return Rates treemap highlights the high return rates in Chairs and Bookcases across segments.

- Selecting **Office Supplies only**: The dashboard shows all five Office Supplies sub-categories with their thin margins.
  The KPI cards show a profit margin of ~14.85%.

**Business use case:** Category managers can isolate their specific category across all charts simultaneously to get a complete picture of their category's health - sales trend, regional spread, segment behavior, shipping, and returns - in one filtered view.

---

### Filter 3 - Customer Segment Filter (Quick Filter)

**Type:** Quick Filter (multi-select)
**Field:** Customer Segment
**Applied to:** All worksheets

**What happens when you use it:**
When you select a customer segment (Consumer, Corporate, or Home Office),
the entire dashboard filters to show only that segment's orders.

- Selecting **Home Office**: The KPI cards show Home Office's total sales, profit margin, and most critically its return rate of 5.67% - immediately visible as higher than the   overall 4.55%. The Return Rates treemap shows Home Office-Chairs at 13.73% as the most prominent box. The Shipping Performance chart shows the delivery distribution for Home Office orders.

- Selecting **Consumer**: Shows Consumer's lower return rate (3.91%) across all return views. The Category Profitability chart shows Consumer buying patterns by sub-category.

- Selecting **Corporate**: Shows Corporate's stable metrics - 15.18% margin and 4.00% return rate - and which sub-categories   Corporate customers buy most.

**Business use case:** Segment managers can assess the complete health of their customer segment across all performance dimensions with a single click - understanding not just revenue but also which products drive returns and which ship modes their customers prefer.

---

### Filter 4 - Shipping Performance Filter (Quick Filter)

**Type:** Quick Filter (multi-select)
**Field:** Ship Mode
**Applied to:** All worksheets

**What happens when you use it:**
When you select a ship mode (First Class, Same Day, Second Class, Standard Class), the dashboard filters all charts to show only orders that used that shipping method.

- Selecting **Same Day**: The dashboard shows the 241 Same Day orders. The Return Rates treemap reflects Same Day's 2.49% return rate - the lowest of all ship modes. The Sales Trend shows whether Same   Day orders follow the same monthly pattern as the overall business.   The Customer Segment treemap shows which segment uses Same Day most.

- Selecting **Standard Class**: Immediately shows the scale of Standard Class dependency - 2,435 orders (58% of all orders). The Return Rates treemap shows Standard Class return patterns. Category Profitability shows which categories are being shipped via Standard Class most.

- Selecting **First Class**: Reveals First Class's surprisingly high return rate of 5.08% - higher than Standard Class (4.60%) and Second Class (4.59%) despite being the second fastest mode. The Return Rates treemap filtered to First Class shows which sub-categories and segments are driving those unexpected returns.

**Business use case:** Logistics and operations teams can assess the business impact of each shipping mode - not just delivery speed but how each mode affects profitability, customer segments, and return rates - to make data-driven decisions about shipping mix.

---

### Summary of All Filters

| Filter | Type | Field | Effect |
|---|---|---|---|
| Regional Map Click | Action Filter | State | Filters all charts to selected state |
| Category | Quick Filter | Category | Filters all charts to selected category/categories |
| Customer Segment | Quick Filter | Customer Segment | Filters all charts to selected segment/segments |
| Ship Mode | Quick Filter | Ship Mode | Filters all charts to selected shipping mode/modes |

---

## 7. Key Business Insights

1. **Technology drives 84.2% of profit** ($28M of $33.3M total) - a concentration risk that needs diversification

2. **August 2024 was the worst month** at $7.4M; August 2025 recovered to $10.9M - 2025 H2 significantly outperformed 2024 H2

3. **South region leads** with $64.7M in sales across five strong states; East region ($48.9M) is the most underperforming geography

4. **Rajasthan alone** accounts for 9.6% of total company revenue ($20.8M) - a geographic concentration risk

5. **Very High discount orders (30%+)** are loss-making: 64 orders produced a net loss of $102,494 at -4.95% margin

6. **No Discount orders achieve 20.56% margin** versus 8.05% for High Discount orders - the business has strong pricing power it is not using

7. **Standard Class handles 57.98% of orders** at 4.71 avg delivery days; Same Day has the lowest return rate at 2.49%

8. **Home Office + Chairs** has the highest return rate at 13.73% - nearly 3× the overall business return rate of 4.55%

9. **Furniture has a 6.89% margin** on $51.6M in sales - dangerously thin and insufficient to buffer any increase in costs or returns

10. **Office Supplies receives the most total discounting** yet produces the least profit ($1.7M) - discounting is not driving volume in this
    category

---

## 8. Dashboard Story Summary

The dashboard tells the story of a growing but unevenly structured retail business. Total sales grew from $106.2M in 2024 to $110.8M in 2025 (+4.3%), and overall profit margin held at 15.35%. On the surface, performance is healthy.

Beneath the surface, three structural issues demand leadership attention:

**First**, the business generates 84.2% of its profit from Technology alone. Furniture and Office Supplies - despite $63M in combined sales - contribute only 15.8% of profit. This concentration means a Technology disruption would be catastrophic.

**Second**, the business is destroying value through excessive discounting. The Discount vs Profit scatter plot shows Office Supplies as the most discounted category yet the least profitable. The discount band analysis proves that orders with 30%+ discounts generate a net loss. Meanwhile, no-discount orders earn 20.56% margin - proving discounting is a habit, not a necessity.

**Third**, returns are concentrated in predictable, fixable places.Home Office customers returning Chairs at 13.73% is not random - it points to a product information or quality issue that can be addressed.

The opportunity is significant: pricing discipline alone - capping discounts at 20% - could meaningfully improve margins without acquiring a single new customer. Combining that with East region expansion and a Furniture margin improvement initiative would reduce concentration risks while driving sustainable growth into 2026.

*Full story available in: `outputs/dashboard_story.md`*

---

## 9. Assumptions and Limitations

### Assumptions Made
- `Cost` is calculated as Sales minus Profit. No actual cost breakdown (product cost, shipping cost, overhead) is available in the dataset.
- `return_flag = 1` is treated as a confirmed return. No reason for   return is captured in the data.
- `discount` values are row-level order discounts (0 to 1 scale). Total Discount in the scatter plot is SUM of these values per category,  not a percentage applied to revenue.
- 24 null values in `campaign_channel` are grouped as "Unknown" in the  Channel Group calculated field.
- 32 null values in `customer_rating` are excluded from rating analysis.
- Geographic roles were assigned manually: State → State/Province,  City → City. Region was left without a geographic role as it represents custom business regions (North/South/East/West), not standard geographies.

### Limitations
- No return reason codes - cannot determine root cause of high return rates
- No actual marketing spend data - campaign ROI cannot be calculated
- No customer history - lifetime value and repeat purchase analysis
  not possible
- Two years of data limits long-term trend and seasonality analysis
- Profit figures do not account for return processing and logistics costs
- No competitor or market benchmark data for context

---

## 10. Screenshots Included

All screenshots are saved in the `screenshots/` folder.

| File Name | Sheet Shown | What It Captures |
|---|---|---|
| `full_dashboard.png` | Dashboard 1 | Complete executive dashboard with all 7 charts, 4 KPI cards, and all filters visible |
| `sales_trend_view.png` | Sales Trend | Line chart showing month-by-month sales for 2024 (blue) and 2025 (orange) with data labels |
| `regional_performance_view.png` | Regional Performance | Choropleth map of India showing state-level sales with color intensity and labels |
| `category_profitability_view.png` | Category Profitability | Grouped bar chart showing profit by category and all 13 sub-categories |
| `filter_interaction_view.png` | Dashboard 1 (filtered) | Dashboard with a filter active - shows how all charts respond when a region or category is selected |


