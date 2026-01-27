# IT Spend Analysis using Power BI  
**Roll No:** 23F1000932  

This repository contains a Power BI project that analyzes organizational IT expenditure across time, departments, regions, and cost categories. The objective of this project is to transform raw financial data into meaningful business insights using data modeling, DAX, and interactive dashboards.

---

## 📁 Files in Repository


---

## 📊 Dataset Description

The dataset `ITspend-analysis-dataset-assignment.xlsx` contains approximately **166,000+ records** with the following key fields:

- **Date, Year, Month, Period** – Time dimensions  
- **Department, Business Area, IT Area, IT Sub Area**  
- **Cost Element Name, Cost Element Group, Sub Group**  
- **Sales Region, Country**  
- **Scenario (Plan / Actual / Forecast)**  
- **VP**  
- **Value** – IT spend amount  

This dataset represents IT expenditure broken down by:
- Organizational hierarchy  
- Cost structure  
- Geography  
- Time  
- Planning scenarios  

---

## 🔧 Tools Used

- **Microsoft Power BI Desktop**
- **Power Query Editor** – Data cleaning & transformation  
- **DAX (Data Analysis Expressions)** – Measures & KPIs  
- **Microsoft Excel** – Source data  

---

## 🔄 Data Preparation (Power Query)

The following steps were performed in Power Query:

1. Loaded the Excel dataset into Power BI.
2. Converted the Date column to proper Date format.
3. Extracted Year, Month, and Quarter for time hierarchy.
4. Cleaned inconsistent category names and removed blanks.
5. Filtered invalid or zero-value records.
6. Renamed columns for clarity and business interpretation.

---

## 🧩 Data Modeling

- Built a star-schema based model:
  - Fact Table: IT Spend
  - Dimension Tables: Time, Department, Geography, Cost Category, Scenario
- Defined relationships using Date, Department, Cost Groups, and Region.
- Enabled cross-filtering and drill-down for interactive analysis.

---

## 📐 DAX Measures Created

```DAX
Total IT Spend = SUM(ITSpend[Value])

YTD Spend = TOTALYTD([Total IT Spend], ITSpend[Date])

MoM Growth = 
DIVIDE(
    [Total IT Spend] - CALCULATE([Total IT Spend], PREVIOUSMONTH(ITSpend[Date])),
    CALCULATE([Total IT Spend], PREVIOUSMONTH(ITSpend[Date]))
)

Plan vs Actual Variance = [Actual Spend] - [Planned Spend]
