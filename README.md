# SWYNEX Interactive Dashboard

**SWYNEX Technologies Internship | Task 3: Interactive Dashboard**

An interactive Power BI dashboard built on the Superstore sales dataset (2014 to 2017). It shows where the business makes money, where it loses it, and how discounting affects profit.

## Tool
- Microsoft Power BI Desktop
- Dataset: Superstore (Sales, Profit, Discount, Region, State, Segment, Category, Sub-Category)

## Files
| File | Description |
|---|---|
| `Superstore_interactive_dashboard.pbix` | Power BI dashboard file (3 pages) |
| `01-overview.png` | Page 1: Overview |
| `02-performance.png` | Page 2: Performance Analysis |
| `03-deep-dive.png` | Page 3: Deep Dive |

## Key Metrics (KPIs)
| KPI | Value |
|---|---|
| Total Sales | 2.30M |
| Total Profit | 286.41K |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Total Customers | 793 |

## Filters
Interactive slicers for **Year** (2014 to 2017), **Region** (Central, East, South, West) and **Category** (Furniture, Office Supplies, Technology).

## Dashboard Pages

### 1. Overview
KPI cards, Profit by State, and Monthly Sales Trend by Year.

![Overview](01-overview.png)

### 2. Performance Analysis
Profit by Sub-Category (waterfall), Profit by Region, and Sales by Segment.

![Performance Analysis](02-performance.png)

### 3. Deep Dive
Profit by Discount, and Sales vs Profit by Category.

![Deep Dive](03-deep-dive.png)

## Key Findings
- **Top states:** California and New York generate the highest profit by a wide margin, followed by Washington.
- **Regions:** West (108K) and East (92K) lead on profit; South (47K) and Central (40K) lag behind.
- **Segments:** Consumer is the largest segment at 50.56% of sales, followed by Corporate (30.75%) and Home Office (18.69%).
- **Best sub-categories:** Copiers (56K), Phones (45K), Accessories (42K), Paper (34K) and Binders (30K) drive the most profit.
- **Loss-making sub-categories:** Tables (-18K), Bookcases (-3K) and Supplies (-1K) reduce overall profit.
- **Discounts hurt profit:** Profit is highest at 0% discount and turns negative from about 30% upwards. Deep discounts (50% and above) cause the largest losses.
- **Furniture:** Sales are 742K but profit is only 18K, a very thin margin compared with Technology (836K sales, 145K profit) and Office Supplies (719K sales, 122K profit).
- **Seasonality:** Sales rise sharply in the last quarter of every year, with 2017 the strongest year overall.

## Recommendations
- Cap discounts at around 20% to avoid selling at a loss.
- Review pricing and costs for Tables and Bookcases.
- Focus on Technology and Office Supplies, the most profitable categories.
- Plan stock and marketing around the September to December sales peak.

## How to Use
1. Download `Superstore_interactive_dashboard.pbix`.
2. Open it in Power BI Desktop.
3. Use the Year, Region and Category slicers to explore the data.
