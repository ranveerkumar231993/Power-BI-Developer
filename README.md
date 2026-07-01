# 📊 Dynamic Sales Performance Dashboard — Power BI

An interactive, dynamic sales analytics dashboard built in **Power BI**, analyzing 4 years (2011–2014) of order-level sales data across regions, product categories, and customer segments. The project follows a **star-schema data model** and uses **custom DAX measures** to power real-time KPIs and visuals.

![Dashboard Preview](Dashboard.png)

---

## 🚀 Project Overview

This dashboard was built to help business stakeholders quickly answer:
- What are our overall sales, profit, and customer numbers?
- Which regions, categories, and segments drive the most revenue and profit?
- How is the business trending month-over-month and year-over-year?
- Which customers are the top performers (and which need attention)?

---

## 🧩 Key Features

- **KPI Cards:** Total Sales, Total Profit, Total Customers, Profit Margin, Growth %
- **Interactive Slicers:** Filter by Category, Sub-Category, and Segment
- **Sales by Month & Year:** Multi-year trend line (2011–2014)
- **Sales by Region:** Regional performance comparison
- **Sum of Profit by Category:** Technology vs Office Supplies vs Furniture
- **Sales by Segment:** Consumer / Corporate / Home Office breakdown (donut chart)
- **Customer Table:** Conditional formatting to flag high/low performing accounts

---

## 🏗️ Data Model (Star Schema)

| Table | Type | Key Fields |
|---|---|---|
| **Orders** | Fact | Customer_ID, Order_Date, Order_ID, Product_ID, Profit, Quantity, Sales |
| **Product** | Dimension | Category, Product_ID, Sub_Category |
| **Customers** | Dimension | Customer_ID, Customer_Name, Region, Segment |
| **Calendar** | Dimension | Date, Month, Month Number, Year |

All dimension tables connect to the Orders fact table in a **one-to-many** relationship — standard Kimball star-schema design for clean, consistent filtering across every visual.

---

## 🧮 DAX Measures Used

- `Total Sales` — SUM of Sales
- `Total Profit` — SUM of Profit
- `Total Customers` — DISTINCTCOUNT of customers
- `Profit Margin` — Total Profit / Total Sales
- `Grow %` — Month-over-month sales growth
- `Previous_Month_Sales` — Time-intelligence shifted measure
- `Category Contribution %` — Category share of grand total

---

## 📈 Key Insights

- Total Sales: **2.30M** | Total Profit: **286.41K** | Profit Margin: **12%** | Growth: **3%**
- **West** region contributes the majority of total sales
- **Technology** is the strongest profit-driving category; **Furniture** is the weakest
- **Consumer** segment drives ~52% of total sales, followed by Corporate (~31%) and Home Office (~17%)
- 2014 shows consistent year-over-year sales growth compared to 2011–2013

---

## 🛠️ Tools & Skills

`Power BI` · `DAX` · `Data Modeling` · `Star Schema` · `Data Visualization`

---

## 📂 Files in this Repo

- `Dashboard.png` — Final dashboard screenshot
- `Data_Model.png` — Star schema relationship view
- `DAX_Measures.png` — Measures panel
- `Executive_Report.pdf` — Full written business report

---

## 🙋‍♂️ About Me

Data Analyst Intern | Learning Power BI, SQL, Python & Excel
📍 Faridabad, Haryana

Feel free to connect or reach out for feedback!
