<div align="center">

<img src="assets/banner.png" alt="Amazon E-Commerce Analytics & Prediction Platform" width="100%"/>

<br/>

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

![SQL](https://img.shields.io/badge/SQL-Window_Functions_·_CTEs_·_Views-blue?style=flat-square)
![Forecasting](https://img.shields.io/badge/Time_Series-SARIMA-orange?style=flat-square)
![ML](https://img.shields.io/badge/Machine_Learning-Regression_·_Classification-green?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-KPI_Measures-yellow?style=flat-square)
![Data](https://img.shields.io/badge/Data-180K_order_lines-lightgrey?style=flat-square)

### **From raw CSVs to business decisions**
*A medallion-architecture SQL warehouse → Python ML → 3-page Power BI dashboard*

[🎥 **Demo Video**](#-dashboard-preview) &nbsp;•&nbsp; [📊 **Dashboard**](#-dashboard-preview) &nbsp;•&nbsp; [🧠 **ML Results**](#-python--machine-learning) &nbsp;•&nbsp; [💡 **Insights**](#-key-business-insights) &nbsp;•&nbsp; [🚀 **Run It**](#-how-to-run-the-project)

<br/>

<img src="assets/kpi_cards.png" alt="Key KPIs" width="100%"/>

</div>

---

## ⚡ TL;DR for Recruiters <sub>(30-second read)</sub>

| | |
|---|---|
| **What I built** | An end-to-end analytics system on a 10-table Amazon-style marketplace dataset: a **medallion-architecture SQL warehouse** (7 Silver + 2 Gold views), **EDA + 3 ML problems** in Python, and a **3-page Power BI dashboard**. |
| **Headline numbers** | ₹2.74B net revenue · ₹1.45B profit (53% margin) · 51,026 successful orders · Electronics = **40% of revenue and ~50% of profit** · **15% of gross revenue** lost to cancellations & returns. |
| **Skills on display** | Window functions (`LAG`, `DENSE_RANK`, `ROW_NUMBER`), CTEs, view-based data modelling, data validation, feature engineering, leakage-aware time-series & churn modelling, baseline benchmarking, DAX, dashboard design. |
| **What makes it different** | I **benchmarked every model against a naive baseline and reported the results honestly**, including where ML did *not* beat simple methods (see [Results](#-results--impact) and [Limitations](#-limitations)). I also documented the data-quality bugs I found in my own pipeline and how to fix them. |

---

## 📖 The Story Behind This Project

> [!NOTE]
> **Imagine you've just joined the analytics team of a fast-growing online marketplace.**
> On day one, the CEO drops six questions on your desk and the data is spread across **10 messy tables** with duplicates, text-typed dates and a stray bad value. There is no dashboard and no single source of truth. This project is how I'd answer.

| # | The CEO asks… | How this project answers it | Section |
|:-:|---|---|:-:|
| 1 | *"Where does our money actually come from?"* | A profit-aware Gold fact table, then revenue & margin by category, seller, state | [SQL](#-sql-analysis) |
| 2 | *"How much do we lose to cancellations and returns?"* | Revenue-to-profit waterfall: **₹0.48B (15%) leaks** | [Insights](#-key-business-insights) |
| 3 | *"Are we about to run out of stock on what matters?"* | Stock-out risk query: **54.7%** of records at/below reorder level | [Inventory](#q4-inventory-stock-out-risk) |
| 4 | *"Is slow delivery hurting us?"* | Delay analysis by courier and its effect on returns | [Logistics](#q3-logistics-impact-does-late-delivery-hurt-returns) |
| 5 | *"What will we sell tomorrow?"* | SARIMA forecast benchmarked against 6 other models | [Forecast](#a-daily-revenue-forecasting-time-series) |
| 6 | *"Who is about to stop buying?"* | Leakage-safe churn model, with an honest verdict on its strength | [Churn](#b-customer-churn-prediction-classification) |

**The journey in four acts**

1. 🧱 **Build the foundation:** clean 10 raw tables into reusable SQL layers (Bronze → Silver → Gold).
2. 🔍 **Understand the business:** SQL + EDA to find where profit, risk and leakage live.
3. 🔮 **Predict the future:** forecast revenue, predict line-item revenue, score churn risk, each against a baseline.
4. 📊 **Tell the story:** a 3-page Power BI dashboard that leaders can click through.

<p align="center"><img src="assets/architecture.png" width="100%" alt="End-to-end architecture"/></p>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Project Objectives](#-project-objectives)
4. [Dataset Information](#-dataset-information)
5. [Tools & Technologies](#-tools--technologies)
6. [Project Workflow & Architecture](#-project-workflow--architecture)
7. [Data Cleaning & EDA](#-data-cleaning--eda)
8. [SQL Analysis](#-sql-analysis)
9. [Dashboard Preview](#-dashboard-preview)
10. [Python / Machine Learning](#-python--machine-learning)
11. [Key Business Insights](#-key-business-insights)
12. [Business Recommendations](#-business-recommendations)
13. [Results & Impact](#-results--impact)
14. [Limitations](#-limitations)
15. [Known Issues & Fixes](#-known-issues--fixes-found-during-this-review)
16. [How to Run the Project](#-how-to-run-the-project)
17. [Project Structure](#-project-structure)
18. [Future Improvements](#-future-improvements)
19. [Skills Demonstrated](#-skills-demonstrated)
20. [Interview Talking Points](#-interview-talking-points)
21. [About / Contact](#-about--contact)

---

## 📌 Project Overview

This project models the data backbone of an Amazon-style online marketplace and turns it into decisions. It covers the full analytics lifecycle:

1. **Engineer** raw operational tables into trustworthy analytical layers using SQL (Bronze → Silver → Gold).
2. **Explore** sales and customer behaviour in Python (distributions, correlations, outliers, validation).
3. **Predict** three things the business cares about: *daily revenue*, *line-item revenue* and *customer churn*.
4. **Communicate** results through an interactive 3-page Power BI dashboard.

> [!NOTE]
> **Note on data:** the dataset appears synthetic/simulated (e.g., near-uniform courier shares, identical order values for Prime and non-Prime customers). I treat it as a realistic practice dataset, and I call out where this limits the conclusions.

---

## 🎯 Business Problem

An e-commerce marketplace runs on thin operational margins and many moving parts, with thousands of products, hundreds of sellers, multiple couriers and payment rails. Leadership needs answers to questions like:

- **Where does revenue and profit actually come from**, and how concentrated is it?
- **How much revenue leaks** through cancellations and returns?
- **Is delivery performance hurting the business**, and are some couriers or sellers worse than others?
- **Are we about to run out of stock** on the products that matter most?
- **Can we forecast demand** well enough to plan inventory and staffing?
- **Can we identify customers about to churn** early enough to act?

Raw tables can't answer these directly. They contain duplicates, text-typed dates, dirty values and are spread over 10 tables, so the first job was to build a clean, joined, analysis-ready foundation.

---

## 🧭 Project Objectives

| # | Objective | Delivered in |
|---|---|---|
| 1 | Build a reusable, layered SQL data model (clean once, reuse everywhere) | `sql/` : 7 Silver + 2 Gold views |
| 2 | Engineer true **profit** (revenue − COGS), not just revenue | `gold_sales_fact` |
| 3 | Answer core business questions with advanced SQL (growth, ranking, risk, seller scorecard) | `sql/04`, `sql/05` |
| 4 | Profile and validate the data (missing values, duplicates, outliers, formula checks) | Notebook, EDA sections |
| 5 | Forecast daily revenue with proper time-series validation | SARIMA vs. ML vs. baselines |
| 6 | Predict line-item revenue and customer churn | Random Forest / Gradient Boosting / Logistic Regression |
| 7 | Publish results in an interactive dashboard | `powerbi/Amazon.pbix` (3 pages) |

---

## 🗂 Dataset Information

**Source:** 10 relational tables loaded into MySQL (`amazon_analysis` database).
**Time span:** 2022-01-01 → 2026-06-27 (54 months).

| Table | Rows | Grain | Key columns |
|---|---:|---|---|
| `customers` | 15,000 | 1 per customer | `customer_id`, `gender`, `age`, `city`, `state`, `registration_date`, `prime_member` |
| `orders` | 60,000 | 1 per order | `order_id`, `customer_id`, `order_date`, `order_status`, `total_amount`, `city`, `state` |
| `order_items` | 180,000 | 1 per order line | `order_item_id`, `order_id`, `product_id`, `quantity`, `unit_price`, `discount`, `subtotal` |
| `products` | 8,000 | 1 per product | `product_id`, `category_id`, `seller_id`, `brand`, `price`, `cost_price`, `rating`, `status` |
| `category` | 25 | 1 per category | `category_id`, `category_name` |
| `sellers` | 500 | 1 per seller | `seller_id`, `seller_name`, `seller_rating`, `seller_country`, `verified` |
| `payments` | 60,000 | 1 per order | `payment_method` (7), `payment_status`, `amount` |
| `shipping` | 60,000 | 1 per order | `courier` (7), `shipping_date`, `estimated_delivery`, `actual_delivery`, `shipping_cost` |
| `reviews` | 120,000 | 1 per review | `product_id`, `customer_id`, `rating`, `review_text`, `verified_purchase` |
| `inventory` | 8,000 | 1 per product-warehouse | `stock_quantity`, `reorder_level`, `warehouse` |

### Entity relationships

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : "sold as"
    CATEGORY ||--o{ PRODUCTS : classifies
    SELLERS ||--o{ PRODUCTS : lists
    ORDERS ||--|| PAYMENTS : "paid by"
    ORDERS ||--|| SHIPPING : "shipped via"
    PRODUCTS ||--o{ REVIEWS : receives
    CUSTOMERS ||--o{ REVIEWS : writes
    PRODUCTS ||--o{ INVENTORY : "stocked in"
```

### Analytical outputs created

| Object | Shape | Purpose |
|---|---|---|
| `gold_sales_fact` (view) | 180,000 × 37 | Master sales table, the single source for Power BI & Python |
| `gold_customer_ml_features` (view) | 15,000 × 21 | One row per customer ("Customer 360") for ML |
| `customer_churn_predictions.csv` | 2,531 rows | Hold-out churn scores |
| `revenue_prediction_results.csv` | 36,000 rows | Hold-out revenue predictions |
| `sales_forecast_predictions.csv` | 323 rows | Daily forecast vs actual |

---

## 🧰 Tools & Technologies

| Layer | Tools |
|---|---|
| **Database / SQL** | MySQL 8 (CTEs, window functions, views), MySQL Workbench |
| **Python** | `pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`, `statsmodels`, `SQLAlchemy`, `mysql-connector-python` |
| **ML techniques** | SARIMA, Random Forest, Gradient Boosting, SVR, Logistic Regression, pipelines & `ColumnTransformer` |
| **BI** | Power BI Desktop, DAX, custom visuals (ZoomCharts, Inforiver, Zebra BI, Plume, Smart Visuals, Histogram Pro, Waterfall, Table Heatmap) |
| **Workflow** | Jupyter Notebook, Git/GitHub |

---

## 🔄 Project Workflow & Architecture

```mermaid
flowchart LR
    A[("10 raw CSV tables<br/>BRONZE")] --> B["Silver views<br/>dedupe · trim · cast · flags"]
    B --> C["Gold views<br/>gold_sales_fact<br/>gold_customer_ml_features"]
    C --> D["SQL business analysis<br/>MoM · ranking · scorecards"]
    C --> E["Python EDA<br/>validation · outliers"]
    E --> F["ML models<br/>forecast · revenue · churn"]
    F --> G[("Prediction CSVs")]
    C --> H["Power BI"]
    G --> H
    H --> I["3-page dashboard<br/>+ business insights"]
```

**Step-by-step**

1. **Bronze:** import the 10 CSVs unchanged into MySQL.
2. **Silver (cleaning):** 7 views that deduplicate (`ROW_NUMBER`), `TRIM` text, `CAST` to correct types, convert `'TRUE'/'FALSE'` strings into `1/0` flags, and engineer delivery-delay features.
3. **Gold (modelling):** `gold_sales_fact` joins 6 tables into one analysis-ready fact table with **item-level COGS and net profit**; `gold_customer_ml_features` builds a customer feature store.
4. **Analysis:** advanced SQL for growth, ranking, logistics, inventory risk and seller scorecards.
5. **EDA in Python:** missing values, duplicates, outliers, correlations, and a revenue-formula validation.
6. **Modelling:** time-series forecast, revenue regression, churn classification, each against a baseline.
7. **Visualise:** predictions exported to CSV and loaded into Power BI.

---

## 🧹 Data Cleaning & EDA

### Cleaning decisions

| Issue found | Evidence | Decision |
|---|---|---|
| **Duplicate order records** | The raw `orders` query returned 60,756 rows vs. 60,000 distinct `order_id`s | `ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY order_date DESC)` → keep latest (`rn = 1`) |
| **Duplicate shipping/payment rows** | Possible multiple rows per order | Same pattern: keep highest `shipping_id` / `payment_id` per order → guarantees **no join fan-out** in the Gold layer |
| **Messy text** | Padding/whitespace in categories, cities, status | `TRIM()` on all text fields |
| **Booleans stored as text** | `'TRUE'` / `'FALSE'` | Converted to `1/0` flags (`is_prime`, `is_verified_seller`, `is_verified_purchase`) |
| **Dirty numeric value** | `quantity` contains a stray `'D'` in 1 of 180,000 rows | Coerced with `pd.to_numeric(errors="coerce")`; excluded from numeric work |
| **Text-typed dates/currency** | Dates imported as strings, amounts as text | Parsed to `DATETIME`/`DATE`; money cast to `DECIMAL(12,2)` to avoid float rounding |
| **Missing cost price** | Possible NULL `cost_price` | `COALESCE(cost_price, 0)` so profit never silently drops rows |
| **Uncategorised products** | LEFT JOIN to `category` | `COALESCE(category_name, 'uncategorized')` |
| **Missing `avg_rating_given` (6.26%)** | Customers who never wrote a review | Left as NULL on purpose, since "no rating" is information, not an error |
| **Outliers** | IQR fences flag e.g. 522 customers (3.5%) above ₹625,793 total spend | **Investigated, not deleted**: I traced top spenders back to their transactions to confirm they are real high-value customers |

### ✅ A validation I'm proud of: the revenue formula

I first assumed `revenue = qty × price × (1 − discount%)`. That matched only **108,057 / 180,000** rows. Digging in, `discount` is an **absolute amount, not a percentage**:

```python
corrected_revenue = quantity * unit_price - discount
# exact match on 180,000 / 180,000 rows
```

Catching this prevented a systematically wrong revenue/profit calculation downstream.

### EDA highlights

<p align="center">
  <img src="assets/eda_sales_distributions.png" width="48%" alt="Distributions of price, revenue, profit, discount"/>
  <img src="assets/eda_sales_correlation.png" width="48%" alt="Sales feature correlation heatmap"/>
</p>

- **Heavily right-skewed money fields:** most lines are low-value; a few are very high (unit price: median ₹4,694, max ₹149,757). Median discount is **0**, so most lines are sold at full price.
- **Strongest relationships:** revenue ↔ profit **0.98**, revenue ↔ COGS **0.96**, unit price ↔ revenue **0.85**. Quantity ↔ revenue is only **0.25**, so *price, not volume*, drives revenue.
- **No linear relationship** between revenue and shipping cost (0.00) or seller rating (−0.01).
- **65% of lines are single-unit purchases** (117,033 of 180,000).
- Order status mix: **59.8% Delivered · 15.1% Shipped · 10.1% Returned · 10.0% Pending · 4.9% Cancelled.**

<p align="center">
  <img src="assets/eda_categorical_counts.png" width="80%" alt="Categorical distributions"/>
</p>

---

## 🗄 SQL Analysis

The SQL is organised as a medallion pipeline. Full scripts are in [`/sql`](sql/). Key excerpts below.

### 1️⃣ Silver layer: clean, deduplicate, standardise

<details>
<summary><b>silver_orders: deduplication with <code>ROW_NUMBER()</code></b></summary>

```sql
CREATE OR REPLACE VIEW silver_orders AS
WITH ranked_orders AS (
    SELECT
        order_id, customer_id,
        CAST(TRIM(order_date) AS DATETIME) AS order_datetime,
        DATE(TRIM(order_date))             AS order_date,
        TRIM(order_status)                 AS order_status,
        CAST(total_amount AS DECIMAL(12,2)) AS total_amount,
        TRIM(city) AS city, TRIM(state) AS state, TRIM(country) AS country,
        zipcode,                                   -- kept as text to preserve leading zeros
        ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY CAST(TRIM(order_date) AS DATETIME) DESC   -- newest record wins
        ) AS rn
    FROM orders
    WHERE order_id IS NOT NULL
)
SELECT order_id, customer_id, order_datetime, order_date, order_status,
       total_amount, city, state, country, zipcode
FROM ranked_orders
WHERE rn = 1;
```
</details>

<details>
<summary><b>silver_shipping: dedupe + delivery-delay feature engineering</b></summary>

```sql
CREATE OR REPLACE VIEW silver_shipping AS
WITH ranked_shipping AS (
    SELECT
        shipping_id, order_id, TRIM(courier) AS courier,
        STR_TO_DATE(shipping_date,      '%d-%m-%Y %H:%i') AS shipping_datetime,
        STR_TO_DATE(estimated_delivery, '%d-%m-%Y %H:%i') AS estimated_delivery,
        STR_TO_DATE(actual_delivery,    '%d-%m-%Y %H:%i') AS actual_delivery,
        TRIM(delivery_status) AS delivery_status,
        CAST(shipping_cost AS DECIMAL(10,2)) AS shipping_cost,
        DATEDIFF(STR_TO_DATE(actual_delivery,'%d-%m-%Y %H:%i'),
                 STR_TO_DATE(estimated_delivery,'%d-%m-%Y %H:%i')) AS delivery_delay_days,
        CASE WHEN STR_TO_DATE(actual_delivery,'%d-%m-%Y %H:%i')
                > STR_TO_DATE(estimated_delivery,'%d-%m-%Y %H:%i') THEN 1 ELSE 0 END AS is_late_delivery,
        ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY shipping_id DESC) AS rn
    FROM shipping
    WHERE order_id IS NOT NULL
)
SELECT shipping_id, order_id, courier, shipping_datetime, estimated_delivery,
       actual_delivery, delivery_status, shipping_cost, delivery_delay_days, is_late_delivery
FROM ranked_shipping WHERE rn = 1;
```
> ⚠️ See [Known Issues & Fixes](#-known-issues--fixes-found-during-this-review): the date format string here doesn't match the ISO-format source and needs one change.
</details>

### 2️⃣ Gold layer: the master fact table (profit engineering)

<details open>
<summary><b>gold_sales_fact: 180,000 rows × 37 columns, the single source of truth for BI and ML</b></summary>

```sql
CREATE OR REPLACE VIEW gold_sales_fact AS
SELECT
    oi.order_item_id, oi.order_id, o.order_datetime, o.order_date,
    YEAR(o.order_date) AS order_year, MONTH(o.order_date) AS order_month,
    DATE_FORMAT(o.order_date, '%Y-%m') AS year_month_str, o.order_status,
    o.customer_id, c.customer_name, c.gender AS customer_gender, c.age AS customer_age, c.is_prime,
    o.city AS shipping_city, o.state AS shipping_state, o.country AS shipping_country,
    oi.product_id, p.product_name, p.category_name, p.brand,
    p.seller_id, s.seller_name, s.seller_rating, s.is_verified_seller,
    oi.quantity, oi.unit_price, oi.discount,
    oi.subtotal                                                          AS item_revenue,
    ROUND(COALESCE(p.cost_price,0) * oi.quantity, 2)                     AS item_cogs,
    ROUND(oi.subtotal - COALESCE(p.cost_price,0) * oi.quantity, 2)       AS item_net_profit,
    pay.payment_method, pay.payment_status,
    sh.courier, sh.delivery_status, sh.shipping_cost, sh.delivery_delay_days, sh.is_late_delivery
FROM order_items oi
LEFT JOIN silver_orders    o   ON oi.order_id   = o.order_id
LEFT JOIN silver_customers c   ON o.customer_id = c.customer_id
LEFT JOIN silver_products  p   ON oi.product_id = p.product_id
LEFT JOIN SILVER_sellers   s   ON p.seller_id   = s.seller_id
LEFT JOIN silver_shipping  sh  ON o.order_id    = sh.order_id
LEFT JOIN silver_payment   pay ON o.order_id    = pay.order_id;
```
**Why it matters:** because Silver views are already one-row-per-key, these joins cannot multiply rows, so revenue totals are safe to aggregate. I verified there are **0 orphan order items**.
</details>

<details>
<summary><b>gold_customer_ml_features: Customer 360 feature store (RFM-style)</b></summary>

```sql
CREATE OR REPLACE VIEW gold_customer_ml_features AS
WITH dataset_max_date AS (SELECT MAX(order_date) AS max_dt FROM silver_orders),
customer_orders AS (
    SELECT customer_id,
           COUNT(DISTINCT order_id) AS total_orders,
           COUNT(DISTINCT CASE WHEN order_status = 'Delivered' THEN order_id END) AS delivered_orders,
           COUNT(DISTINCT CASE WHEN order_status IN ('Cancelled','Returned') THEN order_id END) AS cancelled_or_returned_orders,
           SUM(item_revenue) AS total_spend, SUM(item_net_profit) AS total_profit_generated,
           AVG(item_revenue) AS avg_item_value, SUM(quantity) AS total_items_bought,
           AVG(discount) AS avg_discount_received,
           MAX(order_date) AS last_order_date,
           AVG(delivery_delay_days) AS avg_delivery_delay, AVG(is_late_delivery) AS late_delivery_rate
    FROM gold_sales_fact GROUP BY customer_id
),
customer_reviews AS (
    SELECT customer_id, COUNT(review_id) AS total_reviews_written, AVG(rating) AS avg_rating_given
    FROM silver_reviews GROUP BY customer_id
)
SELECT c.customer_id, c.gender, c.age, c.is_prime, c.city, c.state,
       DATEDIFF((SELECT max_dt FROM dataset_max_date), c.registration_date) AS tenure_days,
       COALESCE(co.total_orders,0) AS total_orders,
       ROUND(COALESCE(co.cancelled_or_returned_orders / NULLIF(co.total_orders,0),0),3) AS cancel_return_rate,
       COALESCE(co.total_spend,0) AS monetary_total_spend,
       COALESCE(DATEDIFF((SELECT max_dt FROM dataset_max_date), co.last_order_date), 999) AS recency_days,
       COALESCE(cr.total_reviews_written,0) AS total_reviews_written, ROUND(cr.avg_rating_given,2) AS avg_rating_given
       -- ... 21 columns in total (see sql/03_gold_layer.sql)
FROM silver_customers c
LEFT JOIN customer_orders  co ON c.customer_id = co.customer_id
LEFT JOIN customer_reviews cr ON c.customer_id = cr.customer_id;
```
</details>

### 3️⃣ Business queries

#### Q1. Month-over-month revenue & profit growth: `CTE` + `LAG()`

```sql
WITH monthly_metrics AS (
    SELECT year_month_str,
           COUNT(DISTINCT order_id) AS total_orders,
           SUM(item_revenue)        AS monthly_revenue,
           SUM(item_net_profit)     AS monthly_profit
    FROM gold_sales_fact
    WHERE order_status NOT IN ('Cancelled', 'Returned')
    GROUP BY year_month_str
)
SELECT year_month_str, total_orders, monthly_revenue, monthly_profit,
       LAG(monthly_revenue) OVER (ORDER BY year_month_str) AS prev_month_revenue,
       ROUND((monthly_revenue - LAG(monthly_revenue) OVER (ORDER BY year_month_str))
             / NULLIF(LAG(monthly_revenue) OVER (ORDER BY year_month_str), 0) * 100, 2) AS mom_revenue_growth_pct
FROM monthly_metrics
ORDER BY year_month_str;
```
**Finding** *(recomputed from the raw CSVs)*: monthly net revenue grew from **₹2.8M (Jan 2022)** to a **₹153.7M peak (Jun 2026)**.

<p align="center"><img src="assets/monthly_net_revenue.png" width="90%" alt="Monthly net revenue trend"/></p>

#### Q2. Top 3 most profitable products per category: `DENSE_RANK() … PARTITION BY`

```sql
WITH product_profits AS (
    SELECT category_name, product_name, brand,
           SUM(quantity) AS units_sold, SUM(item_revenue) AS total_revenue,
           SUM(item_net_profit) AS total_profit,
           DENSE_RANK() OVER (PARTITION BY category_name
                              ORDER BY SUM(item_net_profit) DESC) AS profit_rank
    FROM gold_sales_fact
    WHERE order_status = 'Delivered'
    GROUP BY category_name, product_name, brand
)
SELECT * FROM product_profits WHERE profit_rank <= 3 ORDER BY category_name, profit_rank;
```
**Finding:** profit is highly concentrated. **Electronics alone delivers ₹507.6M profit at a 65% margin**, and the **top 5 categories produce 75.1% of all delivered profit**.

<p align="center"><img src="assets/category_profit.png" width="90%" alt="Top categories by profit"/></p>

#### Q3. Logistics impact: does late delivery hurt returns?

```sql
SELECT is_late_delivery,
       COUNT(DISTINCT order_id)                         AS total_orders,
       ROUND(AVG(delivery_delay_days), 2)               AS avg_delay_days,
       ROUND(SUM(CASE WHEN order_status = 'Returned' THEN 1 ELSE 0 END) / COUNT(*) * 100, 2) AS return_rate_pct
FROM gold_sales_fact
WHERE is_late_delivery IS NOT NULL
GROUP BY is_late_delivery;
```
**Finding** *(recomputed with correct ISO date parsing)*: **49.6% of delivered orders arrived after the estimated date**, but the share of delivered/returned shipments that ended up returned was essentially identical for late vs. on-time orders (**14.4% vs 14.5%**). In this dataset, lateness does **not** drive returns.

#### Q4. Inventory stock-out risk

```sql
SELECT p.category_name, p.product_name, i.warehouse, i.stock_quantity, i.reorder_level,
       CASE WHEN i.stock_quantity = 0                    THEN 'Out of Stock'
            WHEN i.stock_quantity <= i.reorder_level     THEN 'Low Stock - Reorder Now'
            ELSE 'Healthy' END AS stock_status
FROM inventory i
LEFT JOIN silver_products p ON i.product_id = p.product_id
WHERE i.stock_quantity <= i.reorder_level
ORDER BY i.stock_quantity ASC;
```
**Finding:** **54.7% of product-warehouse records (4,374 / 8,000) are at or below reorder level** and **20.2% (1,614) are completely out of stock**. Electronics, the most profitable category, is the same or worse (**58.8% low, 20.4% out**).

#### Q5. Seller performance scorecard

```sql
SELECT seller_name, is_verified_seller, seller_rating,
       COUNT(DISTINCT order_id)             AS total_orders,
       SUM(item_revenue)                    AS total_revenue,
       SUM(item_net_profit)                 AS total_profit,
       ROUND(AVG(is_late_delivery) * 100, 2) AS late_delivery_pct
FROM gold_sales_fact
WHERE seller_name IS NOT NULL
GROUP BY seller_name, is_verified_seller, seller_rating
ORDER BY total_profit DESC;
```
**Finding:** Verified sellers (81.8% of all sellers) generate **83.1% of delivered profit**, roughly in proportion, so verification status alone doesn't separate top performers. The #1 seller by delivered profit is **Anchor Retail (₹8.35M)**.

---

## 📊 Dashboard Preview

A **3-page Power BI report** (`powerbi/Amazon.pbix`) built on the Gold layer and the ML prediction outputs, with page navigation, slicers and drill-down visuals.

> 🎥 **Full 2-minute walkthrough:** `[add your YouTube / Google Drive link here]`
> *(The 82 MB `video.mp4` is too large to keep comfortably in a Git repo. Upload it to YouTube/Drive and link it here.)*

### Page 1: Sales Forecasting

<p align="center"><img src="assets/dashboard_sales_forecast.png" alt="Sales Forecasting dashboard" width="95%"/></p>

| KPI | Value | Meaning |
|---|---|---|
| Actual revenue | 1.41bn | Revenue over the 323-day hold-out period |
| Forecast revenue | 1.35bn | Sum of SARIMA predictions (−4.6% vs actual) |
| Forecast MAE | 681.01K | Average daily error |
| Forecast WAPE | 15.56% | Total absolute error ÷ total actual revenue |

Includes a ZoomCharts time-series (quarterly drill-down), an Inforiver waterfall and Year/Month slicers.

### Page 2: Customer Churn

<p align="center"><img src="assets/dashboard_customer_churn.png" alt="Customer Churn dashboard" width="95%"/></p>

KPIs (Total Customers, Churn Rate %, Predicted Churners, Total Customer Spend), an actual-vs-predicted **confusion heatmap**, a churn-probability histogram, a recency-vs-spend scatter and a customer-level drill table, filterable by gender.

### Page 3: Revenue Prediction

<p align="center"><img src="assets/dashboard_revenue_prediction.png" alt="Revenue Prediction dashboard" width="95%"/></p>

| KPI | Value |
|---|---|
| Rev Pred Actual | 644.25M |
| Rev Pred Predicted | 639.90M |
| Rev Pred Variance | −4.36M (−0.7%) |
| Rev Pred MAE | 9.16K |
| Error rate (shown as "MAPE %") | 51.16% (this is the WAPE from the notebook; see [Known Issues](#-known-issues--fixes-found-during-this-review)) |

### DAX measures used

| Page | Measures |
|---|---|
| Sales Forecasting | `Actual revenue`, `Forecast revenue`, `Forecast MAE`, `Forecast WAPE` |
| Customer Churn | `Total Customers`, `Churn Rate %`, `Predicted Churners`, `Scored Customers`, `Total Customer Spend` |
| Revenue Prediction | `Rev Pred Actual`, `Rev Pred Predicted`, `Rev Pred Variance`, `Rev Pred MAE`, `Rev Pred MAPE %`, `AVG Actual revenue`, `Sum of actual revenue` |

<details>
<summary><b>📐 Reference DAX for these measures</b></summary>

<!-- TODO (author): replace these with the exact formulas from your .pbix (Model view -> select each measure) and adjust table names. -->

```dax
-- Sales Forecasting page (table: sales_forecast_predictions)
Actual revenue   = SUM ( sales_forecast_predictions[actual_revenue] )
Forecast revenue = SUM ( sales_forecast_predictions[predicted_revenue] )
Forecast MAE     = AVERAGE ( sales_forecast_predictions[absolute_error] )
Forecast WAPE    =
DIVIDE (
    SUM ( sales_forecast_predictions[absolute_error] ),
    SUM ( sales_forecast_predictions[actual_revenue] )
)

-- Revenue Prediction page (table: revenue_prediction_results)
Rev Pred Actual    = SUM ( revenue_prediction_results[actual_revenue] )
Rev Pred Predicted = SUM ( revenue_prediction_results[predicted_revenue] )
Rev Pred Variance  = [Rev Pred Predicted] - [Rev Pred Actual]
Rev Pred MAE       = AVERAGE ( revenue_prediction_results[absolute_error] )
Rev Pred WAPE %    =
DIVIDE (
    SUM ( revenue_prediction_results[absolute_error] ),
    [Rev Pred Actual]
)

-- Customer Churn page (table: customer_churn_predictions)
Total Customers    = DISTINCTCOUNT ( customer_churn_predictions[customer_id] )
Predicted Churners = CALCULATE ( [Total Customers], customer_churn_predictions[predicted_churn] = 1 )
Churn Rate %       =
DIVIDE (
    CALCULATE ( [Total Customers], customer_churn_predictions[actual_churn] = 1 ),
    [Total Customers]
)
```
</details>

---

## 🤖 Python / Machine Learning

Three separate problems, each framed with a business question, a **baseline**, and honest evaluation. Code: [`notebooks/01_eda_and_modeling.ipynb`](notebooks/).

### A) Daily revenue forecasting (time series)

**Question:** How much revenue will we make tomorrow, so we can plan inventory and fulfilment?

- **Data:** daily revenue from 2022-01-01 to 2026-06-27 (1,639 days; missing days filled with 0).
- **Features:** calendar (day, weekday, week, month, quarter, year, weekend) + **lags** (1, 7, 14, 28) + **rolling mean/std** (7, 14, 28), all built with `.shift(1)` to prevent look-ahead leakage.
- **Validation:** **chronological 80/20 split** (train 2022-01-29 → 2025-08-08; test 2025-08-09 → 2026-06-27), never a random split on time-series.
- **SARIMA tuning:** 6 configurations compared on a held-out validation window (last 60 train days) → best `(1,0,1)(1,0,1,7)`; evaluated with **walk-forward 1-day-ahead** forecasts.

```python
sarima = SARIMAX(y_train, order=(1, 0, 1), seasonal_order=(1, 0, 1, 7),
                 enforce_stationarity=False, enforce_invertibility=False).fit(disp=False)

for date, actual in y_test.items():                  # walk-forward forecasting
    forecast.append(sarima.get_forecast(steps=1).predicted_mean.iloc[0])
    sarima = sarima.append(pd.Series([actual], index=[date], name=y_train.name), refit=False)
```

| Model | MAE | RMSE | WAPE ↓ |
|---|---:|---:|---:|
| Baseline: mean of previous 7 days | 689,096 | 889,698 | 15.74% |
| **SARIMA (1,0,1)(1,0,1,7), final** | **681,010** | **888,065** | **15.56%** |
| SARIMA (1,1,1)(1,1,1,7), initial | 688,707 | 897,368 | 15.73% |
| Seasonal naive (same weekday last week) | 910,381 | 1,170,890 | 20.80% |
| Gradient Boosting | 1,528,143 | 1,986,675 | 34.91% |
| Random Forest | 1,617,276 | 2,087,244 | 36.95% |
| SVR (RBF) | 2,392,766 | 2,973,555 | 54.67% |

<p align="center"><img src="assets/forecast_model_comparison.png" width="85%" alt="Forecast model comparison"/></p>
<p align="center"><img src="assets/forecast_vs_actual.png" width="85%" alt="Forecast vs actual"/></p>

> [!TIP]
> **Honest takeaway:** SARIMA was the best model, but it beat the simple 7-day-average baseline by only **~1.2% in MAE** (681K vs 689K). The tree/SVR models performed *worse* than the baseline, a sign that this series has little structure beyond recent level. I'd recommend the simple baseline or SARIMA with a **±15.6% planning error band**, not a claim of high-accuracy forecasting.

### B) Customer churn prediction (classification)

**Question:** Which customers are about to stop buying?

- **Definition:** a customer is *churned* if they have **no delivered purchase in the 90 days** before the dataset end (2026-06-27) → **71.3%** of customers.
- **Leakage control (key design choice):** all behavioural features (recency, spend, order counts, cancel/return rate) are built **only from orders before the cutoff date 2026-03-29**; the 90-day window after it defines the label.
- **Scope refinement:** customers with no prior delivered order (2,349) were removed from modelling, leaving 12,651 (73.8% churn).

**Iterative improvement**

| Iteration | Features | Best ROC-AUC |
|---|---|---:|
| v1: demographics only (age, gender, Prime, city, state) | 5 | 0.536 |
| v2: + behavioural features (RFM-style) | 12 | 0.621 |
| v3: modelling only customers with purchase history | 11 | 0.593 |

**Final comparison (hold-out, n = 2,531):**

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 56.7% | 78.8% | 56.5% | 65.8% | 0.593 |
| **Random Forest** *(used for dashboard)* | 68.0% | 76.5% | 81.7% | 79.0% | 0.584 |
| Gradient Boosting | 74.0% | 74.3% | 98.9% | 84.9% | 0.586 |

<p align="center"><img src="assets/churn_model_evaluation.png" width="85%" alt="Churn model evaluation"/></p>

**Top predictors (Random Forest):** `recency_days` (25.6%), `total_spend` (18.5%), `avg_order_value` (18.2%), `age` (13.6%).

> [!WARNING]
> **Honest takeaway:** ROC-AUC of ~0.59 means the models have **weak discriminative power**. Gradient Boosting's 74% accuracy is almost identical to the **73.8% you'd get by predicting "churn" for everyone**: its 98.9% recall comes from flagging nearly all customers. I would **not** deploy this model for targeted retention spend; I'd first add richer behavioural data (see [Future Improvements](#-future-improvements)).

### C) Line-item revenue prediction (regression)

**Question:** Given product, seller and customer context, what revenue will a line generate?

- **Features:** gender, age, Prime, city, state, category, brand, seller rating, verified seller, payment method, courier (one-hot + scaling inside a `Pipeline`).
- **Split:** 80/20 random (144,000 train / 36,000 test).

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Baseline (predict the mean) | 19,592 | 38,681 | 0.00 |
| **Random Forest** *(final)* | **9,156** | **23,353** | **0.636** |
| Gradient Boosting (Huber) | 10,428 | 28,321 | 0.464 |

- **Overfitting check:** train R² 0.709 vs test R² 0.636, a modest gap.
- **Drivers:** `category = Electronics` (**58%** importance) and `seller_rating` (13.7%).
- **Business-level accuracy:** total predicted **₹639.9M vs actual ₹644.3M** (−0.7%) at the aggregate level, but **line-level WAPE is 51.2%**, so the model is useful for *portfolio-level* estimates, not individual-line pricing.

---

## 💡 Key Business Insights

### 📈 Visual summary

**Where the money goes: gross revenue → profit**
<p align="center"><img src="assets/revenue_to_profit_waterfall.png" width="80%" alt="Revenue to profit waterfall"/></p>

**Customer & order behaviour snapshot**
<p align="center"><img src="assets/business_snapshot.png" width="100%" alt="Order status, payment methods, top states"/></p>

**Operational risk: inventory and delivery**
<p align="center"><img src="assets/inventory_logistics_snapshot.png" width="95%" alt="Inventory risk and courier lateness"/></p>

> [!IMPORTANT]
> **Three things leadership should remember:** (1) Electronics earns ~50% of profit; (2) 15% of gross revenue leaks through cancellations and returns; (3) over half of stock records sit at or below reorder level, including in Electronics.

### 🔎 Detailed findings

| # | Insight | Evidence |
|---|---|---|
| 1 | **Strong, sustained growth** | Net revenue: ₹0.16B (2022) → ₹0.35B → ₹0.55B → ₹0.90B (2025); H1-2026 already ₹0.78B vs ₹0.39B in H1-2025 |
| 2 | **Electronics is the profit engine** | 40.4% of delivered revenue and **49.5% of delivered profit** at a 65% margin; top-5 categories = 75.1% of profit |
| 3 | **15% of gross revenue leaks** through cancellations & returns | ₹0.48B of ₹3.22B gross; 10.1% of lines returned + 4.9% cancelled; return rates are flat across categories (~10–11%), pointing to a **systemic** rather than category-specific cause |
| 4 | **Inventory health is a serious risk** | 54.7% of product-warehouse records at/below reorder level; 20.2% fully out of stock, including 20.4% in Electronics |
| 5 | **Delivery promises are missed about half the time** | 49.6% of delivered orders arrive after the estimated date; all 7 couriers sit in a narrow 48–51% band, so no courier is the problem |
| 6 | **Lateness didn't translate into returns** | Return rate 14.4% (late) vs 14.5% (on time) |
| 7 | **Revenue is price-driven, not volume-driven** | 65% of lines are single-unit; quantity ↔ revenue correlation just 0.25 vs 0.85 for unit price |
| 8 | **Geographic concentration** | Maharashtra 13.5%, Gujarat 10.4%, Uttar Pradesh 9.7% = **33.6%** of delivered revenue |
| 9 | **Digital payments dominate** | UPI is 32.0% of lines, the largest single method |
| 10 | **Prime ≠ bigger baskets** | Average order value is virtually identical (₹53,755 Prime vs ₹53,618 non-Prime) |
| 11 | **Customers are generally satisfied** | 71.9% of 120,000 reviews are 4–5★; 13% are 1–2★ |

---

## ✅ Business Recommendations

| Priority | Recommendation | Why (evidence) |
|:---:|---|---|
| 🔴 **1** | **Fix replenishment on Electronics first** (set reorder alerts, safety stock) | It earns ~50% of profit, yet 58.8% of its stock records are at/below reorder level and 20.4% are out of stock |
| 🔴 **2** | **Investigate cancellation/return root causes**: product-description accuracy, order-confirmation friction, packaging | 15% of gross revenue (₹0.48B) leaks; rates are uniform across categories, so look at process, not individual categories. *Illustrative sizing: each 10% reduction ≈ ₹48M recovered revenue* |
| 🟠 **3** | **Recalibrate delivery-date promises** | Half of delivered orders miss the estimate and no courier stands out; setting realistic ETAs is cheaper than switching couriers |
| 🟠 **4** | **Diversify beyond Electronics** by growing the next-best categories (Gaming, Jewelry, Watches: ~48–52% margin, ₹36–85M profit each) | Concentration risk: 5 categories = 75% of profit |
| 🟡 **5** | **Use SARIMA/7-day average for planning with a ±15–16% band** and keep investing in demand signals | ML models did not beat the simple baseline, so don't over-engineer |
| 🟡 **6** | **Don't act on the current churn model**: use simple recency-based segments (e.g., 60/90 days inactive) for win-back campaigns until a stronger model exists | AUC ≈ 0.59; `recency_days` is the top predictor anyway |
| 🟡 **7** | **Re-examine Prime's value proposition** | Prime customers don't spend more per order in this data |
| 🟡 **8** | **Target marketing at the top-3 states** and test expansion in under-penetrated ones | One-third of delivered revenue comes from 3 states |

---

## 🏁 Results & Impact

> [!IMPORTANT]
> This is an analytics portfolio project on a static dataset. **It has not been deployed, so I am not claiming realised business impact.** Below is what the work actually produced and quantified.

**Delivered**
- A reusable **SQL warehouse layer** (7 Silver + 2 Gold views) replacing ad-hoc joins across 10 tables.
- A validated **profit model** at order-line level (revenue formula verified on 100% of 180,000 rows).
- **Quantified business exposures:** ₹0.48B revenue leakage, 54.7% inventory at/below reorder, 15.6% forecast error band.
- **Benchmarked models** with transparent metrics, including findings that simple baselines are hard to beat here.
- A **3-page interactive dashboard** + 2-minute demo.

**Measured model performance**

| Task | Best model | Key metric | vs. baseline |
|---|---|---|---|
| Daily revenue forecast | SARIMA (1,0,1)(1,0,1,7) | WAPE 15.56% | 15.74% (7-day mean) → marginal gain |
| Line-item revenue | Random Forest | R² 0.636 · MAE 9,156 | MAE 19,592 → **53% lower error** |
| Churn | Random Forest | ROC-AUC 0.584 | Weak; ~ random + recency signal |

---

## ⚠️ Limitations

- **Synthetic-looking data.** Many segment differences are tiny (courier shares, Prime vs non-Prime AOV, late-vs-return), so some conclusions reflect the data generator, not real-world behaviour.
- **Weak churn signal.** Features are transactional only; there is no browsing, app, pricing or marketing data. ROC-AUC ≈ 0.59.
- **Forecast barely beats a naive baseline** and is evaluated on a single hold-out period; there is no cross-validation with rolling origins and no external regressors (holidays, promotions).
- **Revenue regression excludes price and quantity** (by design, to predict from context), so a 51% line-level WAPE is expected; it is only reliable in aggregate.
- **Revenue regression uses a random split**, which is acceptable for cross-sectional prediction but would be optimistic for forecasting.
- **Profit uses `cost_price × quantity`** and ignores shipping, platform fees, returns reverse-logistics and taxes, so the 53% margin is a *gross product margin*, not true profitability.
- **Currency** is not labelled in the source data. I use ₹ because customers, couriers and payment methods are India-centric; the dashboard currently shows `$` (see below).
- **Cancelled/returned handling differs by query** (excluded in growth queries; included in some ML features). This is intentional but should be kept in mind when comparing numbers.

---

## 🛠 Known Issues & Fixes (found during this review)

Documenting these is deliberate: knowing where your own pipeline can break is part of being a reliable analyst.

**1. Date parsing in some Silver views (highest priority)**
The source CSVs store timestamps in ISO format (`2025-11-29 05:47:06`), but several views parse with day-first formats, which makes MySQL's `STR_TO_DATE` return `NULL`. In my notebook run this showed up as `is_late_delivery = 0` for every row and empty `order_date`, `delivery_delay_days` and `tenure_days` in the Gold layer; I worked around it by pulling dates from the raw `orders` table. I re-checked in pandas: parsing with the day-first format fails on **100%** of shipping rows, while ISO parsing works on all of them.

```sql
-- BEFORE (returns NULL on ISO-formatted source)
STR_TO_DATE(shipping_date, '%d-%m-%Y %H:%i')

-- AFTER
STR_TO_DATE(shipping_date, '%Y-%m-%d %H:%i:%s')
```

| View | Column | Correct format for the CSV |
|---|---|---|
| `silver_shipping` | `shipping_date`, `estimated_delivery`, `actual_delivery` | `'%Y-%m-%d %H:%i:%s'` |
| `silver_payment` | `payment_date` (also: `%h:%m` should be `%H:%i`) | `'%Y-%m-%d %H:%i:%s'` |
| `silver_products` | `launch_date` | `'%Y-%m-%d'` |
| `SILVER_sellers` | `seller_join_date` | `'%Y-%m-%d'` |
| `silver_reviews` | `review_date` | `'%d-%m-%Y'`  ✅ already correct |

After fixing, the late-delivery query (Q3) and recency features work end-to-end in SQL. The numbers in this README were recomputed directly from the CSVs with ISO parsing.

**2. Dashboard labels**
- Currency symbols show `$` while the data is rupee-denominated → switch to `₹` in the measure formatting.
- The KPI named **"Rev Pred MAPE %" shows 51.16%, which is the notebook's WAPE** (Σ|error| / Σactual). Rename it to *WAPE %* (true MAPE is a different formula).
- The Customer Churn page shows **13.48% churn / ~7K customers**, whereas the exported prediction file contains **2,531 customers with 73.8% actual churn**. Reconcile the churn page's source table or filters before sharing.
- Typos to fix: "Sales **Forcast**" (page name), `Sales_forcasting.sql`.

**3. Repo hygiene**
- `Machine_learning.ipynb` is an empty (0-byte) file → delete it.
- Hard-coded Windows paths (`C:\Users\Dell\Desktop\...`) in the export cells → use relative paths (`outputs/`).
- Scratch queries at the end of a couple of SQL files (e.g. a `SELECT ... FROM customers` using columns that don't exist) → remove.
- Silver views carry very long inline comments; fine for learning, but trim for a cleaner production look.

---

## 🚀 How to Run the Project

### Prerequisites
- MySQL 8.0+ (window functions & CTEs required)
- Python 3.10+
- Power BI Desktop (Windows) with the custom visuals bundled in the `.pbix`

### 1. Clone

```bash
git clone https://github.com/sonamgupta21062003-cmyk/Amazon_Model.git
cd Amazon_Model
```

### 2. Build the database

```sql
CREATE DATABASE amazon_analysis;
USE amazon_analysis;
-- Import each CSV in data/raw/ into a table of the same name
-- (MySQL Workbench → Table Data Import Wizard).
-- TIP: import order_items.quantity as VARCHAR or clean the single bad value 'D' first.
```

Then run the scripts **in order**:

```text
sql/01_setup.sql  →  sql/02_silver_layer.sql  →  sql/03_gold_layer.sql
sql/04_advanced_business_analysis.sql  →  sql/05_inventory_seller_scorecard.sql
sql/06_sales_forecasting_prep.sql
```

> Apply the date-format fix from [Known Issues](#-known-issues--fixes-found-during-this-review) to the Silver script before running.

### 3. Run the Python notebook

```bash
python -m venv venv && source venv/bin/activate        # Windows: venv\Scripts\activate
pip install pandas numpy seaborn matplotlib scikit-learn statsmodels sqlalchemy mysql-connector-python jupyter
jupyter notebook notebooks/01_eda_and_modeling.ipynb
```

The notebook asks for your MySQL password with `getpass` (nothing is hard-coded). Update the export paths to `outputs/` before running the final cells.

### 4. Open the dashboard
Open `powerbi/Amazon.pbix` → *Home → Transform data → Data source settings* → re-point the sources to your local MySQL database / the CSVs in `outputs/` → **Refresh**.

---

## 📁 Project Structure

Recommended layout for the repository *(rename your current files as shown)*:

```text
Amazon_Model/
│
├── README.md
│
├── data/
│   └── raw/                                  # 10 source tables (CSV)
│       ├── customers.csv  orders.csv  order_items.csv  products.csv  category.csv
│       └── sellers.csv  payments.csv  shipping.csv  reviews.csv  inventory.csv
│
├── sql/
│   ├── 01_setup.sql                          # ← cleaning.sql (create DB)
│   ├── 02_silver_layer.sql                   # ← Silver Layer (Data Cleaning & Standardization).sql
│   ├── 03_gold_layer.sql                     # ← Build the Gold Layer (...).sql
│   ├── 04_advanced_business_analysis.sql     # ← Advanced SQL Business Analysis.sql
│   ├── 05_inventory_seller_scorecard.sql     # ← Final SQL Check (Inventory & Seller Scorecard).sql
│   └── 06_sales_forecasting_prep.sql         # ← Sales_forcasting.sql
│
├── notebooks/
│   └── 01_eda_and_modeling.ipynb             # ← python.ipynb (EDA + 3 ML tasks)
│
├── outputs/                                  # model predictions → Power BI
│   ├── sales_forecast_predictions.csv
│   ├── revenue_prediction_results.csv
│   └── customer_churn_predictions.csv
│
├── powerbi/
│   └── Amazon.pbix                           # 3-page dashboard
│
└── assets/                                   # README images
    ├── dashboard_*.png   monthly_net_revenue.png   category_profit.png
    ├── forecast_*.png    churn_model_evaluation.png   eda_*.png
```

---

## 🔮 Future Improvements

| Area | Next step | Expected benefit |
|---|---|---|
| **Data pipeline** | Fix date parsing, add automated data-quality tests (row counts, null checks, orphan checks) and schedule refresh | Trustworthy, repeatable pipeline |
| **Forecasting** | Rolling-origin cross-validation; add holiday/promotion regressors; try Prophet, LightGBM with proper features, and hierarchical forecasts by category | Beat the baseline meaningfully |
| **Churn** | Add behavioural/engagement features (sessions, cart activity, support tickets); use survival analysis; evaluate with PR-AUC and **uplift** modelling | Actionable retention targeting |
| **Revenue model** | Add price tier/discount features; try gradient boosting with target encoding; log-transform the target | Lower line-level error |
| **Inventory** | Link demand forecast to reorder points → automated stock-out alerts | Protect Electronics profit |
| **Segmentation** | RFM + K-Means customer segments with CLV | Targeted marketing |
| **NLP** | Sentiment/topic analysis on the 120K reviews | Quality & seller insights |
| **Dashboard** | Add an executive KPI page (revenue, margin, leakage, inventory risk) and row-level security | Decision-ready for leadership |
| **Deployment** | Streamlit/Power BI Service app; Dockerised pipeline | Live demo for recruiters |

---

## 🧠 Skills Demonstrated

<table>
<tr>
<td align="center" width="25%"><h3>🗄️ SQL</h3>CTEs · Window functions<br/>(<code>LAG</code>, <code>DENSE_RANK</code>, <code>ROW_NUMBER</code>)<br/>Views · Conditional aggregation</td>
<td align="center" width="25%"><h3>🐍 Python</h3>pandas · NumPy · seaborn<br/>scikit-learn · statsmodels<br/>Pipelines · Feature engineering</td>
<td align="center" width="25%"><h3>🤖 ML</h3>SARIMA · Random Forest<br/>Gradient Boosting · SVR<br/>Logistic Regression</td>
<td align="center" width="25%"><h3>📊 BI</h3>Power BI · DAX<br/>Custom visuals · Drill-down<br/>Dashboard design</td>
</tr>
<tr>
<td align="center"><h3>🧱 Data Modelling</h3>Medallion architecture<br/>Fact-table design<br/>No-fan-out joins</td>
<td align="center"><h3>✅ Data Quality</h3>Deduplication · Validation<br/>Outlier tracing<br/>Formula proof on 180K rows</td>
<td align="center"><h3>⚖️ Evaluation</h3>Baselines · Leakage control<br/>Majority-class check<br/>Overfit check</td>
<td align="center"><h3>💼 Business Thinking</h3>Insights → Actions<br/>Risk sizing<br/>Honest limitations</td>
</tr>
</table>


| Skill | Where to see it |
|---|---|
| Advanced SQL (CTEs, `LAG`, `DENSE_RANK`, `ROW_NUMBER`, conditional aggregation) | `sql/02–05` |
| Data modelling (medallion architecture, fact table design, no-fan-out joins) | Silver/Gold layers |
| Data quality & validation | Duplicate handling, revenue-formula proof, outlier tracing |
| Feature engineering | Lags/rolling stats, RFM, leakage-safe cutoff |
| Time-series forecasting | SARIMA, walk-forward evaluation, baselines |
| Machine learning | Pipelines, class imbalance, model comparison, feature importance |
| Model evaluation honesty | Baselines, majority-class check, overfit check |
| BI & DAX | 3-page Power BI report, custom visuals, KPI measures |
| Business storytelling | Insights → recommendations → limitations |

---

## 🎤 Interview Talking Points

1. **"Walk me through the architecture."** Bronze (raw) → Silver (clean, deduped, typed) → Gold (joined fact + feature store) → Python/Power BI. Cleaning once means every downstream consumer agrees on the numbers.
2. **"What was the trickiest data problem?"** Discovering that `discount` is an *absolute amount*: my first revenue formula matched 108K rows; the corrected one matched all 180K.
3. **"Did your ML work?"** Mixed, and I'll say so: line-item revenue regression cut error by ~53% versus a mean baseline, but the forecast only marginally beat a 7-day average, and the churn model's ROC-AUC (~0.59) is too weak to deploy.
4. **"How did you avoid leakage?"** Time-ordered split for forecasting with all lags `shift(1)`'d; churn features built strictly before a cutoff date with the label from the 90 days after.
5. **"What would you do with these insights?"** Prioritise Electronics replenishment (50% of profit, ~59% of its stock at or below reorder level), then attack the 15% cancellation/return leakage.
6. **"What would you change?"** Fix the date-format bug in the Silver views, add automated data tests, and enrich churn with behavioural data.

---

## 👤 About / Contact

**Sonam Gupta** · Data Analytics | SQL | Python | Power BI

📧 `your.email@example.com` · 💼 [LinkedIn](https://www.linkedin.com/in/your-profile) · 🐙 [GitHub](https://github.com/sonamgupta21062003-cmyk)

⭐ If you found this project useful, please star the repo!

<sub>Dataset is for educational/portfolio purposes and is not affiliated with Amazon.</sub>
