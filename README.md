# EGYCO for FMCG Distribution: Sales Analytics (2024 to 2025)

![EGYCO Sales and Commercial Performance Intelligence](images/cover.jpg)

EGYCO sells food and household products to supermarkets, groceries, wholesalers and restaurants in several Egyptian governorates. The company had plenty of data. What it did not have was one place where sales, discounts, returns, customers and sales targets could be read together.

That is the problem we worked on. We cleaned the data, built a database and a data model, then made dashboards that show where sales grow, where profit is lost, and which customers need attention before they stop buying.

**DEPI final project, Digital Egypt Pioneers Initiative, Junior Data Analyst track**
Group 01, YAT784B, CAI5, Data Analysis G2, DEPI5
Instructor: Mr. Adham Osama Mohamed

## The project in short

![EGYCO project infographic](images/infographic.jpg)

We worked on sales from 2024 and 2025. The data covers 9,000 customers, 460 products, 35 stores, 20 governorates and 81 active sales reps.

| Result | Value |
|---|---:|
| Net sales, after cancelled orders and returns are removed | 1.298bn |
| Gross profit | 189.36M |
| Gross margin | 14.58% |
| Net orders | 52,845 |
| Average order value | 24.57K |
| Sales growth compared with the previous year | +47.13% |
| December 2025 sales target achieved | 100.55% |
| December 2025 profit target achieved | 159.42% |

Sales grew a lot. The harder question was whether that growth was healthy, and the dashboards below answer it from different sides.

## How we did the work

1. **Python and Pandas for cleaning.** We loaded the 7 raw tables, checked their shape and columns, removed extra spaces and duplicate rows, fixed negative quantities in the sales table, and saved clean CSV files.
2. **SQL Server for the database.** We created `Egypt_Sales_Analysis_DB`, loaded the cleaned tables, set primary keys and column types, and wrote queries for the main KPIs and the monthly sales trend. These SQL results became our reference. Every dashboard had to match them.
3. **Power Query for standard names.** Governorate names were written in more than one way in the raw data, so we mapped them to one spelling, for example Al Qahira to Cairo and Alex to Alexandria. We did the same for customer types and payment methods, and removed columns the analysis did not need.
4. **Power BI and DAX for the dashboards.** We built a star schema with a date table and wrote DAX measures for the KPIs, so the numbers change correctly when a user filters by year, governorate, channel or rep.
5. **Tableau for the map.** We rebuilt the same KPI formulas in Tableau Public and mapped sales by governorate. The totals match Power BI and SQL.
6. **Excel for targets and commissions.** We modelled December 2025 target achievement and commission payouts for each rep.

### Data model

![Power BI star schema data model](images/data-model.png)

`FactSales` sits in the middle. Product, customer, store and sales rep tables connect to it, along with a date table. The targets and commission rules tables connect through the sales rep table. With this shape, a manager can start from the company total and drill down to one store, one customer or one product.

## Dashboard tour

### Executive overview

![Executive overview dashboard](images/executive-overview.jpg)

This page gives the full picture first. Total sales are 1.389bn and net sales are 1.298bn, from 52,845 orders. Sales grew 47.13% compared with the previous year. Wholesalers are the biggest customer type with 494.36M in net sales, and Packaged Food is the biggest category with 439.8M. The growth is clear. The next pages show what sits behind it.

### Branches and stores

![Branches and stores analysis dashboard](images/stores-analysis.jpg)

EGYCO has 35 stores, with average net sales of 37.10M per store. Imbaba Wholesale Outlet comes first with 118.43M, then Mansoura Branch with 92.36M and Helwan Sales Office with 69.68M. Those three locations alone make about 21.6% of total sales. Regional Branches bring 34.51% of sales and Sales Offices bring 30.64%, so stock and service in those formats matter most.

### Customers overview

![Customers overview dashboard](images/customers-overview.jpg)

Out of 9,000 customers, 7,694 have bought at least once. The other 1,306 registered but never placed an order. We see this as easy growth, because the company already knows these customers. They need a first order, not a search from zero. Wholesalers bring the most volume, while supermarkets and independent groceries give a better balance between volume and margin.

### Customer lifecycle and retention

![Customer lifecycle and retention dashboard](images/customer-lifecycle.jpg)

Only 30.87% of customers are active. Another 3,498 are dormant and 1,418 are at risk. Together, the dormant and at risk groups account for 58.80M in past gross profit. The table on this page lists the customers reps should call first, with their sales, profit and days since the last order. That turns retention from a general idea into a work list with names on it.

### Product performance

![Product performance dashboard](images/product-performance.jpg)

The best selling product is Al-Waha Sunflower Cooking Oil, with 33.17M in sales and a margin of 6.85%. It brings customers in, even if it does not make much profit on its own. Packaged Food has the highest category sales at 439.78M and a 10.55% margin. Personal Care sells less, 185.2M, but makes 39.9M in profit, which is a margin of about 21.5%. At the other end, some products sell very little and should be reviewed, bundled with stronger products, or removed.

### Returns

![Returns analysis dashboard](images/returns-analysis.jpg)

Returns reached 17.84M, across 4,525 orders and 34,464 units. The two main reasons are damage during transport, with 1,272 orders, and products that expired or were close to expiry, with 1,115 orders. Obour Central Distribution Center has the most return orders, 255. Better packaging on the routes with high damage and stricter stock rotation by expiry date would cut a large part of this loss.

### Sales rep performance

![Sales rep performance dashboard](images/sales-rep-performance.jpg)

The 81 active reps made 1.298bn in net sales, and the top two reps alone made about 17.2% of that. Wholesale reps sell much more per person than Field Sales reps. They also give bigger discounts, between 8.3% and 9.6%, while the company average is close to 5.5%. Because of that, we do not think one margin target fits every channel. Each channel needs its own floor.

### Targets in December 2025

![Target and achievement overview dashboard](images/target-achievement.jpg)

December 2025 sales reached 74.36M against a target of 73.96M, so achievement was 100.55%. Gross profit reached 12.18M against a target of 7.64M, which is 159.42%. The company hit its targets, but the profit target looks too easy compared with real margins, and results differ a lot from one rep to another. Both points should be fixed when 2026 targets are set.

### Sales by governorate in Tableau

![Tableau interactive Egypt governorate map](images/tableau-egypt-map.png)

This map shows the same 1.298bn in net sales and 14.58% margin by governorate. Cairo, Giza, Alexandria and Dakahlia together make 64.4% of sales. Some governorates in the Delta and Upper Egypt still have no Modern Trade coverage. The map makes those gaps easy to see, and it is a practical starting point for expansion plans.

[Open the interactive Tableau dashboard](https://public.tableau.com/app/profile/abdelrahman.mohamed1834/viz/Final_17962154106020/Dashboard1?publish=yes)

## What we found

- **Discounts are eating part of the growth.** Total discounts reached 90.47M, or 6.97%. In March 2025, the strongest sales month, the average discount rose to 8.01% and margin fell to 11.42%.
- **Wholesale carries a large share of sales.** Wholesale reps are about 12% of the sales team and bring 38.07% of revenue, about the same as the whole Field Sales team. Their discounts are also the highest, so this is where discount control matters most.
- **Many customers are quiet.** Dormant and at risk customers make up 54.6% of the customer base. Their past gross profit is 58.80M. On top of that, 1,306 customers never bought anything.
- **Returns come from a few clear causes.** Transport damage and expiry explain more than half of return orders, and one distribution center leads the list.
- **Targets need a second look.** December targets were achieved, but 28.4% of reps still missed the minimum needed for commission. That points to targets and commission rules that do not fit all channels in the same way.

## What we recommend

1. Set a maximum discount for each channel during busy promotion months, so sales peaks do not push margin down too far.
2. Link commission to gross margin as well as sales value, especially in Wholesale and Modern Trade.
3. Call the 1,418 at risk customers in order of profit, starting with the names on the follow-up list. Follow up separately with the 1,306 customers who never ordered.
4. Improve packaging on routes with high transport damage, and rotate stock by expiry date in every store and warehouse.
5. Bundle slow products with strong sellers, and review the weakest products for removal.
6. Set 2026 targets by channel, using real margins, and look at Modern Trade and HoReCa coverage in the Delta and Upper Egypt.

## Tools we used

| Stage | Tools |
|---|---|
| Cleaning and validation | Python, Pandas |
| Database and KPI queries | SQL Server, T-SQL |
| Standardising names and columns | Power Query |
| Data model and dashboards | Power BI, DAX |
| Governorate map | Tableau Public |
| Targets and commissions | Microsoft Excel |
| Final presentation | Microsoft PowerPoint |

## Team

| Name | Work in the project | Main tools |
|---|---|---|
| Farouk Ahmed, team leader | SQL queries, Power Query, sales and profitability analysis, customer analysis | SQL, Power BI |
| Mohamed Abd El-Sattar | Statistics, targets and commission analysis, forecasting | Excel, Power BI |
| Beshoy Medhat | Data profiling, cleaning, data validation, products analysis | Python, Power BI |
| Abd El-Rahman Mohamed | Store analysis, interactive dashboards | Tableau, Power BI |

Instructor: Mr. Adham Osama Mohamed

## Project files

- Dataset, SQL schema and documentation: [Google Drive folder](https://drive.google.com/drive/folders/1qEMaSIHYI4eNap9iSsQ9A81nP9mehedS?usp=drive_link), with Raw Data, Cleaned Data and Documentation folders.
- Governorate dashboard: [Tableau Public](https://public.tableau.com/app/profile/abdelrahman.mohamed1834/viz/Final_17962154106020/Dashboard1?publish=yes)

## How we defined the KPIs

- **Net sales:** sales after cancelled orders are removed and returns are deducted.
- **Gross margin:** gross profit divided by net sales.
- **Average order value:** net sales divided by net orders.
- **Discount percentage:** discount value compared with sales, checked for the company, each channel and each rep.
- **Returns:** returned orders and units, split by reason, branch and product.
- **Target achievement:** actual December 2025 sales and profit compared with target, for the company, each channel and each rep.
- **Commissions:** December 2025 payouts by tier and channel, including reps below the minimum threshold.
- **Customer lifecycle:** customers grouped as active, at risk, dormant or never purchased, with the profit in each group.
