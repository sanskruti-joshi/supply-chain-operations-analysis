# Supply Chain & Operations Intelligence
## Delivery Performance and Business Overview

**Tools:** PostgreSQL · SQL · Microsoft Power BI · DAX  
**Current dashboard scope:** Executive Overview and Delivery Performance Analysis

## 1. Project Overview

This project analyses order, delivery, product-demand, and customer-purchasing data to identify operational patterns relevant to supply chain performance. SQL is used for data preparation, validation, and analytical calculations; Power BI communicates the findings through an interactive report.

The analysis addresses questions including:
- How frequently are orders delivered late, and how does this vary by shipping mode and geography?
- How closely does actual shipping duration match the scheduled duration?
- How does delivery performance vary over time?
- How concentrated is product demand across the product range?
- What do repeat-purchase and order-frequency patterns reveal about customer purchasing behaviour?

The current dashboard contains two completed pages. Product-demand and customer-analytics pages remain planned work and are not represented as completed dashboard deliverables.

## 2. Dataset and Analytical Scope

The relational dataset is stored in PostgreSQL.

| Dataset component | Records | Analytical grain |
|---|---:|---|
| Customers | 20,652 | Customer |
| Products | 118 | Product |
| Orders | 65,752 | Order |
| Order items | 180,519 | Order item |
| Categories | 51 | Category |
| Departments | 11 | Department |

Delivery analysis is performed at **one row per order**. Order-item records are not joined into the delivery-level analysis, preventing duplicated order counts. The Power BI reporting datasets retain appropriate grains: shipping mode, individual order, product, and customer.

## 3. Analytical Methodology

### 3.1 Data preparation and validation

SQL was used to profile and prepare the relational data, perform data-quality checks, derive analytical fields, and create reusable reporting views. Key outputs were validated against the underlying order and order-item records.

The order-level delivery dataset includes delivery status, order date, market, region, actual shipping duration, scheduled shipping duration, and the late-delivery-risk indicator.

### 3.2 Delivery performance measurement

\[
\text{Late Delivery Rate} =
\frac{\text{Late Orders}}{\text{Orders with a recorded delivery status}}
\]

Missing delivery statuses are excluded from the denominator. Canceled orders remain in the denominator because they have a recorded status, but are reported separately and are not counted as late deliveries.

### 3.3 Shipping-duration analysis

\[
\text{Shipping-Duration Variance} =
\text{Actual Shipping Days} - \text{Scheduled Shipping Days}
\]

- Negative variance: actual shipping took fewer days than scheduled.
- Zero variance: actual and scheduled durations matched.
- Positive variance: actual shipping took longer than scheduled.

The analysis examines the distribution of variance and the cumulative share of orders across one-day variance intervals.

### 3.4 Comparative and time-based analysis

Regional performance is compared using both late-delivery rates and order volumes. Dynamic ranking and a selected-market benchmark support comparisons within the current filter context.

Monthly delivery rates are grouped by **order date**, not shipping date or delivery date. A weighted three-month rolling rate is displayed alongside the monthly rate.

### 3.5 Product and customer analysis

The wider SQL analysis also includes:
- **ABC demand classification:** products classified by cumulative contribution to total unit demand.
- **Customer purchasing analysis:** order frequency, repeat purchasing, recency, and demand concentration.

These findings provide project context, while their dedicated Power BI pages remain future work.

---

## 4. Page 1 — Executive Overview

The Executive Overview consolidates high-level indicators across delivery, product demand, and customer purchasing.

### 4.1 Executive indicators

| Indicator | Result |
|---|---:|
| Total orders | 65,752 |
| Late-delivery rate | 54.82% |
| Total units demanded | 384,079 |
| Products | 118 |
| Customers | 20,652 |
| Repeat-purchase customers | 11,768 |

### 4.2 Delivery outcomes by shipping mode

| Shipping mode | Orders | Late orders | Late-delivery rate |
|---|---:|---:|---:|
| First Class | 10,079 | 9,602 | 95.27% |
| Second Class | 12,778 | 9,803 | 76.72% |
| Same Day | 3,571 | 1,648 | 46.15% |
| Standard Class | 39,324 | 14,995 | 38.13% |

First Class has the highest observed late-delivery rate, while Standard Class has the lowest. These are descriptive comparisons; the available analysis does not establish that shipping mode itself causes the delivery outcome.

### 4.3 Product demand concentration

| ABC class | Number of products | Share of unit demand |
|---|---:|---:|
| A | 7 | 78.74% |
| B | 38 | 16.06% |
| C | 73 | 5.19% |

Only 7 of 118 products fall into Class A, yet they contribute 78.74% of total unit demand. This indicates a highly concentrated demand distribution and provides a basis for prioritising further product-level investigation.

ABC classification is based on unit demand, not revenue, profitability, stock availability, or service criticality.

### 4.4 Customer purchasing patterns

| Customer measure | Result |
|---|---:|
| Total customers | 20,652 |
| Customers with repeat orders | 11,768 |
| Customers with exactly one order | 8,884 |
| Average units per customer | Approximately 18.60 |

Approximately 57.0% of customers placed more than one order, while 43.0% placed exactly one order. These figures describe observed order frequency; they should not be interpreted as a churn rate or evidence of customer loyalty.

---

## 5. Page 2 — Delivery Performance Analysis

This page investigates delivery outcomes in greater detail through regional comparisons, shipping-duration variance, monthly late-delivery trends, and a comparison of actual versus scheduled shipping duration.

### 5.1 Regional delivery performance

Regional performance is assessed using late-delivery rate, late-order count, total order volume, and a dynamic rank. A market slicer allows the comparison to be examined within a selected market. The accompanying gauge displays the weighted late-delivery benchmark for that market.

Selected results from the full dataset:

| Region | Orders | Late orders | Late-delivery rate |
|---|---:|---:|---:|
| Central Africa | 556 | 320 | 57.55% |
| East Africa | 613 | 348 | 56.77% |
| South of USA | 1,345 | 753 | 55.99% |
| West Asia | 2,022 | 1,132 | 55.98% |
| Canada | 309 | 153 | 49.51% |

**Interpretation**
- Central Africa has the highest reported regional rate, at 57.55%.
- Canada has the lowest reported rate, at 49.51%, but this is based on only 309 orders.
- Regional percentages should be read alongside order volumes. Rates from smaller groups are more sensitive to a relatively small number of orders.
- Market-level rates are much closer together: 54.13% to 55.30%, a spread of 1.17 percentage points.

These comparisons do not control for shipping mode, order mix, or other possible explanatory factors.

### 5.2 Shipping-duration variance distribution

The distribution chart groups orders into one-day shipping-duration variance intervals and overlays the cumulative share of orders.

| Variance interval start | Orders | Cumulative share |
|---:|---:|---:|
| -2 | 7,910 | 12.03% |
| -1 | 7,877 | 24.01% |
| 0 | 12,267 | 42.67% |
| 1 | 22,120 | 76.31% |
| 2 | 10,461 | 92.22% |
| 3 | 2,553 | 96.10% |
| 4 | 2,564 | 100.00% |

The largest bin is the interval starting at +1 day, containing 22,120 orders (33.64% of all orders). The cumulative share reaches 76.31% by the end of this interval and 92.22% by the end of the interval starting at +2 days.

The distribution is concentrated on the positive side of the variance scale, consistent with the overall finding that more orders took longer than scheduled than matched or beat their scheduled duration. Bin values represent interval starts, not exact individual variance values.

### 5.3 Monthly late-delivery trend

Monthly late-delivery rates are grouped by `order_date`. The chart displays the monthly rate alongside a weighted three-month rolling rate, with order counts and late-order counts available for context.

Across 37 months from January 2015 through January 2018:
- Lowest observed monthly late-delivery rate: **52.45%** in July 2016.
- Highest observed monthly late-delivery rate: **57.28%** in June 2016.
- Range: **4.83 percentage points**.

The monthly series shows variation, but this range alone does not establish a persistent upward or downward trend, seasonality, or a cause of delivery delays. Since grouping uses order date, this should not be described as a trend by shipping date or delivery date.

### 5.4 Actual versus scheduled shipping duration

The comparison visual examines average actual shipping duration against scheduled duration across scheduled-duration groups. Overall results provide the reference point for interpreting the grouped comparison.

| Measure | Result |
|---|---:|
| Orders with valid actual and scheduled durations | 65,752 |
| Average actual shipping duration | 3.5009 days |
| Average scheduled shipping duration | 2.9342 days |
| Average variance | +0.5667 days |

| Duration outcome | Orders | Share of orders |
|---|---:|---:|
| Actual duration exceeded schedule | 37,698 | 57.33% |
| Actual duration matched schedule | 12,267 | 18.66% |
| Actual duration was below schedule | 15,787 | 24.01% |

Actual shipping duration was, on average, approximately 0.57 days longer than scheduled. More than half of orders (57.33%) exceeded their scheduled duration, while 24.01% took fewer days than scheduled and 18.66% matched the schedule.

The grouped comparison is descriptive; it does not explain why the differences occur.

### 5.5 Delivery-risk indicator alignment

The available `late_delivery_risk` field was compared with observed delivery status as a descriptive consistency check.

| Risk indicator | Observed outcome | Orders |
|---|---|---:|
| Risk 0 | Not late delivery | 26,849 |
| Risk 0 | Shipping canceled | 2,855 |
| Risk 1 | Late delivery | 36,048 |

No other risk/status combinations were returned in the available cross-tab. Canceled orders are kept separate from disagreement analysis.

This comparison demonstrates alignment in the available records; it is **not** a model evaluation. No predictive accuracy, generalisation performance, or independent validation claim is made for this indicator.

---

## 6. Consolidated Business Insights

1. **Late delivery is a major observed operational issue.** More than half of all orders (54.82%) were classified as late.
2. **Shipping-mode outcomes differ markedly.** First Class has a 95.27% late-delivery rate, compared with 38.13% for Standard Class. This warrants further investigation into order allocation, service definitions, and operational context before drawing causal conclusions.
3. **Geographic variation is more pronounced at regional than market level.** Market rates occupy a narrow 1.17-percentage-point range, while regional rates show a wider spread. Smaller regional volumes require cautious interpretation.
4. **Actual shipping duration frequently exceeds schedule.** The average positive variance is 0.57 days, and 57.33% of orders take longer than scheduled.
5. **Product demand is concentrated.** Seven A-class products contribute 78.74% of unit demand, suggesting that product-level follow-up should consider the disproportionate contribution of a small number of products.
6. **Repeat purchasing is common, but one-time purchasing is also substantial.** 56.98% of customers placed repeat orders, while 43.02% placed exactly one order. Further analysis is needed to understand the reasons behind these patterns.

### Potential next investigations

- Examine whether shipping-mode differences remain after controlling for market, region, and scheduled shipping duration.
- Investigate the operational reasons behind positive shipping-duration variance, using shipment and delivery timestamps if available.
- Examine product demand alongside stock availability and replenishment records, if those data can be obtained.
- Explore repeat-purchase patterns by customer cohort and time period before making retention-related recommendations.

---

## 7. Limitations and Interpretation Boundaries

- **Descriptive analysis:** Findings identify observed patterns and associations; they do not establish causation.
- **Delivery denominator:** Missing delivery statuses are excluded from late-delivery-rate denominators. Canceled orders remain in the denominator, are reported separately, and are not counted as late.
- **Geographic comparisons:** Regional and market rates do not control for shipping mode, order composition, or other potential confounders. Low-volume regions should be interpreted cautiously.
- **Monthly grouping:** Monthly delivery analysis uses `order_date`, not shipping date or delivery date. Month-to-month variation does not establish seasonality.
- **Risk indicator:** The `late_delivery_risk` comparison is descriptive and does not establish predictive-model accuracy.
- **Inventory scope:** The data does not include stock-on-hand snapshots, stockout history, or replenishment history. The product analysis is demand-based and cannot establish actual inventory turnover, stockout rates, or inventory optimisation.
- **Supplier scope:** Supplier identifiers and supplier-performance data are not available.
- **Customer scope:** Repeat-purchase and recency measures describe recorded purchasing behaviour. They do not constitute a validated churn definition or churn prediction.
- **Financial scope:** Financial KPI definitions and aggregation semantics have not been validated; revenue or profitability claims are outside the current scope.

---

## 8. Technical Implementation

| Component | Technology / approach |
|---|---|
| Database | PostgreSQL 18.6 |
| Data preparation and analysis | SQL |
| Reporting layer | Validated SQL views |
| Business intelligence | Microsoft Power BI Desktop |
| Calculations | DAX |
| Power BI project format | PBIP |
| Version control | Git and GitHub |

The Power BI report uses separate reporting datasets at appropriate grains and explicit DAX measures for key metrics. Dynamic regional ranking, selected-market benchmarking, cumulative distribution, and weighted rolling-rate calculations are used where they add analytical value.

**Current dashboard pages**
- Page 1 — Executive Overview
- Page 2 — Delivery Performance Analysis

Product Demand Analysis and Customer Analytics are planned future pages and are intentionally excluded from the completed-dashboard claims in this document.
