# 📦 Supply Chain & Inventory Analytics Platform

## Overview

The Supply Chain & Inventory Analytics Platform is an end-to-end analytics solution designed to optimize inventory management, improve demand forecasting accuracy, monitor logistics performance, and support data-driven supply chain decisions.

This project combines SQL, Python, Power BI, Excel, and Time Series Forecasting techniques to analyze supply chain operations across multiple warehouses, suppliers, and product categories.

The platform provides actionable insights into demand patterns, inventory levels, stockout risks, supplier performance, and logistics efficiency through automated analytics pipelines and interactive dashboards.

---

## Business Problem

Supply chain organizations often face challenges such as:

* Excess inventory carrying costs
* Frequent stockouts
* Inaccurate demand forecasts
* Supplier delays
* Poor warehouse utilization
* Limited visibility into logistics performance

Without a centralized analytics framework, these issues can significantly impact profitability, customer satisfaction, and operational efficiency.

This project addresses these challenges by building a comprehensive supply chain analytics solution capable of forecasting demand, optimizing inventory, and monitoring logistics KPIs.

---

## Project Objectives

* Build a scalable supply chain data warehouse.
* Analyze historical sales and inventory trends.
* Forecast SKU-level demand using machine learning and time-series models.
* Calculate optimal safety stock and reorder points.
* Detect stockout risks before they occur.
* Evaluate supplier and warehouse performance.
* Monitor logistics KPIs through interactive dashboards.
* Support procurement and inventory planning decisions.

---

## Tech Stack

| Technology  | Purpose                       |
| ----------- | ----------------------------- |
| Python      | Data Processing & Forecasting |
| SQL         | Data Modeling & ETL           |
| Pandas      | Data Manipulation             |
| NumPy       | Statistical Calculations      |
| XGBoost     | Demand Forecasting            |
| Statsmodels | Holt-Winters Forecasting      |
| Power BI    | Dashboard Development         |
| DAX         | KPI Calculations              |
| Excel       | Validation & Reporting        |

---

## Project Architecture

```text
ERP / CSV Data Sources
          │
          ▼
SQL Data Warehouse
          │
          ▼
Python Analytics Pipeline
          │
 ┌────────┼────────┬───────────┐
 ▼        ▼        ▼           ▼
EDA   Forecasting Inventory  KPI Engine
         Models   Optimization
          │
          ▼
Power BI Dashboard
          │
          ▼
Business Insights & Decisions
```

---

## Project Structure

```text
supply-chain-inventory-analytics/
│
├── data/
│   ├── sales.csv
│   ├── inventory.csv
│   ├── suppliers.csv
│   ├── warehouses.csv
│   └── shipments.csv
│
├── sql/
│   ├── schema.sql
│   ├── supply_chain_etl.sql
│   ├── inventory_analysis.sql
│   └── logistics_kpis.sql
│
├── src/
│   ├── data_cleaning.py
│   ├── demand_forecasting.py
│   ├── inventory_optimization.py
│   ├── stockout_prediction.py
│   ├── supplier_analysis.py
│   ├── logistics_kpis.py
│   └── dashboard_export.py
│
├── models/
│   ├── xgboost_model.pkl
│   └── holt_winters.pkl
│
├── outputs/
│   ├── forecast.csv
│   ├── reorder_points.csv
│   ├── stockout_risk.csv
│   ├── supplier_performance.csv
│   └── logistics_metrics.csv
│
├── dashboard/
│   ├── SupplyChainDashboard.pbix
│   └── screenshots/
│
├── notebooks/
│   └── supply_chain_analysis.ipynb
│
├── requirements.txt
├── main.py
└── README.md
```

---

# Dataset Description

## Sales Dataset

Contains SKU-level sales transactions.

| Column       |
| ------------ |
| Date         |
| SKU_ID       |
| Warehouse_ID |
| Units_Sold   |
| Revenue      |

---

## Inventory Dataset

Contains current inventory status.

| Column         |
| -------------- |
| SKU_ID         |
| Warehouse_ID   |
| Current_Stock  |
| Lead_Time_Days |
| Holding_Cost   |
| Order_Cost     |

---

## Suppliers Dataset

Contains supplier-related information.

| Column           |
| ---------------- |
| Supplier_ID      |
| Supplier_Name    |
| Region           |
| Lead_Time        |
| On_Time_Delivery |

---

## Warehouses Dataset

Contains warehouse utilization data.

| Column       |
| ------------ |
| Warehouse_ID |
| Location     |
| Capacity     |
| Utilization  |

---

## Shipments Dataset

Contains shipment tracking records.

| Column        |
| ------------- |
| Shipment_ID   |
| Supplier_ID   |
| Warehouse_ID  |
| Dispatch_Date |
| Arrival_Date  |
| OrderedQty    |
| DeliveredQty  |

---

# Key Features

---

## 1. Demand Forecasting

Implemented two forecasting approaches:

### XGBoost Forecasting

* SKU-level demand prediction
* Feature engineering using temporal variables
* Machine learning-based forecasting

### Holt-Winters Forecasting

* Trend detection
* Seasonal demand forecasting
* Time-series decomposition

### Forecast Metrics

* Forecast Accuracy
* MAPE (Mean Absolute Percentage Error)
* Monthly Demand Trends

---

## 2. Inventory Optimization

The platform automatically calculates:

### Safety Stock

Additional inventory maintained to prevent stockouts during uncertainty.

### Reorder Point

Inventory threshold triggering replenishment orders.

### Economic Order Quantity (EOQ)

Optimal order quantity minimizing total inventory costs.

Benefits:

* Reduced carrying costs
* Improved inventory turnover
* Lower stockout risk

---

## 3. Stockout Risk Detection

Identifies SKUs at risk of stock depletion.

Risk Factors:

* Low inventory levels
* Long supplier lead times
* Increasing demand trends

Output:

* High-Risk SKU List
* Replenishment Recommendations

---

## 4. Inventory Classification

### ABC Analysis

Categorizes products based on revenue contribution.

| Category | Description           |
| -------- | --------------------- |
| A        | High-value products   |
| B        | Medium-value products |
| C        | Low-value products    |

### XYZ Analysis

Classifies products based on demand variability.

| Category | Description            |
| -------- | ---------------------- |
| X        | Stable demand          |
| Y        | Moderate variability   |
| Z        | Highly variable demand |

Combined ABC-XYZ classification supports inventory prioritization.

---

## 5. Supplier Performance Analytics

Measures supplier reliability using:

* On-Time Delivery Rate
* Average Lead Time
* Supplier Fill Rate
* Supplier Ranking

Benefits:

* Better supplier selection
* Procurement optimization
* Reduced delivery delays

---

## 6. Logistics KPI Monitoring

Tracks critical supply chain KPIs:

### OTIF

On Time In Full

Measures shipment delivery accuracy.

### Fill Rate

Percentage of customer demand fulfilled from available inventory.

### Lead Time

Time between order placement and delivery.

### Warehouse Utilization

Measures storage efficiency.

### Inventory Turnover

Tracks inventory movement efficiency.

---

# Power BI Dashboard

## Executive Overview

* Total Revenue
* Total Units Sold
* Inventory Value
* Forecast Accuracy
* Stockout Risk Summary

---

## Demand Forecasting Dashboard

* Historical Sales Trend
* Forecasted Demand
* SKU Forecast Performance
* Seasonal Analysis

---

## Inventory Dashboard

* Inventory Levels
* Safety Stock
* Reorder Points
* ABC Analysis
* XYZ Analysis

---

## Supplier Dashboard

* Supplier Rankings
* Delivery Performance
* Lead Time Analysis
* Supplier Reliability Score

---

## Logistics Dashboard

* OTIF
* Fill Rate
* Warehouse Utilization
* Shipment Performance

---

# Example Business Insights

The platform can answer critical business questions such as:

* Which SKUs are likely to experience stockouts?
* What inventory levels should be maintained?
* Which suppliers consistently deliver on time?
* How much inventory should be reordered?
* Which warehouses are nearing capacity?
* What products generate the highest revenue?
* How will future demand impact procurement planning?

---

# Running the Project

## Clone Repository

```bash
git clone https://github.com/yourusername/supply-chain-inventory-analytics.git
```

## Navigate to Project Directory

```bash
cd supply-chain-inventory-analytics
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run Complete Pipeline

```bash
python main.py
```

---

# Generated Outputs

```text
outputs/

├── forecast.csv
├── reorder_points.csv
├── stockout_risk.csv
├── supplier_performance.csv
└── logistics_metrics.csv
```

---

# Business Impact

This solution helps organizations:

* Improve forecast accuracy
* Reduce stockouts
* Lower inventory carrying costs
* Optimize procurement planning
* Improve supplier management
* Enhance warehouse efficiency
* Increase operational visibility

---

# Future Enhancements

* Real-Time Inventory Monitoring
* Streamlit Web Dashboard
* Automated Procurement Recommendations
* Deep Learning Demand Forecasting
* IoT-Based Inventory Tracking
* Snowflake Data Warehouse Integration
* Azure Data Factory ETL Pipelines
* Predictive Supplier Risk Analytics

---

# Skills Demonstrated

* Supply Chain Analytics
* Demand Forecasting
* Inventory Optimization
* Time Series Analysis
* SQL Data Warehousing
* KPI Reporting
* Logistics Analytics
* Supplier Performance Analysis
* Power BI Dashboarding
* Business Intelligence

---

## Author

**Shrashti Maurya**

B.Tech – Computer Science Engineering

Aspiring Data Analyst | Supply Chain Analyst | Business Analyst

Skills: SQL, Python, Power BI, Excel, Machine Learning, Forecasting, Data Analytics

---

## License

This project is licensed under the MIT License.
