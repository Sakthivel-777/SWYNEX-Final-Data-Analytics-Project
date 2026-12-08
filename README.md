# Superstore Sales Analytics: From Raw Data to Business Decisions

An end-to-end analytics project built during my SWYNEX Technologies internship. I cleaned a raw retail sales dataset, analysed it in Excel, built an interactive Power BI dashboard, and turned the findings into decisions a business manager can act on.

## Decision summary (read this first)
| # | Decision | Evidence |
|---|---|---|
| 1 | **Cap discounts at 20%** | Order lines with discounts above 20% lost about 135,365 in total. Margin is 29.5% with no discount and -77.4% above 40% |
| 2 | **Fix Furniture pricing and costs** | Furniture earns a 2.5% margin vs about 17% for Office Supplies and Technology. Tables lose 17,726 |
| 3 | **Plan stock and campaigns for Sep to Dec** | These three months give 42.9% of all sales. February is the weakest month |
| 4 | **Investigate the Central region** | Central has the lowest margin (7.9%) vs West (14.9%) |
| 5 | **Reduce dependence on two states** | California and New York give 52.5% of total profit |
| 6 | **Grow the Home Office segment** | Home Office has the best margin (14.0%), while Consumer brings the most sales (50.6%) |

## 1. Business problem
The company sells furniture, office supplies and technology across four US regions. Management needs answers to:
- Is the business growing, and when do sales peak?
- Which categories, regions and segments make real profit, and which only bring sales?
- Where is the company losing money, and what is causing it?

## 2. Dataset
| Item | Detail |
|---|---|
| Dataset | Sample - Superstore (public retail sales data) |
| Period | 2014 to 2017 |
| Raw size | 9,994 rows × 21 columns |
| Cleaned size | 9,993 rows × 21 columns (plus MONTH and YEAR helper columns for analysis) |
| Main fields | Order and ship dates, ship mode, customer, segment, region, state, category, sub-category, sales, quantity, discount, profit |

## 3. Data cleaning (so the numbers can be trusted)
| Issue found | Fix |
|---|---|
| 1 exact duplicate row | Removed (9,994 to 9,993 rows) |
| Order Date and Ship Date stored as text | Converted to real dates (yyyy-mm-dd) |
| Postal codes lost leading zeros (5408 instead of 05408) | Restored to 5 digits |
| Hidden non-breaking spaces and double spaces in Product Name | Cleaned |
| Sales and Profit had up to 4 decimals | Rounded to 2 decimals |
| Missing values | None found |

Tool: Google Sheets. Full details: [Task 1 repository](https://github.com/Sakthivel-777/SWYNEX-Data-Cleaning-Preparation)

## 4. Analysis (Excel)
Built 10 pivot tables and 3 charts covering category, region, segment, sub-category, state, ship mode, and monthly sales and profit by year.

| KPI | Value |
|---|---|
| Total sales | 2,296,919.70 |
| Total profit | 286,409.85 |
| Profit margin | 12.47% |
| Unique orders | 5,009 |
| Customers | 793 |
| Average order value | 458.56 |

Full details: [Task 2 repository](https://github.com/Sakthivel-777/SWYNEX-Exploratory-Data-Analysis)

## 5. Interactive dashboard (Power BI)
The dashboard has 3 report pages, 5 KPI cards and 3 slicers (Year, Region, Category). The slicers are synced, so one filter updates every page. The Profit Margin % card uses a DAX measure: `DIVIDE(SUM(Profit), SUM(Sales))`. Orders and customers use distinct counts, so repeated rows for the same order are not double counted.

### Overview: how is the business doing?
KPI cards, monthly sales trend by year, profit by state.
![Overview](dashboard_overview.png)

| Visual | Question it answers | Decision it supports |
|---|---|---|
| KPI cards | How big is the business and how profitable? | Set targets (12.47% margin today) |
| Monthly sales trend by year | When do sales peak? | Time stock and campaigns for Sep to Dec |
| Profit by state (top 10) | Where does profit come from? | Reduce dependence on California and New York |

### Profit analysis: where does profit come from?
Profit by sub-category (waterfall), profit by region, sales by segment.
![Profit analysis](dashboard_profit_analysis.png)

| Visual | Question it answers | Decision it supports |
|---|---|---|
| Profit by sub-category (waterfall) | Which products make or lose money? | Reprice or review Tables, Bookcases and Supplies |
| Profit by region | Which region needs attention? | Investigate Central costs and pricing |
| Sales by segment | Who are the main customers? | Balance Consumer volume with Home Office margin |

### Pricing and category: what is hurting profit?
Profit by discount, sales vs profit by category.
![Discount and category](dashboard_discount_category.png)

| Visual | Question it answers | Decision it supports |
|---|---|---|
| Profit by discount | At what discount does profit turn into loss? | Cap discounts |
| Sales vs profit by category | Which category sells well but earns little? | Fix Furniture pricing |

**How to use it:** pick a Year, Region or Category in the slicers and every card and chart updates. For example, filter by Region to see which categories drive that region's profit.

## 6. Key insights and recommended actions
| Insight | Evidence | Recommended action |
|---|---|---|
| Sales are growing | 483,966 (2014) to 733,215 (2017), up 51.5%. Profit up 88.6% | Keep the current strategy and track growth every year |
| Sales peak in the last third of the year | Sep, Nov and Dec give 42.9% of sales. February is the weakest month | Stock up and run campaigns before September, and run offers in February |
| Furniture earns very little | 2.5% margin. Tables lose 17,726 and Bookcases lose 3,473 | Review Furniture pricing and supplier costs |
| Copiers are the best product line | 55,618 profit from 149,528 sales | Promote Copiers and similar high-margin products |
| Central is the weakest region | 7.9% margin vs 14.9% in West | Investigate costs and pricing in Central |
| Profit depends on two states | California and New York give 52.5% of profit | Grow sales in other states |
| Home Office is the most profitable segment | 14.0% margin vs 11.5% for Consumer | Grow Home Office while protecting Consumer volume |
| Heavy discounts destroy profit | Margin: 29.5% with no discount, 11.9% up to 20%, -15.3% for 20 to 40%, -77.4% above 40% | Cap discounts at 20% and review any deal above it |
| Loss-making order lines | 1,870 order lines lost about 156,120 in total | Review these orders for pricing and discount policy |

## 7. Limitations
- 32 Product IDs map to more than one Product Name. Fixing this needs the original product catalogue, so I left it unchanged.
- The data covers 2014 to 2017 only, so the findings may not describe current performance.
- The discount result shows a strong link between discounts and losses. It does not prove that discounts alone cause the losses.

## 8. Repository files
| File | Description |
|---|---|
| `README.md` | This case study |
| `Sample - Superstore.csv` | Original raw dataset |
| `cleaned_Superstore.csv` | Cleaned dataset |
| `SWYNEX_EDA_Superstore.xlsx` | Excel analysis workbook |
| `SWYNEX_Superstore_Dashboard.pbix` | Power BI dashboard file |
| `dashboard_overview.png`, `dashboard_profit_analysis.png`, `dashboard_discount_category.png` | Dashboard screenshots |
