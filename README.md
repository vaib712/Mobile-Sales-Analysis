# 📱 Mobile Sales Analysis — Power BI Dashboard Project

An end-to-end business intelligence project that analyzes mobile phone sales transactions across India using **Power BI** — from raw data cleaning to an interactive dashboard covering brand performance, city-wise demand, payment behavior, and customer satisfaction.

[Dashboard Preview] (<Motorola_Sales/Mobile-Sales-Analysis/Mobile_Sales_Dashboard.png>)
---

## 🎯 Project Overview

This project simulates the analytics function of a mobile retail business and uses **Power BI** to turn raw transaction-level data into a decision-ready dashboard. It covers the full BI analyst workflow: data cleaning and transformation in Power Query, data modeling, DAX measure creation, and interactive dashboard design — moving from a flat spreadsheet of 3,800+ individual sales records to a self-serve visual report.

The goal was to practice the kind of BI work an analyst is actually asked to deliver — "which brand is performing best," "which cities should we prioritize," "how do customers pay," "are customers satisfied" — rather than building charts in isolation. Every visual on the dashboard is tied to a specific business question a retail stakeholder would ask.

## 🗂️ Dataset

The dashboard is built on a single transactional dataset, `Day_-_30_-_Mobile_Sales_Data.xlsx`, containing individual mobile phone sales records.

| Field | Description |
|---|---|
| `Transaction ID` | Unique identifier per sale |
| `Day / Month / Year / Day Name` | Full date breakdown enabling time-series analysis |
| `Brand` | Apple, Samsung, OnePlus, Vivo, Xiaomi |
| `Mobile Model` | 15 distinct smartphone models |
| `Units Sold` | Quantity sold per transaction |
| `Price Per Unit` | Unit selling price |
| `Customer Name` / `Customer Age` | Buyer identity and demographic data |
| `City` | 19 major Indian cities (Mumbai, Delhi, Bangalore, Hyderabad, Pune, and more) |
| `Payment Method` | UPI, Credit Card, Debit Card, Cash |
| `Customer Ratings` | Post-purchase satisfaction score (1–5) |

**Dataset highlights:**
- 🧾 3,835 individual sales transactions
- 📱 5 major smartphone brands across 15 models
- 🏙️ 19 cities across India
- 💳 4 payment methods tracked
- 📅 Transactions spanning October 2021 – October 2024
- 💰 ₹76,92,04,987+ in total revenue represented in the data
- 📦 19,150 total units sold
- ⭐ Average customer rating of ~3.7 / 5

## 🛠️ Tools & Technologies

- **Power BI Desktop** — data modeling, DAX measures, interactive dashboard design
- **Power Query (M language)** — data cleaning, transformation, and shaping
- **DAX (Data Analysis Expressions)** — calculated measures for revenue, aggregation, and trend analysis
- **Excel (.xlsx)** — source data staging

## 📁 Repository Structure

```
Mobile-Sales-Analysis/
│
├── Day_-_30_-_Mobile_Sales_Data.xlsx   -- Source transactional dataset
├── Mobile_sales.pbix                    -- Power BI dashboard file (report + data model)
└── README.md                            -- Project documentation
```

## 🔍 Analysis Breakdown

### Data Preparation (Power Query)
Before any visualization work, the raw dataset was cleaned and shaped:
- Standardizing date fields (Day, Month, Year, Day Name) into a usable time hierarchy
- Checking for and handling missing or inconsistent values across brand, city, and payment fields
- Verifying data types (numeric fields for price/units, categorical fields for brand/city/payment) to support accurate DAX calculations

### Data Modeling & DAX Measures
- Building calculated measures for **Total Revenue** (Units Sold × Price Per Unit), **Total Units Sold**, and **Average Customer Rating**
- Structuring the model to support slicing by Brand, City, Payment Method, and Date without performance lag

### Dashboard Design (Interactive Report)
The `Mobile_sales.pbix` file contains a fully interactive report built around six core analysis areas:

1. **Sales Trend Analysis** — revenue and units sold over time (daily, monthly, yearly), surfacing seasonality and growth patterns
2. **Brand Performance Comparison** — Apple vs. Samsung vs. OnePlus vs. Vivo vs. Xiaomi, ranked by revenue and unit sales
3. **City-Wise Sales Distribution** — a geographic breakdown identifying top-performing and underperforming markets across 19 cities
4. **Payment Method Behavior** — UPI, Credit Card, Debit Card, and Cash usage patterns, and how they vary by city
5. **Customer Demographics** — age-band analysis of buying behavior and brand preference
6. **Customer Satisfaction Tracking** — ratings distribution across brands and models to flag where customer experience may be lagging

Every visual is connected to **slicers and filters** (Brand, City, Year, Payment Method), letting a user drill down from the full dataset into any specific segment without needing to touch the underlying data.

## 💡 Key Analytical Skills Demonstrated

- Cleaning and transforming raw transactional data using Power Query
- Structuring a data model that supports fast, flexible slicing across multiple dimensions
- Writing DAX measures to calculate revenue, units sold, and satisfaction metrics
- Designing a dashboard layout with clear visual hierarchy for non-technical stakeholders
- Translating transactional-level data into brand, geography, and customer-behavior insights
- Identifying actionable patterns: payment method adoption, city-level demand concentration, and satisfaction gaps by brand

## 🔑 Key Insights

- **Apple and Samsung lead the market**, together representing the largest share of transactions among the five brands, closely followed by OnePlus and Vivo — pointing to a competitive, fragmented market rather than single-brand dominance.
- **UPI is the most-used payment method**, narrowly ahead of Debit Card and Credit Card, reflecting the broader shift toward digital-first payments even for high-ticket purchases like smartphones.
- **Demand is spread across 19 major Indian cities**, with metro hubs like Mumbai, Delhi, and Bangalore standing out as key markets worth prioritizing for inventory and marketing spend.
- **Customer satisfaction averages ~3.7 out of 5**, indicating solid but not exceptional post-purchase experience — a signal worth investigating further at the brand/model level.

## 🚀 How to Use

1. Clone this repository
   ```bash
   git clone https://github.com/vaib712/Mobile-Sales-Analysis.git
   ```
2. Open `Mobile_sales.pbix` in **Power BI Desktop** (free download from Microsoft)
3. If prompted, update the data source path to point to your local copy of `Day_-_30_-_Mobile_Sales_Data.xlsx`
4. Explore the report — use the slicers to filter by brand, city, year, or payment method

## 📈 Potential Next Steps

- Add year-over-year growth % measures using DAX time intelligence functions
- Build a cohort or RFM (Recency, Frequency, Monetary) analysis to segment customers by purchase behavior
- Integrate forecasting visuals to project next-quarter sales by brand
- Publish the report to Power BI Service for live, shareable access

---

*This project is part of my Data Analytics portfolio, focused on demonstrating practical Power BI and business intelligence skills for retail sales analysis.*