# Power BI Dashboard — Implementation Summary

## 1. Dashboard Overview

### Objective

Develop an interactive Power BI dashboard using SQL-derived reporting views to communicate findings from the supply chain and operations analysis.

The dashboard focuses on three analytical areas:

- Delivery Performance
- Product Demand
- Customer Analytics

The report is designed to present business-relevant findings through appropriate visualisations, meaningful comparisons, and interactive filtering.

### Technical Stack

| Component | Technology |
|---|---|
| Database | PostgreSQL 18.6 |
| Database name | `supply_chain_analytics` |
| Data preparation and analysis | SQL |
| BI and visualisation | Microsoft Power BI Desktop |
| Data connection | PostgreSQL — Import mode |
| Power BI project format | PBIP |
| Version control | Git / GitHub |

---

## 2. Data Model

### 2.1 Imported Reporting Tables

The Power BI model currently contains four reporting tables.

| Table | Source / Origin | Grain | Rows |
|---|---|---|---:|
| `Delivery Performance` | `vw_delivery_performance_by_mode` | Shipping mode | 4 |
| `Delivery Order Detail` | `vw_delivery_performance_order_level` | Individual order | 65,752 |
| `Product Demand` | `vw_product_demand_abc` | Product | 118 |
| `Customer Analytics` | Merged customer reporting views | Customer | 20,652 |

### 2.2 Customer Analytics Transformation

The `Customer Analytics` table was created in Power Query by merging three customer-related SQL views.

Transformation details:

- Join key: `customer_id`
- Join type: Left Outer
- Supporting queries: Load disabled
- Final output: One consolidated customer-level reporting table

### 2.3 Delivery Order Detail

A new SQL view was created specifically to support detailed delivery analysis.

**SQL view:** `public.vw_delivery_performance_order_level`

**SQL file:** `sql/11_views_and_reusable_metrics.sql`

Source table: `public.customer_order`

The view exposes:

- `order_id`
- `order_date`
- `region`
- `market`
- `delivery_status`
- `days_for_shipping_real`
- `days_for_shipment_scheduled`
- `late_delivery_risk`
- `shipping_duration_variance`

The calculated field is defined as:

`days_for_shipping_real - days_for_shipment_scheduled`

Interpretation:

- Positive: Actual shipping took longer than scheduled.
- Zero: Actual shipping duration matched the schedule.
- Negative: Actual shipping took less time than scheduled.

The view reads directly from `customer_order`, without joining `order_item`, preserving one row per order.

**Validation results:**

| Validation | Result |
|---|---:|
| Total rows | 65,752 |
| Distinct order IDs | 65,752 |
| Duplicate order IDs | 0 |
| Null values across exposed columns | 0 |

Shipping-duration validation:

| Metric | Result |
|---|---:|
| Average actual shipping days | 3.5009 |
| Average scheduled shipping days | 2.9342 |
| Average shipping-duration variance | 0.5667 |
| Actual exceeded schedule | 37,698 |
| Actual matched schedule | 12,267 |
| Actual was below schedule | 15,787 |

All expected SQL baseline checks passed.

### 2.4 Relationships and Model Structure

The four reporting tables currently function as separate analytical reporting tables.

There are no relationships between these tables.

This is intentional in the current design because the dashboard sections use different analytical grains and are not intended to imply cross-table filtering.

The `_Measures` table is used to organise DAX measures.

### 2.5 Data Types and Summarisation

The imported `Delivery Order Detail` table was reviewed and configured in Power BI.

The `late_delivery_risk` field was checked as a binary indicator before conversion to Whole Number.

Numeric identifiers and source-level numeric fields were configured to avoid unintended automatic summation where appropriate.

Explicit DAX measures are used for aggregation.

---

## 3. DAX Measures

All measures are organised in the `_Measures` table.

### 3.1 Delivery Performance

Measures created and validated using the aggregated `Delivery Performance` table:

| Measure | Purpose |
|---|---|
| Total Orders | Total number of orders |
| Late Orders | Number of late deliveries |
| On-Time Orders | Number of orders shipped on time |
| Canceled Orders | Number of canceled orders |
| Missing Status Orders | Number of orders with missing delivery status |
| Late Delivery Rate | Late orders divided by orders with a recorded delivery status |

The late-delivery denominator follows the SQL analytical definition: missing statuses are excluded, while canceled orders remain in the denominator and are not counted as late.

### 3.2 Product Demand

Measures created and validated:

| Measure | Purpose |
|---|---|
| Total Units Demanded | Total quantity demanded |
| Total Products | Number of distinct products |
| Total Order Items | Number of order-item records |
| A-Class Demand Share | Share of demand contributed by A-class products |
| B-Class Demand Share | Share of demand contributed by B-class products |
| C-Class Demand Share | Share of demand contributed by C-class products |

### 3.3 Customer Analytics

Measures created and validated:

| Measure | Purpose |
|---|---|
| Total Customers | Total number of customers |
| Total Customer Orders | Total recorded customer orders |
| Average Units per Customer | Average purchased units per customer |
| Repeat Purchase Customers | Number of customers with repeat orders |

### 3.4 Delivery Order Detail

The following measures were created and validated using the new order-level table.

| Measure | Purpose |
|---|---|
| Order Detail Total Orders | Total orders in the current filter context |
| Order Detail Late Orders | Number of late orders |
| Order Detail Late Delivery Rate | Late-delivery rate using the established denominator |
| Average Actual Shipping Days | Average actual shipping duration |
| Average Scheduled Shipping Days | Average scheduled shipping duration |
| Average Shipping Duration Variance | Average difference between actual and scheduled duration |
| Orders Exceeding Scheduled Duration | Orders with positive shipping-duration variance |
| Orders Matching Scheduled Duration | Orders with zero shipping-duration variance |
| Orders Below Scheduled Duration | Orders with negative shipping-duration variance |

**Validated baseline values:**

| Measure | Expected value |
|---|---:|
| Order Detail Total Orders | 65,752 |
| Order Detail Late Orders | 36,048 |
| Order Detail Late Delivery Rate | 54.82% |
| Average Actual Shipping Days | 3.50 |
| Average Scheduled Shipping Days | 2.93 |
| Average Shipping Duration Variance | 0.57 |
| Orders Exceeding Scheduled Duration | 37,698 |
| Orders Matching Scheduled Duration | 12,267 |
| Orders Below Scheduled Duration | 15,787 |

All measures matched the corresponding SQL analysis.

### 3.5 Advanced DAX Concepts

The dashboard development will incorporate intermediate-to-advanced DAX concepts where they improve analytical functionality.

Concepts identified for use include:

- `CALCULATE` — modifying filter context.
- `DIVIDE` — safe percentage and ratio calculations.
- `RANKX` — dynamic ranking.
- `ALLSELECTED` — retaining external selections while modifying visual filter context.
- Filter-context manipulation for dynamic benchmarks and comparisons.
- Time-based calculations for monthly analysis, where supported by the available date fields.

The intention is to use DAX to support meaningful comparisons, dynamic rankings, and contextual analysis rather than relying exclusively on basic aggregations.

---

## 4. Dashboard Pages

The planned dashboard contains four pages.

### Page 1 — Executive Overview

**Status: Implemented**

Purpose: Provide a high-level overview of delivery performance, product demand, and customer purchasing activity.

#### KPI Cards

Five KPI cards:

| KPI | Validated value |
|---|---:|
| Total Orders | ~65.8K |
| Late Delivery Rate | 54.82% |
| Total Units Demanded | ~384.1K |
| Total Customers | ~20.7K |
| Repeat Purchase Customers | ~11.8K |

#### Visualisations

**1. Late Delivery Rate by Shipping Mode**

- Chart: Horizontal clustered bar chart.
- Shows the observed late-delivery rate for each shipping mode.
- Highlights differences between shipping modes.

**2. Delivery Status Composition by Shipping Mode**

- Chart: 100% stacked column chart.
- Status categories: Late, On-Time, Advance, Cancelled.
- Shows the composition of delivery outcomes across shipping modes.

**3. Demand Distribution by ABC Class**

- Chart: Donut chart.
- Displays the proportion of total demand contributed by each ABC category.

Validated distribution:

| ABC Class | Demand Share |
|---|---:|
| A | 78.74% |
| B | 16.06% |
| C | 5.19% |

**4. Customer Order Frequency Distribution**

- Chart: Clustered column chart.
- Displays customers across order-frequency bands:
  - 1 order
  - 2–3 orders
  - 4–5 orders
  - 6–10 orders
  - More than 10 orders
- Ascending category order configured using a numerical sort column.

---

### Page 2 — Delivery Performance Analysis

**Status: In Progress**

Purpose: Investigate regional variation, shipping-duration performance, and changes in delivery outcomes over time.

The page uses the order-level `Delivery Order Detail` table.

#### Planned Visualisations

**1. Late Delivery Rate by Region**

- Chart: Horizontal clustered bar chart.
- Axis: Region.
- Value: Order Detail Late Delivery Rate.
- Tooltips: Total orders, late orders, regional rank, and selected-region benchmark.
- Sort: Descending late-delivery rate.

SQL findings:

- Central Africa: 57.55%.
- East Africa: 56.77%.
- South of USA: 55.99%.
- Canada: 49.51%.

Regional comparisons should account for order volume, particularly for smaller regions.

Planned advanced DAX:

- Dynamic regional ranking using `RANKX`.
- Selected-region weighted benchmark using `CALCULATE` and `ALLSELECTED`.

These two additional regional measures have been proposed but are not yet confirmed as implemented.

**2. Shipping-Duration Variance Distribution**

- Planned chart: Histogram or distribution chart.
- Variable: Actual shipping days minus scheduled shipping days.
- Purpose: Show how frequently orders are early, on schedule, or delayed relative to their scheduled duration.

Interpretation:

- Negative variance: Faster than scheduled.
- Zero variance: Matched schedule.
- Positive variance: Slower than scheduled.

**3. Monthly Late-Delivery Rate**

- Planned chart: Line chart.
- X-axis: Order month.
- Y-axis: Late-delivery rate.
- Tooltips: Total orders and late orders.

The monthly trend is grouped by `order_date`, not shipping or delivery date.

**4. Actual versus Scheduled Shipping Duration**

- Planned chart: Scatter chart.
- X-axis: Scheduled shipping days.
- Y-axis: Actual shipping days.
- Detail: Individual order.
- Reference line: Actual duration equals scheduled duration.

Purpose: Examine the relationship between scheduled and actual shipping durations at order level.

---

### Page 3 — Product Demand Analysis

**Status: Planned**

Purpose: Examine product-level demand distribution, product contribution, and demand patterns.

Potential visualisations:

- Product demand by product, category, or department.
- ABC classification and demand contribution.
- Monthly product demand trend.
- Product demand concentration / Pareto analysis.

The page will use the `Product Demand` reporting table.

The final visualisation plan will be based on the available SQL output and must avoid repeating the ABC distribution already shown on Page 1.

### Page 4 — Customer Analytics

**Status: Planned**

Purpose: Examine customer purchasing patterns, repeat purchasing behaviour, and demand concentration.

Potential visualisations:

- Customer purchasing frequency distribution.
- Repeat versus one-order customer comparison.
- Customer demand concentration.
- Customer recency distribution.

The page will use the `Customer Analytics` reporting table.

The final visualisation plan will avoid duplicating the customer order-frequency distribution already shown on Page 1.

---

## 5. Analytical Decisions and Limitations

### 5.1 Delivery Performance

- Missing delivery statuses are excluded from late-delivery-rate denominators.
- Canceled orders remain in the denominator because they have a recorded status.
- Canceled orders are reported separately and are not counted as late deliveries.
- Canceled orders are excluded from risk/status disagreement classification.
- Shipping-duration variance is calculated as actual shipping days minus scheduled shipping days.

### 5.2 Late-Delivery Risk

The `late_delivery_risk` field is an indicator.

Its comparison with observed delivery status is descriptive and does not establish predictive accuracy or model performance.

The available SQL analysis showed alignment between the indicator and observed delivery outcomes, with canceled orders handled separately.

### 5.3 Geographic Comparisons

Market and regional comparisons describe observed associations.

They do not establish causation or control for other factors such as shipping mode, order volume, or customer composition.

Regional percentages should be interpreted alongside their corresponding order volumes.

### 5.4 Monthly Trends

Monthly delivery trends use `order_date`.

They should not be interpreted as trends by shipping date or delivery date.

Observed month-to-month variation does not establish seasonality or a causal effect of calendar month on delivery performance.

### 5.5 Customer Analytics

Customer recency is calculated using a fixed historical reference date:

`2018-01-31`

It should not be interpreted as a continuously updated measure of current customer activity.

### 5.6 Inventory and Supply Chain Limitations

The available dataset does not provide all the information required for a complete inventory or supplier performance analysis.

Unavailable or unvalidated information includes:

- Stock-on-hand snapshots.
- Stockout history.
- Replenishment history.
- Supplier identifiers and supplier performance.
- A validated churn definition.
- Validated financial KPI semantics.

Consequently, the dashboard should not claim to measure actual stockout rates, inventory turnover, inventory optimisation, supplier performance, churn prediction, or validated financial KPIs.

Demand-based product analysis should be distinguished from actual inventory management.

---

## 6. Implementation Progress

### Completed

- [x] PostgreSQL reporting views developed and validated.
- [x] Power BI PBIP project created.
- [x] PostgreSQL connection established using Import mode.
- [x] Delivery Performance table imported.
- [x] Product Demand table imported.
- [x] Customer Analytics table created through Power Query merges.
- [x] `_Measures` table created.
- [x] Delivery Performance DAX measures created and validated.
- [x] Product Demand DAX measures created and validated.
- [x] Customer Analytics DAX measures created and validated.
- [x] Executive Overview page implemented.
- [x] Customer order-frequency sorting configured.
- [x] Order-level delivery SQL view created and validated.
- [x] Delivery Order Detail table imported into Power BI.
- [x] Delivery Order Detail data types and summarisation settings configured.
- [x] Delivery Order Detail DAX measures created and validated.

### In Progress

- [ ] Delivery Performance Analysis page construction.
- [ ] Regional ranking and benchmark DAX measures.
- [ ] Regional comparison visual.
- [ ] Shipping-duration variance distribution.
- [ ] Monthly late-delivery trend.
- [ ] Actual versus scheduled shipping-duration scatter chart.

### Pending

- [ ] Product Demand Analysis page.
- [ ] Customer Analytics page.
- [ ] Dashboard-wide interaction and filter validation.
- [ ] Final formatting and consistency review.
- [ ] Final project documentation review.

---

## 7. Documentation Maintenance

This document records the Power BI implementation and should be updated after each significant modelling or dashboard milestone.

SQL documentation remains the source of truth for SQL analysis, query definitions, and SQL-level validation.

This document records the corresponding Power BI implementation, including imported reporting tables, transformations, DAX measures, visualisations, and dashboard-specific decisions.