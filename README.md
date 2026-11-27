# Amazon Analytics | Machine Learning-Powered Business Intelligence

> An end-to-end analytics portfolio project combining SQL data preparation, Python machine learning outputs, and interactive Power BI dashboards to examine sales forecasting, customer churn, and item-revenue prediction.

## Project at a glance

This Power BI report contains three focused analytical pages:

1. **Sales Forecasting** — evaluates historical forecast performance and highlights periods with large deviations.
2. **Customer Churn Analysis** — explores churn outcomes, model classifications, customer inactivity, and customer segments.
3. **Revenue Prediction** — compares actual and predicted item revenue and explores category, brand, and seller-level patterns.

The report is designed around business questions rather than a collection of unrelated charts. Page navigation connects the three dashboards, while page-specific slicers support focused exploration.

## Dashboard screenshots

### 1. Sales Forecasting

![Sales Forecasting dashboard overview](images/sales_forecast_overview.png)

![Sales Forecasting dashboard detail](images/sales_forecast_detail.png)

### 2. Customer Churn Analysis

![Customer Churn dashboard overview](images/customer_churn_overview.png)

![Customer Churn dashboard detail](images/customer_churn_detail.png)

### 3. Revenue Prediction

![Revenue Prediction dashboard overview](images/revenue_prediction_overview.png)

![Revenue Prediction dashboard detail](images/revenue_prediction_detail.png)

---

# 1. Sales Forecasting Dashboard

## Business question

**How closely do historical model predictions track actual revenue, and when should the business investigate forecast deviations?**

### KPI cards

| KPI | What it communicates | Business interpretation |
|---|---|---|
| Actual Revenue | Sum of `actual_revenue` in the selected evaluation period | Revenue recorded in the historical test period |
| Forecast Revenue | Sum of `predicted_revenue` in the selected evaluation period | Revenue estimated by the forecasting model |
| Forecast MAE | Mean absolute error | Typical absolute size of a daily forecast miss |
| Forecast WAPE | Sum of absolute errors divided by sum of actual revenue | Overall error relative to the actual revenue volume |

The overview screenshot displays approximately **₹1.41bn actual revenue**, **₹1.35bn forecast revenue**, **₹681.01K MAE**, and **15.56% WAPE** with the shown filter state. These are report values for that view; slicers can change them.

### Visual 1 — Actual vs. predicted revenue by forecast date

- **Visual:** Interactive clustered column comparison with date drill-down.
- **X-axis:** `forecast_date` (the visual is shown at an aggregated time level and supports date drill-down).
- **Values:** Sum of `actual_revenue`; Sum of `predicted_revenue`.
- **Business question:** During which periods did the forecast track actual revenue, and where did it diverge?
- **Business interpretation:** Similar bar heights indicate closer aggregate alignment for that period. A visible gap signals a period to investigate.
- **Action:** Drill from year/quarter/month into the relevant period and review operational or demand changes before adjusting plans.

### Visual 2 — Forecast MAE performance bridge / comparison

- **Visual:** Zebra BI-style performance comparison shown beside the revenue trend.
- **Displayed metric:** Forecast MAE.
- **Business question:** How large is the typical forecast miss, and how does the displayed performance compare across the selected period?
- **Business interpretation:** MAE is expressed in revenue units, so it communicates the typical absolute size of an error rather than a percentage.
- **Action:** Track MAE alongside WAPE; use both absolute and relative error to understand forecast quality.

### Visual 3 — Actual revenue and predicted revenue by year

- **Visual:** Advanced year-level comparison chart with average reference line and variance labels.
- **Category:** Year derived from `forecast_date`.
- **Values:** Actual revenue and predicted revenue.
- **Business question:** Does the model's aggregate estimate align with actual revenue at the yearly level?
- **Business interpretation:** Compare the two series and inspect the displayed gap for each year. The average reference line provides additional context for the selected years.
- **Action:** Investigate years with larger gaps; do not infer a future trend from this historical test comparison alone.

### Visual 4 — Forecast records table

- **Visual:** Interactive detail table.
- **Fields shown:** Year, Quarter, Month, Day, Sum of `actual_revenue`, Sum of `absolute_error`, and predicted revenue where visible.
- **Business question:** Which individual dates contribute to the larger aggregate errors?
- **Business interpretation:** The table provides the record-level detail behind the aggregated charts.
- **Action:** Sort by `absolute_error` descending and investigate the largest misses.

### Visual 5 — Revenue flow by year

- **Visual:** Flow / Sankey-style comparison visual.
- **Category:** Year.
- **Measures:** Actual revenue, absolute error, predicted revenue.
- **Business question:** How do the actual, error, and predicted amounts compare across the displayed years?
- **Business interpretation:** The flow view is a compact way to compare the relative magnitude of the three measures; it should be read together with the underlying KPI values and not as a causal flow.
- **Action:** Use it as an executive comparison, then validate any apparent difference in the detailed table.

### Slicers and interactions

- `Year`
- `Month Name`
- Date hierarchy drill-down on the time-series comparison.
- Use the slicers to focus the KPI cards and relevant visuals on a selected time period.

### Forecasting methodology and limitation

The exported file contains **323 held-out test-period observations**, covering **2025-08-09 to 2026-06-27**. The final tuned SARIMA configuration was `(1,0,1) × (1,0,1,7)`. The reported test metrics are:

| Metric | Result |
|---|---:|
| MAE | ₹681,010.13 |
| RMSE | ₹888,065.33 |
| MAPE | 15.95% |
| WAPE | 15.56% |

**Important:** These are historical backtesting predictions over dates in the test set, not forecasts for dates after 2026-06-27. The report should therefore use wording such as *Historical Actual vs Forecast (Backtesting)* rather than implying that the chart is a future forecast.

### Business takeaway

The dashboard supports historical forecast evaluation, period-level variance investigation, and planning discussions. The 15.56% WAPE is an overall relative error measure for the test period; it does not mean the model is 84.44% accurate.

---

# 2. Customer Churn Analysis Dashboard

## Business question

**What does churn look like in the evaluated customer population, how do model classifications compare with observed outcomes, and which customer patterns deserve investigation?**

### KPI cards

| KPI | What it communicates | Business interpretation |
|---|---|---|
| Total Customers | Distinct customer count in the current report context | Size of the displayed customer population |
| Churn Rate % | Actual churners divided by evaluated customers | Observed churn proportion in the selected context |
| Predicted Churners | Count of customers classified as churn by the model | Number flagged by the model at the chosen classification threshold |
| Total Customer Spend | Sum of customer spend | Spend represented by the displayed customer population |

The walkthrough shows approximately **7K customers**, **13.48% churn rate**, **1K predicted churners**, and **₹1.61bn customer spend** in the displayed state. These are context-dependent report values, not universal dataset constants.

**Population validation required:** The exported churn prediction test file contains 2,531 rows, while the dashboard displays about 7K customers in the captured state. Before presenting the churn rate or predicted-churn count as model-test metrics, verify that the numerator and denominator come from the same test-population table and respond to the same filters. If the KPI uses the broader customer feature table, label it as overall customer-population context rather than test-set model performance.

### Visual 1 — Actual and predicted churn by churn status

- **Visual:** Clustered column comparison.
- **Category:** Churn status (0 = non-churn, 1 = churn, according to the encoded labels).
- **Values:** Actual churn and predicted churn counts/measures.
- **Business question:** How do observed churn outcomes compare with model classifications?
- **Business interpretation:** Differences between actual and predicted counts indicate classification mismatches. This aggregated chart does not show the type of error on its own.
- **Action:** Use the confusion matrix beside it to distinguish missed churners from customers incorrectly flagged as churn.

**Modeling / reporting check:** Because `actual_churn` and `predicted_churn` are binary flags, verify the visual's aggregation. For customer counts, use counts of customers by class or explicit measures rather than relying on an unexamined sum of flags.

### Visual 2 — Churn confusion matrix

- **Visual:** Heatmap / matrix.
- **Rows:** `actual_churn`.
- **Columns:** `predicted_churn` (verify the row/column orientation in the Power BI field wells).
- **Values:** Customer count.
- **Business question:** How many customers fall into each actual-versus-predicted outcome?
- **Business interpretation:** The four cells represent true negatives, false positives, false negatives, and true positives once row and column orientation is confirmed.
- **Action:** Pay particular attention to false negatives (actual churners missed by the model) and false positives (active customers incorrectly flagged).

The walkthrough shows cell counts **167, 771, 92, and 235**. Confirm the matrix orientation and filter context before assigning each number to a confusion-matrix category or using them to recalculate model metrics.

### Visual 3 — Churn probability distribution

- **Visual:** Distribution / histogram-style visual with mean and median reference markers.
- **Field:** `churn_probability`, grouped into bins.
- **Breakdown:** `actual_churn`.
- **Business question:** How are model scores distributed across observed churn outcomes?
- **Business interpretation:** A useful probability distribution should show whether churned and non-churned customers receive distinguishable score distributions.
- **Action:** Compare the two distributions and assess overlap. Strong overlap indicates limited separation.

**Reporting check:** The screenshot's visual title/axis appears to aggregate churn probability and customer count. For a statistically meaningful histogram, use probability bins on the X-axis and customer count on the Y-axis; do not sum probability values as if they were customer counts.

### Visual 4 — Recency vs. customer spend scatter plot

- **Visual:** Scatter plot with customer-level points and a trend line.
- **X-axis:** `recency_days` (shown as an aggregated field in the screenshot; configure at customer level if the intention is one point per customer).
- **Y-axis:** Customer spend.
- **Additional field:** `total_orders`.
- **Legend:** `actual_churn`.
- **Detail:** `customer_id`.
- **Business question:** Is customer inactivity associated with customer spend, and does the pattern differ for churned versus non-churned customers?
- **Business interpretation:** The displayed chart reports a weak negative relationship (approximately `r = -0.27`, `R² = 0.073` in the visible annotation). This indicates a modest association, not a strong predictive relationship or proof of causation.
- **Action:** Investigate high-spend customers with high recency individually; validate the pattern using customer-level points and appropriate aggregation.

### Visual 5 — Customer count and churn by gender

- **Visual:** Gender segment comparison.
- **Category:** Gender.
- **Measures:** Customer count and actual churn.
- **Business question:** Does the observed customer mix or churn differ across gender groups?
- **Business interpretation:** Compare churn rate, not just raw churn count, because segment sizes may differ.
- **Action:** Use the segment comparison as a diagnostic view. Do not infer that gender causes churn.

### Visual 6 — Customer-level prediction detail table

- **Visual:** Interactive table.
- **Fields visible:** `customer_id`, `actual_churn`, `predicted_churn`, `churn_probability`, `recency_days`.
- **Business question:** Which individual records explain the aggregate model results?
- **Business interpretation:** The table enables inspection of correctly and incorrectly classified customers and their activity recency.
- **Action:** Filter to false negatives or false positives after the confusion-matrix orientation is verified, then investigate customer history.

### Slicers and interactions

- `gender`
- Use visual selections to cross-filter other customer analysis visuals where the report interactions are enabled.
- Customer-level drill/filtering should use validated `customer_id` relationships.

### Churn model methodology and limitation

The churn label was defined as **no delivered purchase in the final 90 days of the dataset**, with the historical feature cutoff at **2026-03-29** and dataset end at **2026-06-27**. The modelling population was restricted to customers with at least one prior delivered order.

The corrected Random Forest evaluation metrics recorded during model development were:

| Metric | Result |
|---|---:|
| Accuracy | 68.00% |
| Precision | 76.49% |
| Recall | 81.74% |
| F1-score | 79.03% |
| ROC-AUC | 0.5841 |

**Important:** ROC-AUC of 0.5841 indicates weak ranking/separation ability. The model should be presented as an experimental classification exercise, not as a dependable production churn-risk engine. Its probability scores should not be treated as calibrated customer risk without further validation.

### Business takeaway

The strongest business use of this page is exploratory retention analysis: examine inactivity, spend, segment differences, and classification errors. The model's weak ROC-AUC should be clearly disclosed to recruiters and stakeholders. Honest model evaluation is part of the project, not a weakness to hide.

---

# 3. Revenue Prediction Dashboard

## Business question

**How closely do model estimates match item revenue, which categories and brands contribute to revenue, and where are prediction errors concentrated?**

### KPI cards

| KPI | What it communicates | Business interpretation |
|---|---|---|
| Revenue Actual | Sum of `actual_revenue` | Actual item revenue in the prediction test sample |
| Revenue Predicted | Sum of `predicted_revenue` | Model-estimated item revenue |
| Revenue Variance | Predicted revenue minus actual revenue | Direction and size of aggregate over/under-estimation |
| Revenue MAE | Mean absolute error | Typical absolute item-level prediction error |
| Revenue error % | Relative error measure | Overall error relative to actual revenue; label must match the formula |

The walkthrough's overview shows approximately **₹644.25M actual revenue**, **₹639.90M predicted revenue**, **−₹4.36M variance**, **₹9.16K MAE**, and **51.16% relative error** in the displayed state. Values can change with filters.

### Visual 1 — Actual vs. predicted revenue scatter plot

- **Visual:** Bubble/scatter plot with category/brand detail.
- **X-axis:** `actual_revenue`.
- **Y-axis:** `predicted_revenue`.
- **Grouping/legend:** `category_name` and brand detail as configured in the visual.
- **Tooltip:** Actual revenue, predicted revenue, absolute error, category, brand.
- **Business question:** How closely do item-level predictions align with actual revenue, and do errors vary across categories?
- **Business interpretation:** Points close to the ideal `y = x` line indicate closer predictions. Points above it indicate overprediction; points below it indicate underprediction.
- **Action:** Inspect outlying points and compare their category/brand attributes before proposing model improvements.

### Visual 2 — Revenue and prediction measures by category

- **Visual:** Heatmap-style category comparison.
- **Rows:** `category_name`.
- **Measures:** Sum of `actual_revenue`, sum of `predicted_revenue`, and sum of `absolute_error`.
- **Business question:** How do actual revenue, predicted revenue, and total absolute error vary by category?
- **Business interpretation:** This provides a compact category-level comparison. Since the displayed measures are sums, categories with larger transaction/revenue volume may naturally show larger total error.
- **Action:** Compare both total error and an average/relative error measure before deciding which category has the weakest model performance.

### Visual 3 — Revenue contribution by brand

- **Visual:** Donut chart.
- **Category:** `brand`.
- **Value:** Sum of `actual_revenue`.
- **Business question:** Which brands account for the largest share of actual revenue?
- **Business interpretation:** The displayed snapshot labels Sony at about **5.74%**, Bose **4.65%**, Realme **4.62%**, Samsung **4.53%**, OnePlus **4.46%**, and Others about **75.99%**. These shares are specific to the shown filter state.
- **Action:** Use the brand contribution view to identify high-contribution brands and then examine their category and prediction-error patterns.

### Visual 4 — Category-by-brand prediction error heatmap

- **Visual:** Matrix heatmap.
- **Rows:** `category_name`.
- **Columns:** `brand`.
- **Value:** Average `absolute_error` (confirm aggregation in the visual field well).
- **Business question:** Which category-brand combinations have larger average prediction errors?
- **Business interpretation:** Darker/higher-intensity cells identify combinations to inspect. Sparse combinations may reflect limited records rather than good model performance.
- **Action:** Check record counts alongside average error before drawing conclusions from a cell.

### Visual 5 — Actual vs. predicted revenue by category

- **Visual:** Horizontal clustered bar chart.
- **Category:** `category_name`.
- **Values:** Sum of `actual_revenue` and sum of `predicted_revenue`.
- **Business question:** Which categories contribute the most revenue, and how close are category-level estimates?
- **Business interpretation:** Similar bar lengths suggest aggregate alignment for a category. Large gaps indicate category-level bias.
- **Action:** Prioritize high-revenue categories with material gaps for deeper error analysis.

### Visual 6 — Seller-rating / Prime-segment scatter (requires field-well validation)

- **Visual:** Scatter plot with trend line.
- **Fields visible in the screenshot subtitle:** `seller_rating` and `is_prime`.
- **Axis labels visible in the screenshot:** `AVG Actual revenue` on the X-axis and `Sum of actual revenue` on the Y-axis.
- **Business question intended:** Explore how the selected seller-rating and Prime segments relate to revenue.
- **What the current visual actually shows:** It plots an average-revenue measure against a summed-revenue measure, with points segmented by seller rating and Prime status. It does **not** currently show seller rating directly on an axis.
- **Visible annotation:** The visual reports a weak positive correlation (approximately `r = 0.28`, `R² = 0.080`, `n = 298`) for the plotted measures in the displayed filter context.
- **Action before publishing:** Reconfigure the X-axis to `seller_rating` (or a clearly defined seller-rating measure), keep revenue on the Y-axis, use `is_prime` as the legend if that is the intended segmentation, and then re-check the correlation. Until corrected, describe this as an exploratory average-vs-total revenue scatter, not as proof that seller rating is associated with revenue.

### Visual 7 — Category and brand prediction detail

- **Visual:** Detailed table / matrix.
- **Fields:** `category_name`, `brand`, `actual_revenue`, `predicted_revenue`, `absolute_error`.
- **Business question:** Which records or combinations contribute to large prediction errors?
- **Business interpretation:** This is the audit view for the aggregated charts.
- **Action:** Sort by absolute error and inspect the largest deviations, while keeping the category and brand context visible.

### Revenue model methodology and limitation

The revenue target was `item_revenue`, defined in the source workflow as:

`quantity × unit_price − discount`

Those direct transaction inputs were excluded from the model features to avoid a trivial target reconstruction. The model therefore estimates revenue from available customer, product, seller, shipping, and payment context; it is not a replacement for calculating transaction revenue when quantity, price, and discount are known.

Recorded Random Forest test results:

| Metric | Result |
|---|---:|
| Test MAE | ₹9,156.12 |
| Test RMSE | ₹23,352.52 |
| Test R² | 0.6355 |
| Test WAPE | 51.16% |

**Important metric-label check:** The report screenshot labels the 51.16% KPI as **MAPE**, while the recorded model evaluation identifies 51.16% as **WAPE**. Confirm the DAX formula. If the measure is `SUM(absolute_error) / SUM(actual_revenue)`, label it **WAPE**, not MAPE. Do not publish the metric with an incorrect name.

### Business takeaway

The dashboard supports category/brand contribution analysis and model-error investigation. The R² of 0.6355 indicates moderate explained variation, while WAPE of 51.16% indicates substantial relative error. The model is experimental and should not be described as production-ready.

---

# Cross-dashboard design and navigation

- **Sales Forecast → Customer Churn → Revenue Prediction** page navigation.
- Keep slicers relevant to the page they belong to.
- Use consistent colours for actual, predicted, and error measures.
- Keep the reset bookmark separate from page-navigation bookmarks.
- Use descriptive titles and tooltips so a recruiter can understand each visual without a verbal explanation.
- Do not create relationships between the sales forecast and revenue prediction datasets merely because both contain revenue; they have different grains and purposes.
- The revenue prediction export does not contain `customer_id`, so it should not be joined directly to customer tables.
- Validate `customer_id` uniqueness and referential integrity before connecting the churn prediction output to customer feature/dimension tables.

# Data sources

| Source | Role in the report |
|---|---|
| `sales_forecast_predictions.csv` | Historical actuals, SARIMA predictions, and forecast errors |
| `customer_churn_predictions.csv` | Actual churn, predicted churn, and churn probabilities |
| `gold_customer_ml_features` | Customer-level modelling features for churn exploration |
| `silver_customers` | Customer descriptive attributes |
| `revenue_prediction_results.csv` | Actual item revenue, predicted item revenue, errors, and contextual features |

# What this project demonstrates

- Translating three business problems into separate analytical dashboards.
- Evaluating forecasting and supervised-learning models with appropriate metrics.
- Designing interactive Power BI reports with drill-downs, slicers, scorecards, heatmaps, scatter plots, and detail tables.
- Connecting SQL-prepared customer data to exported Python model results where keys and grain permit.
- Interpreting model performance honestly, including limitations and metric-definition checks.
- Turning visual patterns into investigation questions and practical business actions.

## Reproducibility and validation checklist

Before publishing or sharing the report:

- [ ] Confirm all CSV exports are the final model outputs.
- [ ] Verify the sales forecast date range and the 323-row test set.
- [ ] Confirm the revenue error KPI is labelled WAPE or MAPE according to its actual formula.
- [ ] Verify churn confusion-matrix row/column orientation.
- [ ] Use customer counts rather than sums of binary flags where the intended metric is count.
- [ ] Confirm churn probability histogram uses probability bins and customer counts.
- [ ] Validate customer-key relationships and cardinality.
- [ ] Test every slicer, page-navigation button, and reset bookmark.
- [ ] Check that all visuals respond correctly to filter selections.
- [ ] Include the model limitations when presenting the project.

---

*This README documents the dashboard visuals and values visible in the supplied walkthrough. Values shown in screenshots are filter-context dependent. Interpretations are intentionally framed as exploratory findings unless the underlying data and model evaluation establish a stronger conclusion.*
