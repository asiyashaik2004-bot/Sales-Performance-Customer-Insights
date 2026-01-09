
# 📊 Sales Performance & Customer Insights Dashboard

## 📌 Project Overview

This project focuses on analyzing sales performance and customer-related insights using historical sales data.
The goal is to understand overall business performance, track key metrics, and identify sales trends over time using **Tableau**.

The project is designed to reflect real-world analytical workflows, including data preparation, KPI creation, visualization, and dashboard storytelling.

---

## 🎯 Objectives

* Analyze overall sales performance using key business metrics
* Track sales trends over time
* Present insights in a clean, interactive dashboard
* Demonstrate practical data analytics and visualization skills

---

## 🗂️ Dataset Description

The project uses cleaned sales and customer datasets derived from a retail sales dataset.

### Files used:

* `sales_cleaned.csv`
* `customer_cleaned.csv`

### Key fields include:

* Order ID
* Order Date
* Sales
* Profit
* Quantity
* Category
* Segment
* Region
* Customer ID

---

## 🧹 Data Preparation

Data preparation was performed before visualization to ensure accuracy and usability.

Key steps:

* Cleaned raw CSV files
* Verified and corrected data types (numeric vs categorical fields)
* Ensured date fields were properly formatted
* Maintained a clean relationship between sales and customer data using **Customer ID**

---

## 🔗 Data Modeling

* A relationship was established between `sales_cleaned` and `customer_cleaned` tables using **Customer ID**
* This enabled analysis across customer segments, regions, and sales metrics without data duplication

---

## 📐 Key Metrics (KPIs)

The following KPIs were created and displayed at the top of the dashboard:

* **Total Sales** – Overall revenue generated
* **Total Profit** – Net profit across all orders
* **Total Orders** – Count of distinct orders
* **Total Quantity Sold** – Total units sold

These KPIs provide a high-level snapshot of business performance.

---

## 📈 Visualizations Included

The dashboard contains the following visual components:

1. **Monthly Sales Trend**

   * Line chart showing how sales change over time
   * Helps identify seasonality and growth patterns

2. **KPI Summary Section**

   * Displays key metrics for quick decision-making

The layout follows a top-down analytical flow:
KPIs → Trends → Supporting insights

---

## 🖥️ Tools & Technologies

* **Tableau Public** – Dashboard creation and visualization
* **CSV files** – Data storage
* **Basic data preprocessing** – Data type validation and cleaning

---

## 📊 Dashboard Output

* Interactive Tableau dashboard
* Clean and structured layout
* Designed for clarity and recruiter review

Dashboard name:

```
Sales Performance Dashboard
```

---

## 🧠 Key Insights (Example)

* Sales show clear monthly variation, indicating seasonality
* Overall revenue and profit figures highlight business scale
* Order volume confirms consistent customer demand

(Insights can be expanded further based on filters and drill-downs.)

---

## 🚀 Learnings from the Project

* Building KPIs using real business logic
* Creating time-series visualizations in Tableau
* Designing dashboards with clear analytical storytelling
* Handling data type issues from CSV files
* Understanding relationships between fact and dimension tables

---

## 📌 Future Enhancements

* Add category-wise and region-wise breakdowns
* Include profit margin analysis
* Add more interactive filters
* Extend analysis with customer behavior insights

---

## 🧾 Conclusion

This project demonstrates practical data analytics skills, from data preparation to dashboard creation.
It reflects a real-world approach to analyzing sales performance and presenting insights clearly for stakeholders.

