
---

## 📊 Dataset Description

The dataset `ITspend-analysis-dataset-assignment.xlsx` contains **166,216 records** with the following key fields:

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
- **Excel** – Source data

---

## 🔄 Data Preparation (Power Query)

Steps performed:

1. Loaded Excel dataset into Power BI.
2. Converted Date column to proper Date type.
3. Created Year, Month, and Quarter hierarchies.
4. Cleaned inconsistent text fields (e.g., Cost Element Groups).
5. Filtered null and zero-value records where required.
6. Renamed columns for clarity and business readability.

---

## 🧩 Data Modeling

- Built a star schema with:
  - Fact table: IT Spend
  - Dimension tables: Time, Department, Geography, Cost Category, Scenario
- Created relationships on:
  - Date
  - Department
  - Cost Element Group
  - Region
- Enabled cross-filtering for drill-down analysis.

---

## 📐 DAX Measures Created

```DAX
Total IT Spend = SUM(ITSpend[Value])

YTD Spend = TOTALYTD([Total IT Spend], ITSpend[Date])

MoM Growth = 
DIVIDE([Total IT Spend] - CALCULATE([Total IT Spend], PREVIOUSMONTH(ITSpend[Date])),
       CALCULATE([Total IT Spend], PREVIOUSMONTH(ITSpend[Date])))

Plan vs Actual Variance = [Actual Spend] - [Planned Spend]
