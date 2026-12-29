# EGYCO for FMCG Distribution — Sales Analytics (2024–2025)

![EGYCO Sales and Commercial Performance Intelligence](images/cover.jpg)

> **Are we truly growing — and where is our profit leaking?**
>
> This project turns two years of fragmented sales, customer, product, store, target and commission data into one clear commercial story: where EGYCO grows, where margin is lost, which customers are at risk, and what management should do next.

**DEPI Final Project · Digital Egypt Pioneers Initiative — Junior Data Analyst Track**
Group 01 · YAT784B · CAI5 · Data Analysis G2 · DEPI5
Instructor: **Mr. Adham Osama Mohamed**

---

## Project at a Glance

![EGYCO project infographic](images/infographic.jpg)

EGYCO is an Egyptian FMCG distributor selling to supermarkets, groceries, wholesalers and restaurants across several governorates. Management had the data, but not a unified view of it: sales volume, discounts, returns, customer retention and sales-rep targets lived in disconnected tables, so profitable growth was hard to see and harder to steer.

Our team built an end-to-end analytics solution — from raw CSV files to interactive dashboards and executive recommendations — covering **2024–2025**, **9,000 customers**, **460 products**, **35 stores**, **20 governorates** and **81 active sales reps**.

| Headline result | Value |
|---|---:|
| Recognised net sales (non-cancelled, net of returns) | **1.298bn** |
| Gross profit | **189.36M** |
| Gross margin | **14.58%** |
| Net orders | **52,845** |
| Average order value | **24.57K** |
| Year-on-year sales growth | **+47.13%** |
| December 2025 sales-target achievement | **100.55%** |
| December 2025 profit-target achievement | **159.42%** |

---

## How We Built It

The project follows a complete analytics pipeline, with each tool doing the job it does best:

1. **Python (Pandas) — Data preparation.** All 7 raw tables were profiled, trimmed, standardised to Title Case, deduplicated and validated. Negative quantities in `FactSales` were corrected, and clean, analysis-ready CSV files were exported for the next stage.
2. **SQL Server — Database and KPI logic.** The cleaned tables were loaded into `Egypt_Sales_Analysis_DB` with defined primary keys and data types. Core financial KPIs and the monthly sales trend were calculated in SQL first, creating a trusted baseline that every dashboard had to match.
3. **Power Query — Standardisation.** Customer types, payment methods and governorate names were unified (for example *Al Qahira → Cairo*, *Alex → Alexandria*, *Gizeh → Giza*), and unused columns were removed so the model stays fast and readable.
4. **Power BI and DAX — Modelling and dashboards.** An 8-table star schema with a dedicated date table powers the interactive report. Dynamic DAX measures calculate every KPI, and the results were reconciled back against SQL.
5. **Tableau — Geographic analysis.** The same KPI definitions were rebuilt in Tableau Public to map sales and margin across Egypt's governorates.
6. **Excel — Targets and commissions.** December 2025 target achievement and commission payouts were modelled and analysed rep by rep.

### Data Model

![Power BI star schema data model](images/data-model.png)

At the centre sits `FactSales`, connected to product, customer, store and sales-rep dimensions plus a date table for time intelligence. `FactSalesTargets` and `FactCommissionRules` join through the sales-rep dimension, which makes it possible to move from a company total down to a single rep, store, customer or product without losing the thread.

---

## Dashboard Tour

### 1. Executive Overview — The Whole Business on One Page

![Executive overview dashboard](images/executive-overview.jpg)

This is the page management opens first. It answers the simplest and hardest question — *how are we doing?* — with total sales of **1.389bn**, recognised net sales of **1.298bn**, **52,845** net orders and **+47.13%** year-on-year growth. Wholesalers are the largest customer type at **494.36M**, and Packaged Food is the largest category at **439.8M**. Growth is real; the rest of the report explains what it costs.

### 2. Branches and Stores — Where Revenue Is Made

![Branches and stores analysis dashboard](images/stores-analysis.jpg)

Across **35 stores**, average net sales reach **37.10M per store**. The Imbaba Wholesale Outlet leads with **118.43M**, followed by Mansoura Branch (**92.36M**) and Helwan Sales Office (**69.68M**) — together, the top three locations deliver about **21.6%** of total sales. Regional Branches (**34.51%**) and Sales Offices (**30.64%**) carry the network, which tells operations exactly where stock availability and service levels matter most.

### 3. Customers Overview — Who Buys, and Who Has Not Started Yet

![Customers overview dashboard](images/customers-overview.jpg)

Of **9,000** customers in the database, **7,694** have purchased — leaving **1,306** acquired prospects who have never placed an order. That gap is one of the cheapest growth opportunities in the project: these customers are already known, already registered, and simply waiting for a structured first-order follow-up. Wholesalers drive volume, while supermarkets and independent groceries offer a healthier balance between volume and margin.

### 4. Customer Lifecycle and Retention — Profit at Risk

![Customer lifecycle and retention dashboard](images/customer-lifecycle.jpg)

Only **30.87%** of customers are Active. **3,498** are Dormant and **1,418** are At Risk, putting **58.80M** of historical gross profit in danger of churn. This page turns that risk into action: a ranked follow-up list shows reps exactly which high-value accounts to call first, how long each has been silent, and how much profit each one represents. Retention stops being a slogan and becomes a call list.

### 5. Product Performance — Heroes, Tail and Margin Mix

![Product performance dashboard](images/product-performance.jpg)

Among **460** products sold, Al-Waha Sunflower Cooking Oil leads revenue at **33.17M** — a traffic-driving anchor product, even at a modest **6.85%** margin. Packaged Food leads category revenue (**439.78M** at **10.55%** margin), while Personal Care quietly delivers **39.9M** of profit on **185.2M** of sales, a margin of roughly **21.5%**. The message for commercial planning is clear: protect the heroes that bring customers in, grow the categories that make money, and rationalise the slow-moving tail that ties up capital.

### 6. Returns Analysis — Where Revenue Leaks Back

![Returns analysis dashboard](images/returns-analysis.jpg)

Returns total **17.84M** across **4,525 orders** and **34,464 units**. Two causes dominate: **Damaged in Transit** (1,272 orders) and **Expired / Near Expiry** (1,115 orders). The Obour Central Distribution Center is the largest hotspot with **255** return orders. These are operational problems with operational fixes — better transit packaging at high-return hubs and strict FEFO (First-Expired, First-Out) stock rotation — and every point recovered here goes straight back to margin.

### 7. Sales Rep Performance — Volume, Discounts and Margin Together

![Sales rep performance dashboard](images/sales-rep-performance.jpg)

With **81 active reps** delivering **1.298bn** in net sales, performance is highly concentrated: the top two reps alone generate about **17.2%** of company sales. Wholesale reps produce more than four times the revenue per rep of Field Sales, but they also discount more heavily (**8.3%–9.6%** versus a company average near **5.5%**), which compresses their margin. Judging every channel by one flat margin target would be unfair and misleading — this analysis makes the case for channel-specific margin floors.

### 8. Target and Achievement — December 2025

![Target and achievement overview dashboard](images/target-achievement.jpg)

December 2025 closed at **74.36M** against a **73.96M** sales target — **100.55%** achievement — while gross profit reached **12.18M** against a **7.64M** target (**159.42%**). The headline is success; the detail is a warning. Achievement varies widely by rep and channel, and profit targets were clearly set conservatively relative to real margin delivery. Both findings feed directly into fairer 2026 quota design.

### 9. Geographic View — Sales Across Egypt (Tableau)

![Tableau interactive Egypt governorate map](images/tableau-egypt-map.png)

The Tableau dashboard maps the same **1.298bn** in net sales and **14.58%** margin across governorates, with brand, year, quarter and month filters. Cairo (**308.7M**), Giza (**227.4M**), Alexandria (**170.0M**) and Dakahlia (**130.5M**) together generate **64.4%** of sales, while several Delta and Upper Egypt governorates still have no Modern Trade coverage at all — a visible map of where expansion should go next.

**[Open the interactive Tableau dashboard](https://public.tableau.com/app/profile/abdelrahman.mohamed1834/viz/Final_17962154106020/Dashboard1?publish=yes)**

---

## Key Findings

- **Growth is strong, margin needs protection.** Net sales grew **+47.13%** year on year, but total discounts reached **90.47M (6.97%)**. In the March 2025 peak month, average discount spiked to **8.01%** and margin compressed to **11.42%**.
- **Wholesale is the engine — and the discount risk.** Wholesale represents about **12%** of reps yet generates **38.07%** of revenue, matching the entire Field Sales force. Its heavier discounting is where margin governance matters most.
- **Retention is the biggest recoverable opportunity.** **54.6%** of the customer base is Dormant or At Risk, exposing **58.80M** in historical gross profit — before counting the **1,306** prospects who have never purchased.
- **Returns are concentrated and fixable.** Transit damage and expiry drive over half of all return orders, led by one distribution center.
- **Targets were beaten, but not evenly.** December 2025 hit **100.55%** of the sales target and **159.42%** of the profit target, while **28.4%** of reps still missed minimum commission thresholds — a sign that quotas and commission rules need recalibration, not just celebration.

## Recommendations

1. **Protect margin during peak promotions** with channel-specific discount ceilings, so Q1/Q4 volume surges do not push margin below a healthy floor.
2. **Align incentives with profit, not only volume** — weight gross margin alongside net sales in Wholesale and Modern Trade commission rules.
3. **Run a structured win-back programme** for the 1,418 At-Risk accounts, starting with the highest-profit names on the follow-up list, and an onboarding funnel for the 1,306 non-purchasing prospects.
4. **Fix returns at the source** — upgrade transit packaging at high-return hubs and enforce FEFO inventory rotation.
5. **Bundle smartly** — pair traffic-driving staples with high-margin Personal Care lines, and rationalise the bottom tail of slow-moving SKUs.
6. **Re-baseline 2026 quotas** by channel, and expand Modern Trade and HoReCa coverage into underserved Delta and Upper Egypt governorates.

---

## Tools and Technologies

| Stage | Tools |
|---|---|
| Data cleaning and validation | Python, Pandas |
| Database and KPI queries | SQL Server, T-SQL |
| Data standardisation | Power Query (M) |
| Modelling and dashboards | Power BI, DAX |
| Geographic analysis | Tableau Public |
| Targets and commissions | Microsoft Excel |
| Final presentation | Microsoft PowerPoint |

## Team and Responsibilities

| Team member | Role | Main tools |
|---|---|---|
| **Farouk Ahmed** — Team Leader | SQL queries, Power Query, sales and profitability analysis, customer analysis | SQL, Power BI |
| **Mohamed Abd El-Sattar** | Statistics, targets and commission analysis, forecasting | Excel, Power BI |
| **Beshoy Medhat** | Data profiling, cleaning, data validation, products analysis | Python, Power BI |
| **Abd El-Rahman Mohamed** | Store analysis, interactive dashboard development | Tableau, Power BI |

Instructor: **Mr. Adham Osama Mohamed**

## Project Files

- **Dataset, SQL schema and documentation:** [Google Drive folder](https://drive.google.com/drive/folders/1qEMaSIHYI4eNap9iSsQ9A81nP9mehedS?usp=drive_link) (Raw Data, Cleaned Data and Documentation)
- **Interactive geographic dashboard:** [Tableau Public](https://public.tableau.com/app/profile/abdelrahman.mohamed1834/viz/Final_17962154106020/Dashboard1?publish=yes)

## KPI Definitions

- **Recognised net sales** — sales excluding cancelled orders, net of returns.
- **Gross margin %** — gross profit divided by recognised net sales.
- **Average order value** — recognised net sales divided by net orders.
- **Discount %** — discount value relative to sales, tracked overall and by rep and channel.
- **Return rate** — returned orders and units relative to total orders, analysed by cause, branch and product.
- **Target achievement %** — actual sales and profit against December 2025 targets, overall, by channel and by rep.
- **Commission analysis** — December 2025 payouts by tier and channel against minimum thresholds.
- **Customer lifecycle** — Active, At Risk, Dormant and non-purchasing prospect cohorts, with profit at risk quantified for each.

---

*Built as the DEPI final project by Group 01 (YAT784B · CAI5 · Data Analysis G2 · DEPI5), under the supervision of Mr. Adham Osama Mohamed.*
