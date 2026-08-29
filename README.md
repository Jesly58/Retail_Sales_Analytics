# Retail Sales & Profitability Analytics
## 📊 Project Overview

A business intelligence and data analytics project built using SQL and Power BI to analyze retail sales, profitability, customers, products, regional performance, returns, and shipping operations.

The project transforms raw retail transaction data into an interactive Power BI dashboard that helps identify business performance trends and areas for improvement.

## 🎯 Business Objectives

The project aims to answer key business questions:

- How is overall sales and profitability performing?
- Which categories and sub-categories generate the most revenue and profit?
- Which products are highly profitable or loss-making?
- Which regions perform best?
- How do customer segments contribute to profitability?
- Does discounting affect profitability?
- What is the return rate?
- How does shipping performance vary by shipping mode?

---

## 🛠️ Tools & Technologies

- Power BI
- Power Query
- DAX
- SQL
- SQLite
- Microsoft Excel

---

## 📂 Dataset

The project uses a retail sales dataset containing:

- Orders
- Customers
- Products
- Categories
- Regions
- Sales
- Quantity
- Discount
- Profit
- Shipping information
- Returns
- Regional managers

---

## 🔄 Data Preparation

Power Query was used for:

- Data type validation
- Missing-value checks
- Duplicate checks
- Data quality validation
- Date transformation
- Creation of shipping duration
- Creation of year/month fields
- Preparation of related tables

---

## 🗄️ Data Modeling

The Power BI model contains:

- Orders
- People
- Returns
- Orders Dimension
- Date Table

Relationships were created using appropriate one-to-many relationships and single-direction filtering.

A separate Orders Dimension was created to provide a unique Order ID and establish a proper relationship between transactional Orders and Returns.

---

## 💻 SQL Analysis

SQL was used to perform analytical queries including:

- Overall business KPIs
- Yearly sales and profit
- Category performance
- Sub-category performance
- Top products
- Loss-making products
- Regional performance
- Customer segment analysis
- Discount impact
- Return rate
- Regional profit ranking

SQL concepts used:

- SELECT
- SUM
- COUNT
- COUNT DISTINCT
- GROUP BY
- ORDER BY
- HAVING
- JOIN
- LEFT JOIN
- CASE
- CTEs
- Subqueries
- Window Functions
- RANK

---

## 📐 DAX Analysis

Key DAX measures include:

- Total Sales
- Total Profit
- Total Quantity
- Total Orders
- Profit Margin
- Average Order Value
- Previous Year Sales
- YoY Growth
- Previous Year Profit
- Profit YoY Growth
- Returned Orders
- Return Rate
- Average Shipping Days

---

## 📊 Power BI Dashboard

### 1. Executive Overview

Provides:

- Total Sales
- Total Profit
- Total Orders
- Total Quantity
- Profit Margin
- Average Order Value
- Monthly sales trend
- Monthly profit trend
- Sales by category
- Profit by region

### 2. Product & Category Analysis

Provides:

- Sales by sub-category
- Profit by sub-category
- Top 10 profitable products
- Bottom 10 products
- Category/sub-category profitability
- Profit margin analysis

### 3. Regional & Operations Analysis

Provides:

- Sales by region
- Profit by region
- Regional manager performance
- Return rate
- Shipping performance

---

## 💡 Key Insights

- Technology is the highest-selling category.
- West is the strongest region in terms of profit.
- Product-level profitability varies significantly despite strong sales.
- Some products generate very low or negative profit.
- Discounting requires careful monitoring because increased discounts can impact margins.
- The overall return rate is approximately 5.79%.
- Regional performance varies considerably, creating opportunities for targeted improvement.

---

## 📌 Business Recommendations

- Focus inventory and sales efforts on profitable products.
- Review loss-making products and their discount levels.
- Optimize discount strategies to protect profit margins.
- Investigate products with high return rates.
- Analyze successful practices in high-performing regions.
- Develop targeted strategies for weaker regions.
- Monitor profitability alongside revenue when making business decisions.

---

## 📁 Project Structure

Retail-Sales-Analytics/
│
├── data/
│   └── superstore.xls
│
├── sql/
│   └── retail_analysis.sql
│
├── powerbi/
│   └── Retail_Sales_Analytics.pbix
│
├── screenshots/
│   ├── executive_overview.png
│   ├── product_analysis.png
│   └── regional_operations.png
│
└── README.md
