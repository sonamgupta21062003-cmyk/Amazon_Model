# 🛒 Amazon E-Commerce Analytics & Machine Learning Platform


##  Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Statsmodels-3B5526?style=for-the-badge&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
</p>
##  Project Highlights

| Component                 | Implementation                                                   |
| ------------------------- | ---------------------------------------------------------------- |
| **Data Engineering**      | 10 relational tables, SQL Medallion Architecture                 |
| **SQL Analytics**         | Advanced joins, CTEs, window functions, business queries         |
| **Data Analysis**         | Data cleaning, EDA, statistical analysis, validation             |
| **Machine Learning**      | Revenue Prediction, Customer Churn, Sales Forecasting            |
| **Business Intelligence** | Interactive 3-page Power BI dashboard                            |
| **Business Strategy**     | KPI analysis, profitability insights, actionable recommendations |

## 🎯 Key Business Outcomes

- **₹2.74B** — Net Revenue
- **₹1.45B** — Net Profit
- **51,026** — Successful Orders
- **180,000** — Analysed Order Items
- **3** — Machine Learning Use Cases
- **3** — Interactive Power BI Dashboard Pages

##  What Makes This Project Valuable?

This project demonstrates the complete analytics lifecycle, from transforming raw relational data into structured analytical models to developing predictive solutions and communicating findings through business-focused dashboards.

It focuses on:

- Identifying revenue and profitability drivers.
- Analysing customer purchasing patterns and churn risk.
- Forecasting future sales performance.
- Evaluating inventory and delivery-related risks.
- Translating analytical findings into actionable business recommendations.

##  Project Focus

**Data Analytics | Advanced SQL | Python | Machine Learning | Power BI | Business Intelligence**

*Built to demonstrate practical analytical thinking, technical problem-solving, predictive modelling, and business-oriented decision-making.*

<div align="center">

#  Amazon E-Commerce Analytics

### From raw tables to decisions: SQL Medallion Pipeline · Machine Learning · Power BI

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

**Sales forecasting · Customer churn prediction · Revenue prediction**

<sub>Independent portfolio project built on an Amazon-style e-commerce dataset. Not affiliated with or endorsed by Amazon.</sub>

</div>

---

##  Project Overview

This project takes a raw e-commerce database (15,000 customers, 60,000 orders, 180,000 order items, Jan 2022 – Jun 2026) and turns it into a complete analytics workflow. Messy MySQL tables are cleaned into a **Silver layer**, joined into analysis-ready **Gold views**, explored in Python, and used to train three machine-learning models. The model outputs are then published as a three-page **Power BI** report.

The goal was to answer the questions a business team actually asks: *How much will we sell? Which customers are slipping away? What drives the value of an order?* The project also documents where the models are strong, where they are weak, and why.

---

##  Technology Stack

| Layer | Tools |
|---|---|
| **Database & transformation** | MySQL 8 (views, CTEs, window functions: `ROW_NUMBER`, `LAG`, `DENSE_RANK`) |
| **Analysis & EDA** | Python, Pandas, NumPy, Matplotlib, Seaborn |
| **Machine learning** | scikit-learn (Random Forest, Gradient Boosting, SVR, Logistic Regression, Pipelines), statsmodels (SARIMAX) |
| **Connectivity** | SQLAlchemy, mysql-connector-python |
| **Visualisation** | Power BI (3-page interactive report) |
| **Environment** | Jupyter Notebook |

---

## 🎯 Key Business Outcomes

| Metric | Value |
|---|---|
| Orders / order items / customers | **60,000 / 180,000 / 15,000** |
| Gross order value (all statuses) | **₹3.22 bn** |
| Gross profit (revenue − COGS) | **₹1.71 bn** |
| Orders delivered | **59.8%** of order items |
| Returned + cancelled | **15.0%** of order items (10.1% + 4.9%) |
| Daily sales forecast error (WAPE) | **15.56%** (MAE ≈ ₹681 K per day) |
| Revenue-prediction model (R²) | **0.64** (MAE ₹9.2 K vs ₹19.6 K for a mean-only baseline) |
| Churn rate (no delivered order in 90 days) | **73.8%** of customers with purchase history |
| Churn model ROC-AUC | **0.58** (weak signal, see [limitations](#-limitations--future-improvements)) |

---

##  Business Problems

1. **Growth tracking:** How are revenue and profit changing month over month?
2. **Product performance:** Which products are the most profitable in each category?
3. **Logistics impact:** Does late delivery lead to more returns?
4. **Supply risk:** Which products are out of stock or below their reorder level?
5. **Seller quality:** Which sellers generate the most profit, and how reliable is their delivery?
6. **Demand planning:** How much revenue should we expect each day?
7. **Retention:** Which customers are likely to stop buying?
8. **Order value:** What drives the revenue of an individual order item?

---

##  Project Architecture

```mermaid
flowchart LR
    A[(Raw MySQL tables<br/>customers, orders, order_items,<br/>products, sellers, shipping,<br/>payments, reviews, inventory)] --> B[Silver layer<br/>7 cleaned views]
    B --> C[Gold layer<br/>gold_sales_fact<br/>gold_customer_ml_features]
    C --> D[SQL business analysis<br/>MoM growth, rankings,<br/>seller and inventory scorecards]
    C --> E[Python EDA<br/>Pandas, Seaborn]
    E --> F[Machine learning<br/>SARIMA forecast<br/>Churn classifier<br/>Revenue regressor]
    F --> G[Prediction CSVs]
    G --> H[Power BI report<br/>3 pages]
    D --> H
```

**Medallion approach**

| Layer | Purpose | Objects |
|---|---|---|
| **Bronze** | Raw tables exactly as loaded | `customers`, `orders`, `order_items`, `products`, `category`, `sellers`, `shipping`, `payments`, `reviews`, `inventory` |
| **Silver** | Cleaned, de-duplicated, correctly typed | `silver_orders`, `silver_customers`, `silver_products`, `silver_sellers`, `silver_shipping`, `silver_payment`, `silver_reviews` |
| **Gold** | Business-ready, joined | `gold_sales_fact` (item-level fact table), `gold_customer_ml_features` (one row per customer) |

---

##  Data Analysis & SQL

### Silver layer: cleaning and standardisation

| Problem in raw data | Fix applied |
|---|---|
| Duplicate orders (60,756 raw rows for 60,000 orders) | `ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY order_date DESC)`, keep `rn = 1` |
| Duplicate shipping and payment records per order | Same pattern, keeping the latest `shipping_id` / `payment_id` |
| Dates and numbers stored as text | `CAST` / `STR_TO_DATE` to `DATETIME`, `DATE`, `DECIMAL(12,2)` |
| Stray whitespace in text fields | `TRIM()` on names, cities, states, statuses |
| `'TRUE'/'FALSE'` strings | Converted to `1/0` flags (`is_prime`, `is_verified_seller`, `is_verified_purchase`) |
| Missing categories | `COALESCE(category_name, 'uncategorized')` |
| NULL keys | Rows without an ID filtered out |

**Feature engineering inside SQL**

- `delivery_delay_days` = actual − estimated delivery date; `is_late_delivery` flag
- `unit_margin` = list price − cost price
- `item_cogs` = cost price × quantity; `item_net_profit` = item revenue − COGS

### Gold layer

- **`gold_sales_fact`**: one row per order item (180,000 rows), joining orders, customers, products, categories, sellers, shipping and payments through `LEFT JOIN`s so no order item is lost.
- **`gold_customer_ml_features`**: one row per customer (15,000 rows) with order counts, spend, profit, average item value, discount, cancel/return rate, delivery delay, late-delivery rate, review count and average rating.
- An orphan check (`order_items` without a matching order) is included to validate join integrity.

### Business queries

| Query | Technique | Question answered |
|---|---|---|
| Month-over-month revenue and profit growth | CTE + `LAG()` + `NULLIF` | How is the business trending? |
| Top 3 most profitable products per category | `DENSE_RANK() OVER (PARTITION BY category …)` | Where does profit come from? |
| Late delivery vs returns | Conditional aggregation | Does logistics hurt customers? |
| Inventory stock-out risk | `CASE` on stock vs reorder level | What must be reordered now? |
| Seller scorecard | Revenue, profit, late-delivery % per seller | Which sellers are best? |
| Daily revenue extraction for forecasting | Join to de-duplicated `orders` | Input for the forecasting model |

### Python EDA highlights

- **Integrity checks:** zero duplicate rows; `order_item_id` and `customer_id` are unique; fully-empty columns dropped.
- **Revenue formula validated:** `item_revenue = quantity × unit_price − discount` matched on **180,000 / 180,000** rows. This showed that `discount` is an **amount, not a percentage**.
- **Distributions:** price, revenue and profit are strongly right-skewed (median item revenue ₹5,856 vs mean ₹17,887); outliers were quantified with the IQR method and the largest customers were traced back to their transactions.
- **Correlations:** revenue ↔ profit 0.98, revenue ↔ COGS 0.96, unit price ↔ revenue 0.85. Shipping cost (0.00) and seller rating (−0.01) show almost no linear link to revenue.
- **Mix:**

| Dimension | Finding |
|---|---|
| Order status | Delivered 59.8% · Shipped 15.2% · Returned 10.1% · Pending 10.0% · Cancelled 4.9% |
| Payment | UPI is the top method (32.0%); 88.3% of payments completed |
| Customers | 35.0% Prime; gender split almost even (50.2% F / 49.8% M) |
| Geography | Maharashtra (13.3%), Gujarat (10.2%) and Uttar Pradesh (10.1%) lead |
| Sellers | 82.1% of records involve verified sellers |

**1. Categorical distributions** (order status, category, payment, delivery, courier)

<img width="980" height="597" alt="image" src="https://github.com/user-attachments/assets/f43b710f-c346-4c62-bff6-683e1d202097" />


- Most order items are **Delivered**; Shipped is the next largest group, and Returned, Pending and Cancelled are each a small slice. About 88% of payments are *Completed*.
- **Electronics** is the largest category (~11.9 K items, 6.6%), followed by Fashion and Mobile Accessories; the remaining categories sit in a narrow 5.6 K to 8.4 K band.
- **UPI** is the leading payment method, ahead of credit and debit cards.
- All **seven couriers carry almost identical volume** (~25–26 K items each), so courier comparisons are fair and no single courier dominates delivery.

**2. Distribution of price, revenue, profit and discount**

<img width="1006" height="591" alt="image" src="https://github.com/user-attachments/assets/eea43aab-7049-4b23-a8e1-e5c9c87ba6a6" />


- All four fields are **heavily right-skewed**: most items are low-value, with a long tail of expensive products (unit price up to ~₹150 K, item revenue up to ~₹596 K).
- At least half of all items carry **no discount**; a few have very large ones.
- *Why it matters:* averages are pulled up by a small number of big orders, so the analysis uses medians and outlier checks, and tree-based models (which cope with skew) were preferred over linear ones.

**3. Correlation heatmap for sales features**

<img width="1177" height="830" alt="image" src="https://github.com/user-attachments/assets/1bbad3ac-0434-407a-8bbd-589865130e28" />


- Revenue, COGS and profit move together (revenue ↔ profit **0.98**, revenue ↔ COGS **0.96**), and **unit price** is the main driver of revenue (**0.85**); quantity matters much less (0.25).
- **Shipping cost and seller rating have essentially zero correlation** with revenue, so they are unlikely to help predict order value.
- The same check on customers showed that **age and Prime status are uncorrelated with spend and order behaviour**, which explains why the demographics-only churn model barely beat chance (ROC-AUC 0.54).


## 🤖 Machine Learning Results

All three models read from the Gold layer and export their predictions to CSV for Power BI.

### 1) Daily sales forecasting

**Setup:** daily revenue (Jan 2022 – Jun 2026, 1,639 days) with calendar features, lags (1/7/14/28), and rolling means/std built from *previous* days only. Chronological 80/20 split: 1,288 training days, **323 test days (9 Aug 2025 – 27 Jun 2026)**.

| Model | MAE | RMSE | MAPE | WAPE |
|---|---:|---:|---:|---:|
| Baseline: 7-day moving average | 689,096 | 889,698 | 16.73% | 15.74% |
| Seasonal naive (same weekday last week) | 910,381 | 1,170,890 | 22.01% | 20.80% |
| Random Forest | 1,617,276 | 2,087,244 | 32.16% | 36.95% |
| Gradient Boosting | 1,528,143 | 1,986,675 | 30.39% | 34.91% |
| SVR | 2,392,766 | 2,973,555 | 48.20% | 54.67% |
| **SARIMA (1,0,1)(1,0,1,7), walk-forward** | **681,010** | **888,065** | **15.95%** | **15.56%** |

- SARIMA orders were compared on a validation split, then evaluated **walk-forward** (one day ahead, refreshed with each actual).
- Total forecast over the test window: **₹1.35 bn vs ₹1.41 bn actual (−4.6%)**.
- ⚠️ **Honest reading:** SARIMA beats the 7-day moving-average baseline by only ~1% on MAE. The tree-based and SVR models did worse because revenue is trending upward and they cannot predict beyond the range seen in training.
- <img width="433" height="317" alt="image" src="https://github.com/user-attachments/assets/309f1781-5083-4f5c-ad43-4c99fb681ead" />
<img width="1716" height="700" alt="image" src="https://github.com/user-attachments/assets/ad613784-db39-4210-9df3-0843b560242e" />
<img width="1712" height="605" alt="image" src="https://github.com/user-attachments/assets/76cc73aa-a8ff-4451-9c95-b6e162873bc1" />


### 2) Customer churn classification

**Definition:** a customer has churned if they made **no delivered purchase in the last 90 days** of the data (cut-off 29 Mar 2026, data end 27 Jun 2026). Features are computed only from orders **before** the cut-off, which prevents label leakage.

**How the model evolved**

| Step | Customers | Best model | ROC-AUC |
|---|---:|---|---:|
| Demographics only (gender, age, Prime, city, state) | 15,000 | Logistic Regression | 0.536 |
| + behavioural features (orders, spend, recency, cancel/return rate) | 15,000 | Logistic Regression | 0.621 |
| Restricted to customers with ≥ 1 prior delivered order | 12,651 | see below | ≈ 0.58–0.59 |

**Final comparison (12,651 customers, 2,531 in the test set)**

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 56.70% | 78.79% | 56.51% | 65.81% | 0.5925 |
| **Random Forest** (exported) | 68.00% | 76.49% | 81.74% | 79.03% | 0.5841 |
| Gradient Boosting | 74.00% | 74.33% | 98.93% | 84.88% | 0.5861 |

- **Random Forest** predictions were exported. Gradient Boosting's 98.9% recall comes from labelling almost every customer as churned, so its higher F1 is not a real improvement.
- Confusion matrix (Random Forest, test set): TN 195 · FP 469 · FN 341 · TP 1,526.
- **Top drivers:** `recency_days` (25.6%), `total_spend` (18.5%), `avg_order_value` (18.2%), `age` (13.6%).

  <img width="642" height="318" alt="image" src="https://github.com/user-attachments/assets/55583573-740f-4b2f-98f7-b4f2e4a8e697" />


### 3) Order-item revenue prediction

**Target:** `item_revenue`. **Features:** customer gender/age/Prime, city, state, category, brand, seller rating, verified seller, payment method, courier. Quantity, price and discount are **excluded on purpose**, since they would reveal the answer. Random 80/20 split (144,000 train / 36,000 test).

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Mean baseline | 19,592 | 38,681 | 0.00 |
| **Random Forest** (exported) | **9,156** | **23,353** | **0.636** |
| Gradient Boosting (Huber) | 10,428 | 28,321 | 0.464 |

- Random Forest train R² 0.71 vs test R² 0.64: a mild, acceptable gap.
- Aggregate prediction is close (**₹639.9 M predicted vs ₹644.3 M actual** on the test set), but **WAPE is 51.2%**, so individual item predictions are rough.
- **Top driver:** category (Electronics alone accounts for 58% of feature importance), then seller rating (13.7%).

<img width="545" height="265" alt="image" src="https://github.com/user-attachments/assets/863279ff-867d-4079-9c96-cf04bd0c03bb" />


## 📊 Power BI Dashboards

The report has three navigable pages with Year/Month and Gender slicers.

### Page 1: Sales Forecast
<img width="1912" height="851" alt="image" src="https://github.com/user-attachments/assets/7e4aca70-d910-4157-ba87-a407baca7f7b" />
<img width="1372" height="697" alt="image" src="https://github.com/user-attachments/assets/c3a520b9-12c6-43ab-a2fe-39ae6c9daae0" />


KPI cards for **actual revenue, forecast revenue, MAE and WAPE**, an actual-vs-predicted column chart that can be drilled from quarter to month, and a waterfall comparing forecast error across periods. Use it to see how closely the forecast tracks reality and in which periods it drifts.

### Page 2: Customer Churn
<img width="1332" height="712" alt="image" src="https://github.com/user-attachments/assets/a5093e70-beac-4f21-abd0-505bfca37756" />
<img width="1343" height="660" alt="image" src="https://github.com/user-attachments/assets/518de6c7-8b64-4504-99ea-bfd533c2dc9b" />



Customer-level KPIs with a gender slicer, an actual-vs-predicted churn comparison, and a confusion-matrix heat map of scored customers. Use it to see how many at-risk customers the model catches and how many it misses.

### Page 3: Revenue Prediction
<img width="1348" height="630" alt="image" src="https://github.com/user-attachments/assets/8fab0ba2-7abf-4a7a-a1b0-b4dd5aea1eb8" />


KPI cards for actual vs predicted revenue, variance, MAE and error %, a scatter plot of actual vs predicted revenue coloured by category, and a heat map of error by category. Use it to find categories where the model is least reliable.

---

## 💡 Business Insights & Recommendations

| # | Insight (from the data) | Recommendation |
|---|---|---|
| 1 | **Strong growth:** forecast-window revenue rose ~24% from Q4 2025 to Q1 2026 and ~30% from Q1 to Q2 2026 (order value). | Plan stock, staffing and logistics for continued growth, not a flat run-rate. |
| 2 | **The forecast lags the trend:** it under-predicted by 4.7% in Q1 2026 and **8.7% in Q2 2026**. | Treat the forecast as a conservative floor; retrain monthly and add a trend component. |
| 3 | **Weekday effect is small:** average daily revenue differs by only ~7% between the weakest and strongest weekday. | Don't rely on weekday timing for promotions; focus on category and customer targeting. |
| 4 | **Electronics dominates:** ~40% of test-set revenue and the biggest driver in the revenue model. | Protect Electronics stock and seller quality; build up the next-largest categories (Gaming, Jewelry, Furniture) to reduce concentration. |
| 5 | **15% of order items end as returns or cancellations**, and another 10% are still pending. | Run the late-delivery vs return query on the fixed Gold view, then fix the courier and seller causes first. |
| 6 | **Recency is the strongest churn signal.** Customers average only ~4 orders over 4.5 years. | Trigger win-back offers as customers approach 60–90 days of inactivity, and review whether a 90-day churn window suits such a long purchase cycle. |
| 7 | **Demand is concentrated:** three states account for ~33% of order items; UPI is the most-used payment method (32%). | Prioritise delivery speed and UPI/payment reliability in Maharashtra, Gujarat and Uttar Pradesh. |

---

## 📁 Project Structure

```
Amazon_Model/
├── README.md
├── requirements.txt
├── images/                                  # Dashboard screenshots
│   ├── 01_sales_forecast_dashboard.png
│   ├── 02_customer_churn_dashboard.png
│   └── 03_revenue_prediction_dashboard.png
├── sql/
│   ├── 01_database_setup.sql                # Create database, preview raw tables
│   ├── 02_silver_layer.sql                  # 7 cleaned and de-duplicated views
│   ├── 03_gold_layer.sql                    # gold_sales_fact, gold_customer_ml_features
│   ├── 04_advanced_business_analysis.sql    # MoM growth, top products, late-delivery impact
│   ├── 05_inventory_seller_scorecard.sql    # Stock-out risk, seller scorecard
│   └── 06_sales_forecasting_prep.sql        # Daily revenue extraction and date checks
├── notebooks/
│   └── amazon_eda_and_ml.ipynb              # EDA + forecasting + churn + revenue models
├── data/
│   └── predictions/
│       ├── sales_forecast_predictions.csv   # 323 test days
│       ├── customer_churn_predictions.csv   # 2,531 test customers
│       └── revenue_prediction_results.csv   # 36,000 test order items
└── powerbi/
    └── Amazon.pbix
```

---

## ▶️ How to Run the Project

**Prerequisites:** MySQL 8+, Python 3.10+, Power BI Desktop (Windows), Jupyter.

1. **Clone the repo**
   ```bash
   git clone https://github.com/sonamgupta21062003-cmyk/Amazon_Model.git
   cd Amazon_Model
   ```
2. **Install Python packages**
   ```bash
   pip install -r requirements.txt
   ```
3. **Load the raw data into MySQL.** Create the database and import the raw tables (`customers`, `orders`, `order_items`, `products`, `category`, `sellers`, `shipping`, `payments`, `reviews`, `inventory`) into it.
4. **Build the layers** by running the SQL files in order:
   ```
   sql/01_database_setup.sql  →  02_silver_layer.sql  →  03_gold_layer.sql
   ```
   Then run `04`, `05` and `06` for the business analysis.
5. **Run the notebook**
   ```bash
   jupyter notebook notebooks/amazon_eda_and_ml.ipynb
   ```
   It asks for your MySQL password (`getpass`) and connects to `127.0.0.1:3306`, database `amazon_analysis`.
   > The export cells at the end write CSVs to a hard-coded Windows path (`C:\Users\Dell\Desktop\amazon_generated_data`). Change `output_folder` to `data/predictions/` before running.
6. **Open the dashboard:** open `powerbi/Amazon.pbix` in Power BI Desktop and, if prompted, re-point the data sources to the CSVs in `data/predictions/`, then **Refresh**.

---

## ⚠️ Limitations & Future Improvements

### Limitations

- **Churn model is weak.** ROC-AUC is ~0.58. Because 73.8% of customers are labelled churned, a model that predicts *"everyone churns"* would already score 73.8% accuracy, higher than the exported Random Forest (68.0%). Use the churn *probabilities* for ranking, not the hard labels, and do not present the model as production-ready.
- **The data looks synthetic.** Cities, gender and many other fields are almost uniformly distributed, which limits how much real signal any model can find.
- **Forecast adds little over a simple baseline.** SARIMA improves MAE by about 1% over a 7-day moving average, and it under-predicts during fast growth (−8.7% in Q2 2026).
- **Forecast revenue is booked order value.** The daily series includes cancelled and returned orders; no status filter is applied.
- **Revenue model has a high item-level error** (WAPE 51%) and uses a random rather than time-based split.
- **Profit is a gross figure** (revenue − COGS). Shipping, returns and marketing costs are not deducted.
- **Date fields in the Gold views.** In the notebook run used for this project, the Gold views returned empty date-derived columns (`order_date`, `year_month_str`, `tenure_days`, `delivery_delay_days`), so the forecasting and churn pipelines read dates directly from the raw `orders` table. The month-over-month and late-delivery queries depend on those columns and should be re-validated after the date parsing is fixed.
- **Stored values are in INR (₹)** while some Power BI cards use a `$` format.

### Future improvements

- Fix date parsing in the Silver layer so the Gold views no longer need the raw-table workaround.
- Forecast with models that handle trend (Prophet, XGBoost/LightGBM on differenced or detrended revenue) and add holiday/promotion features.
- Re-define churn around each customer's own purchase cycle, then add calibrated probabilities, cross-validation and a precision-recall analysis.
- Move the revenue model to a time-based split and add price, quantity and discount for an order-value *estimator* use case.
- Automate the pipeline (scheduled SQL refresh, scripted model training) and add Power BI row-level security.

---

##  Author & Contact

**Sonam Gupta**
B.Sc. Computer Science (Honours) · Aspiring Data Analyst
Skills: SQL · Python · Power BI · Machine Learning · Excel

[![GitHub](https://img.shields.io/badge/GitHub-sonamgupta21062003--cmyk-181717?style=for-the-badge&logo=github)](https://github.com/sonamgupta21062003-cmyk)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sonam_Gupta-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/sonam-gupta-a5a9b6402)

⭐ If you found this project useful, consider giving the repository a star.

