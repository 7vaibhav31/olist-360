# 🛒 Olist E-Commerce — End-to-End Data Analytics Project

<div align="center">

![Olist Banner](Power%20BI%20Dashboard/1_Executive_Overview.jpg)

[![SQL](https://img.shields.io/badge/SQL-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Dataset](https://img.shields.io/badge/Dataset-Olist%20Brazilian%20E--Commerce-blue?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)]()

**A complete, production-grade analytical pipeline on Brazil's largest e-commerce marketplace dataset — from raw CSV ingestion to 7 interactive Power BI dashboards.**

</div>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Architecture](#-project-architecture)
- [Database Schema](#-database-schema)
- [SQL Files Explained](#-sql-files-explained)
- [Power BI Dashboards](#-power-bi-dashboards)
- [Key Insights](#-key-insights)
- [How to Run](#-how-to-run)
- [Project Structure](#-project-structure)

---

## 🎯 Project Overview

This project performs a **full analytical lifecycle** on the **Olist Brazilian E-Commerce** public dataset — one of the richest retail datasets available, covering **~100K orders** placed between 2016 and 2018 across multiple marketplaces in Brazil.

The pipeline covers:

| Stage | Tool | Description |
|-------|------|-------------|
| **1. Data Ingestion** | PostgreSQL | Import 9 raw CSV files into normalized tables |
| **2. Schema Design** | SQL DDL | Create typed tables with proper constraints |
| **3. Relational Integrity** | SQL FK | Enforce foreign keys across all related tables |
| **4. Query Optimization** | SQL Indexes | Index key join & filter columns for speed |
| **5. BI-Ready Views** | SQL Views | Flatten complex joins into clean analytical views |
| **6. Visualization** | Power BI | 7 dashboards covering every business dimension |

---

## 📦 Dataset

> **Source:** [Olist Brazilian E-Commerce — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains **9 tables** representing the real commercial data from Olist Store — an e-commerce platform that connects small businesses across Brazil to customers.

| File | Rows (approx.) | Description |
|------|----------------|-------------|
| `olist_customers_dataset.csv` | 99,441 | Customer IDs and locations |
| `olist_orders_dataset.csv` | 99,441 | Order status and timestamps |
| `olist_order_items_dataset.csv` | 112,650 | Products per order with pricing |
| `olist_order_payments_dataset.csv` | 103,886 | Payment methods and values |
| `olist_order_reviews_dataset.csv` | 99,224 | Customer reviews and scores |
| `olist_products_dataset.csv` | 32,951 | Product metadata and dimensions |
| `olist_sellers_dataset.csv` | 3,095 | Seller locations |
| `olist_geolocation_dataset.csv` | 1,000,163 | ZIP code geo-coordinates |
| `product_category_name_translation.csv` | 71 | Portuguese → English category names |

---

## 🛠 Tech Stack

- **Database:** PostgreSQL
- **Query Language:** SQL (DDL, DML, Views, Indexes, Foreign Keys)
- **BI Tool:** Microsoft Power BI Desktop
- **Data Format:** CSV → SQL → Power BI

---

## 🏗 Project Architecture

```
Raw CSV Data
     │
     ▼
┌─────────────────────────────┐
│   PostgreSQL Database       │
│                             │
│  ┌──────────────────────┐   │
│  │  Create Tables (DDL) │   │  ← SQL_QUERY/create_table_query.sql
│  └──────────────────────┘   │
│  ┌──────────────────────┐   │
│  │  Load Data (COPY)    │   │  ← SQL_QUERY/loading_data_table.sql
│  └──────────────────────┘   │
│  ┌──────────────────────┐   │
│  │  Foreign Keys        │   │  ← SQL_QUERY/forign_keyts_query.sql
│  └──────────────────────┘   │
│  ┌──────────────────────┐   │
│  │  Indexes             │   │  ← SQL_QUERY/create_index.sql
│  └──────────────────────┘   │
│  ┌──────────────────────┐   │
│  │  BI Views            │   │  ← SQL_QUERY/view.sql
│  └──────────────────────┘   │
└─────────────────────────────┘
     │
     ▼
Power BI (dashboard_!.pbix)
     │
     ▼
7 Interactive Dashboards
```

---

## 🗃 Database Schema

The schema follows a classic **star-schema-friendly** normalized structure:

```
olist_customers_dataset
        │
        │ (customer_id)
        ▼
olist_orders_dataset ──────────────────────────────┐
        │                                           │
        │ (order_id)                                │ (order_id)
        ▼                                           ▼
olist_order_items_dataset          olist_order_payments_dataset
        │
        │ (product_id)        (seller_id)
        ▼                         ▼
olist_products_dataset    olist_sellers_dataset
        │
        │ (product_category_name)
        ▼
product_category_name_translation


olist_order_reviews_dataset  ← linked via (order_id)
olist_geolocation_dataset    ← linked via (zip_code_prefix)
```

---

## 📂 SQL Files Explained

> All SQL files are located in the **`SQL_QUERY/`** folder.

### 1. `SQL_QUERY/create_table_query.sql`
Creates **9 normalized tables** in PostgreSQL with appropriate data types:
- `TEXT` for IDs and categorical fields
- `NUMERIC` for prices and coordinates
- `TIMESTAMP` for all date/time fields
- `INTEGER` for counts and dimensions
- Cascading `DROP IF EXISTS` for safe re-runs

### 2. `SQL_QUERY/loading_data_table.sql`
Uses PostgreSQL's `COPY` command to bulk-load CSVs into the tables:
```sql
COPY olist_customers_dataset 
FROM '/path/to/olist_customers_dataset.csv' 
DELIMITER ',' CSV HEADER;
```

### 3. `SQL_QUERY/forign_keyts_query.sql`
Enforces **relational integrity** across 4 key relationships:
- Orders → Customers
- Order Items → Orders, Products, Sellers
- Payments → Orders
- Reviews → Orders

### 4. `SQL_QUERY/create_index.sql`
Creates **10 performance indexes** on all major join and filter columns:
```sql
CREATE INDEX ix_orders_purchase_date ON olist_orders_dataset(order_purchase_timestamp);
CREATE INDEX ix_items_product_id     ON olist_order_items_dataset(product_id);
-- and 8 more...
```

### 5. `SQL_QUERY/view.sql`
Builds **5 analytical views** for Power BI consumption:

| View | Purpose |
|------|---------|
| `bi_dim_product` | Products with English category names and computed volume |
| `bi_fact_review_latest` | De-duplicated latest review per order |
| `bi_fact_order` | Orders enriched with customer info, delivery days, and `is_late` flag |
| `bi_fact_sales` | Master fact table joining items, orders, products, reviews, payments, sellers |
| `bi_payments_order` | Aggregated payment info per order |

---

## 📊 Power BI Dashboards

> All dashboards are built from the `bi_fact_sales` and related views in Power BI.  
> The `.pbix` file: **`dashboard_!.pbix`**

---

### Dashboard 1 — Executive Overview
> **High-level KPIs and macro trends**

![Executive Overview](Power%20BI%20Dashboard/1_Executive_Overview.jpg)

| KPI | Value |
|-----|-------|
| 💰 Total Revenue | **R$ 14.21M** |
| 📦 Total Orders | **98.67K** |
| 👥 Total Customers | **95K** |
| 🛒 AOV (Avg Order Value) | **R$ 144.01** |
| ✅ On-Time Delivery | **93.23%** |
| 📈 YoY Growth | **253.07%** |
| ⭐ Avg Rating | **4.03 / 5** |

**Visuals:** Orders by Month bar chart · Revenue Trend line · Top 10 Categories by Revenue · Order Status pie chart (97.78% delivered) · Revenue by State

---

### Dashboard 2 — Sales Trend Analysis
> **Year-over-year comparison with rolling 30-day revenue and category × month matrix**

![Sales Trend](Power%20BI%20Dashboard/2_Sales_Trend.jpg)

**Highlights:**
- Rolling 30-day revenue peaked at **R$ 720.68K** (Sep 2018 target: 145.00)
- Side-by-side Revenue vs Last Year area charts
- Full **Category × Year matrix** with Revenue, Orders, and AOV columns for 2016, 2017, 2018
- `health_beauty` leads with R$ 12.97M total revenue across all years

---

### Dashboard 3 — Category & Product Analysis
> **Deep dive into product categories by rating, revenue share, and AOV**

![Category & Product](Power%20BI%20Dashboard/3_Category_Product.jpg)

**Highlights:**
- **Treemap** showing category revenue share — `health_beauty`, `watches_gifts`, `bed_bath_table` dominate
- Top 10 Categories by Average Rating (max 4.64)
- Top 20 Categories detail table with Revenue, Orders, AOV, and YoY %
- **Scatter plot:** AOV vs Orders by Category — shows high-value low-volume segments

---

### Dashboard 4 — Customer Geographic Analysis
> **State and city-level customer revenue breakdown**

![Customer Analysis](Power%20BI%20Dashboard/4_Customer_Geographic.jpg)

**Highlights:**
- **São Paulo (SP)** dominates with R$ 5.4M revenue
- Top 10 Revenue by State: SP, RJ, MG, RS, PR lead
- Top 10 Revenue by City: São Paulo (R$ 2M), Rio de Janeiro (R$ 1M), Belo Horizonte (R$ 0.4M)
- **Cross-tab matrix:** Customer State × Product Category with Orders and Revenue

---

### Dashboard 5 — Delivery & Logistics
> **Late order analysis and delivery performance across states and categories**

![Delivery & Logistics](Power%20BI%20Dashboard/5_Delivery_Logistics.jpg)

**Highlights:**
- **6,534 late orders** out of ~99K — a 6.77% late rate
- On-time delivery: **93.23%**
- Late Orders by Month — peak in early 2018 (1,328 in one month)
- Avg Delivery Days by Category (range: 10.9 – 13.7 days)
- Late % by Customer State bar chart
- Avg Delivery Days by Customer State — remote states (AC, RR) average 40+ days

---

### Dashboard 6 — Reviews & Customer Satisfaction
> **Sentiment analysis and rating distribution across delivery performance and categories**

![Reviews](Power%20BI%20Dashboard/6_Reviews_Satisfaction.jpg)

**Highlights:**
- ✅ **Positive Reviews (4–5 stars):** 75.48% · 75.94K orders
- ❌ **Negative Reviews (1–2 stars):** 16.96% · 8.08K orders
- ⭐ **Average Rating:** 4.03
- Late orders average rating: **2.25** vs On-time: **4.15** — a stark gap
- Rating distribution donut: Positive (76.97%), Negative (8.19%), Neutral (14.08%)
- Avg Rating by Category — top categories consistently score 4.2+

---

### Dashboard 7 — Payment Analysis
> **Payment type preferences, trends, and installment behavior**

![Payment Analysis](Power%20BI%20Dashboard/7_Payment_Analysis.jpg)

**Highlights:**
- 💳 **Credit Card dominates** — R$ 15.59M (vs Boleto R$ 4.06M, Voucher R$ 0.41M, Debit R$ 0.25M)
- Credit card AOV: R$ 151.21 | Debit card AOV: R$ 157.72 | Voucher AOV: R$ 207.95
- **Payment Value Trend** — declining from R$ 1.58M peak to near zero (seasonal/dataset cutoff)
- Donut chart: 54.74% of installment count is credit card
- Full summary table: payment type × orders × revenue × AOV

---

## 💡 Key Insights

| # | Insight | Impact |
|---|---------|--------|
| 1 | **São Paulo drives 38% of total revenue** | Geo-targeted marketing opportunity |
| 2 | **Late deliveries score 2.25 avg rating vs 4.15 on-time** | Logistics directly impacts satisfaction |
| 3 | **Health & Beauty is the #1 category** by revenue (R$ 12.97M) | High-demand category to prioritize |
| 4 | **Credit card used in 76%+ of transactions** | Instalment plans drive higher AOV |
| 5 | **YoY revenue growth of 253%** | Strong platform growth 2016→2017 |
| 6 | **Remote states (AC, RR) take 40+ days to deliver** | Logistics gap for northern/western Brazil |
| 7 | **93.23% on-time rate** — but peaks of 1,328 late orders in a single month | Supply chain bottlenecks to address |

---

## 🚀 How to Run

### Prerequisites
- PostgreSQL 13+
- Power BI Desktop (free from Microsoft)

### Step 1 — Set up the database
```sql
-- In psql or pgAdmin, run in order:
\i SQL_QUERY/create_table_query.sql
```

### Step 2 — Load the data
Update the file paths in `SQL_QUERY/loading_data_table.sql` to match your local CSV locations, then:
```sql
\i SQL_QUERY/loading_data_table.sql
```

### Step 3 — Apply constraints & indexes
```sql
\i SQL_QUERY/forign_keyts_query.sql
\i SQL_QUERY/create_index.sql
```

### Step 4 — Create analytical views
```sql
\i SQL_QUERY/view.sql
```

### Step 5 — Open Power BI
1. Open `dashboard_!.pbix` in Power BI Desktop
2. Go to **Home → Transform Data → Data Source Settings**
3. Update the PostgreSQL connection to your host/database
4. Click **Refresh** to reload all 7 dashboard pages

---

## 📁 Project Structure

```
olist-ecommerce-analytics/
│
├── 📄 README.md                        ← This file
├── 📊 dashboard_!.pbix                 ← Power BI report (7 dashboards)
│
├── 🗄️ SQL_QUERY/
│   ├── create_table_query.sql          ← DDL: Create 9 tables
│   ├── loading_data_table.sql          ← DML: COPY CSV data into tables
│   ├── forign_keyts_query.sql          ← DDL: Add foreign key constraints
│   ├── create_index.sql                ← DDL: Performance indexes
│   └── view.sql                        ← Views: 5 BI-ready analytical views
│
├── 📸 Power BI Dashboard/
│   ├── 1_Executive_Overview.jpg        ← Executive Overview
│   ├── 2_Sales_Trend.jpg               ← Sales Trend Analysis
│   ├── 3_Category_Product.jpg          ← Category & Product Analysis
│   ├── 4_Customer_Geographic.jpg       ← Customer Geographic Analysis
│   ├── 5_Delivery_Logistics.jpg        ← Delivery & Logistics
│   ├── 6_Reviews_Satisfaction.jpg      ← Reviews & Satisfaction
│   └── 7_Payment_Analysis.jpg          ← Payment Analysis
│
└── 📂 csv data/
    ├── olist_customers_dataset.csv
    ├── olist_orders_dataset.csv
    ├── olist_order_items_dataset.csv
    ├── olist_order_payments_dataset.csv
    ├── olist_order_reviews_dataset.csv
    ├── olist_products_dataset.csv
    ├── olist_sellers_dataset.csv
    ├── olist_geolocation_dataset.csv
    └── product_category_name_translation.csv
```

---

## 🙏 Acknowledgements

- Dataset by **Olist** and published on [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) under CC BY-NC-SA 4.0
- Visualizations built with **Microsoft Power BI Desktop**
- Database engine: **PostgreSQL**

---

<div align="center">

**⭐ If you found this project useful, please give it a star!**

Made with ❤️ by analyzing 100K+ real-world e-commerce orders

</div>
