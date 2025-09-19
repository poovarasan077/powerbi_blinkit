# BlinkIT Grocery Sales Analysis Dashboard

## Project Overview

This project involves the analysis of sales data from the grocery delivery service BlinkIT. The primary goal is to develop an interactive Power BI dashboard to uncover insights related to sales performance, product trends, and outlet efficiency. The dashboard provides a comprehensive overview for stakeholders to make data-driven decisions.

---

## 📈 Problem Statement

The project aims to answer key business questions to help drive strategy and improve sales, such as:
* What are the top-selling products, categories, and brands?
* How does sales performance vary across different outlet types, sizes, and locations?
* Is there a correlation between an item's in-store visibility and its sales?
* What are the key drivers of sales at the outlet level that can be replicated?

---

## 🗃️ Dataset

[cite_start]The dataset consists of multiple CSV files containing detailed information about products, brands, outlets, and transactional sales data for BlinkIT[cite: 1, 2, 3]. [cite_start]The primary dataset includes attributes like item fat content, visibility, type, price (MRP), and outlet sales figures[cite: 3].

---

## 🛠️ Tools Used

* **Microsoft Power BI**: For data modeling, analysis, and dashboard creation.
* **Power Query**: For the Extract, Transform, Load (ETL) process.
* **DAX (Data Analysis Expressions)**: For creating complex calculations and measures.

---

## ⚙️ Data Preparation and Modeling

In Power Query, the following steps were performed to prepare the data for analysis:
1.  **Data Loading & Integration**: Loaded and integrated data from multiple CSV sources.
2.  **Data Cleaning**: Handled missing values, corrected inconsistent data types, and removed duplicates to ensure data quality.
3.  **Data Transformation**: Merged and appended queries to create a unified dataset. Created conditional columns for better categorization.
4.  **Data Modeling**: Established a robust data model by creating relationships between sales, product, and outlet tables, forming a star schema for efficient analysis.

---

## 📊 Dashboard Features & Analysis

The interactive dashboard includes several pages designed for comprehensive analysis:

* [cite_start]**Sales Overview**: A high-level summary of key performance indicators (KPIs) such as Total Sales, Total Items Sold, and Average Price (MRP)[cite: 3]. Includes trend lines for sales over time.
* [cite_start]**Product Analysis**: A detailed view of sales by `Item_Type` and `Brand`, with dynamic slicers for `Item_Fat_Content` to analyze customer preferences[cite: 3].
* [cite_start]**Outlet Performance**: A geographical and categorical breakdown of sales by `Outlet_Location_Type`, `Outlet_Size`, and `Outlet_Type`, allowing for drill-through to view individual store details and performance[cite: 3].

---

## 💡 Key Insights & Findings

* **Top Performers**: Identified the top 5 performing product categories and brands, which contribute to the majority of total sales.
* [cite_start]**Visibility Impact**: Analysis revealed a clear positive correlation between `Item_Visibility` and `Item_Outlet_Sales`, suggesting that product placement is a key factor in driving sales[cite: 3].
* [cite_start]**Outlet Analysis**: Outlets of `Outlet_Size` 'Medium' and `Outlet_Type` 'Supermarket Type1' located in 'Tier 2' cities showed the highest sales volume, providing a model for future expansion strategies[cite: 3].

---

## 🚀 How to Use

1.  Clone this repository to your local machine.
2.  Download the `.pbix` file.
3.  Open the file using Power BI Desktop.

---

## 👨‍💻 Author

* **Poovarasan G.**
    * [LinkedIn](https://www.linkedin.com/in/poovarasan-g-324776288/)
    
