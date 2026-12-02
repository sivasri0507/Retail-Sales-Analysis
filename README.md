# 🛒 Retail Store Sales Performance Analysis

End-to-end data analytics project using Python (Google Colab) and Power BI to understand retail sales performance, compare channels, categories, items, payment methods and discounts, and recommend business actions.

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Dataset Information](#-dataset-information)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning & Pre-Processing](#-data-cleaning--pre-processing)
- [Python EDA (Google Colab)](#-python-eda-google-colab)
- [Data Modelling & DAX (Power BI)](#-data-modelling--dax-power-bi)
- [Power BI Dashboard Overview](#-power-bi-dashboard-overview)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Limitations](#-limitations)
- [Conclusion](#-conclusion)
- [Author](#-author)

## 📊 Project Overview

This project cleans, transforms, analyses and visualises a retail store sales dataset of 12,575 transactions (January 2022 to January 2025).

Python (Pandas, NumPy, Matplotlib, Seaborn) is used for data preprocessing, feature engineering and exploratory data analysis (EDA).
Power BI is used for data modelling, DAX measures and an interactive three-page dashboard covering revenue, customers' payment and discount behaviour, and item performance.

Business domain: Retail Store Sales

## 🎯 Objectives
* Understand customer purchasing behaviour and trends across different categories and product items in retail stores.
* Examine product sales performance, pricing patterns and the impact of discounts through data cleaning and analysis.
* Present patterns in online versus in-store shopping trends and preferred payment methods using clear visualisations.
* Identify key findings from the transaction data and share useful insights to help improve business profitability.

## 🗂️ Dataset Information
* Domain - Retail Store Sales
* Source - HuggingFace
* Format - CSV (Comma-Separated Values)
* Timeline - January 2022 to January 2025 (only partial records for 2025)
* Size - 12,575 rows and 11 columns

### Columns
* Transaction_ID - Unique ID of each transaction
* Customer_ID - Unique ID of each customer
* Category - Product category (Beverages, Butchers, Computers And Electric Accessories, Electric Household Essentials, Food, Furniture, Milk Products, Patisserie)
* Item - Specific item purchased
* Price_Per_Unit - Cost per unit of the item
* Quantity - Units purchased
* Total_Spent - Total amount spent on the transaction
* Payment_Method - Mode of payment (Cash, Digital Wallet, Credit Card)
* Location - Sales channel (Online or In-Store)
* Transaction_Date - Date of purchase
* Discount_Applied - Whether a discount was applied

## 🛠️ Tools & Technologies
🐍 Python in Google Colab – Pandas, NumPy (cleaning & transformation); Matplotlib, Seaborn (visualisation) <br>
📊 Power BI – data modelling, DAX measures, interactive dashboard <br>
🐙 GitHub – storage of raw and cleaned datasets <br>
📁 CSV – data storage format <br>

## 🧹 Data Cleaning & Pre-Processing
* **Initial checks** – head, tail, shape, info, describe, distinct values, null and duplicate counts
* **Missing values**
  * Price_Per_Unit and Quantity – filled with the median
  * Item (1,213 rows) – labelled "Unknown Item" instead of dropping
  * Discount_Applied (4,199 rows) – treated as Regular Price
  * Total_Spent – recalculated as Price_Per_Unit × Quantity
* **Duplicates** – none found (0 duplicate rows)
* **Standardisation** – column names in title case with underscores; text values in title case without extra spaces
* **Data types** – Transaction_Date converted to datetime; Price_Per_Unit, Quantity and Total_Spent converted to numeric
* **Feature engineering** – Year, Month, Month Name, Day Type (Weekday / Weekend), Discount Status (Discounted / Regular Price)
* **Outliers** – Total_Spent checked with the IQR method; extreme values capped in a separate column (`Total_Spent_Capped`) used for the weekday vs weekend spend comparison, while the original `Total_Spent` is kept for revenue totals
* **Output** – cleaned CSV saved for use in Power BI

### Unknown Item handling
Records with no item name are excluded from item-level metrics (Total Items, Avg Units per Item, Top Selling Item, scatter chart) and kept in revenue, order and unit totals.

## 🔍 Python EDA (Google Colab)

The notebook is organised in stages:

- **Stage 1 – Problem definition & dataset selection:** load data, initial EDA
- **Stage 2 – Data cleaning & pre-processing**
- **Stage 3 – EDA & visualisations**
- **Stage 4 – Documentation, insights & presentation:** Power BI dashboard, key insights, recommendations

Visualisations created:

* **Univariate** – category distribution, total spent distribution
* **Bivariate** – price vs total spent, weekday vs weekend spend, revenue by price category
* **Multivariate** – transaction share by location, transactions by payment method, monthly transaction trend, pairplot by location

Analysis types covered: **Descriptive, Diagnostic, Predictive (indicative) and Prescriptive.**

---

## 🧩 Data Modelling & DAX (Power BI)

**Data model:** a single cleaned fact table (`retail_store_sales`), so no relationships are needed.

**DAX measures used**
```DAX
Total Revenue       = SUM(retail_store_sales[Total_Spent])
Total Orders        = COUNT(retail_store_sales[Transaction_Id])
Total Units Sold    = SUM(retail_store_sales[Quantity])

Avg Order Value     = DIVIDE([Total Revenue], [Total Orders], 0)
Avg Units per Order = DIVIDE([Total Units Sold], [Total Orders], 0)
Avg Spent per Unit  = DIVIDE(SUM(retail_store_sales[Total_Spent]), [Total Units Sold], 0)

Discounted Orders   = CALCULATE([Total Orders], retail_store_sales[Discount_Applied] = TRUE())
Discount Rate %     = DIVIDE([Discounted Orders], [Total Orders], 0)

Total Items         = CALCULATE(DISTINCTCOUNT(retail_store_sales[Item]),
                        retail_store_sales[Item] <> "Unknown Item")
Avg Units per Item  = DIVIDE(CALCULATE(SUM(retail_store_sales[Quantity]),
                        retail_store_sales[Item] <> "Unknown Item"), [Total Items])
Top Item Units      = MAXX(VALUES(retail_store_sales[Item]), [Total Units Sold])

Top Selling Item =
VAR FilteredItems =
    FILTER(VALUES(retail_store_sales[Item]),
        NOT(ISBLANK(retail_store_sales[Item])) &&
        retail_store_sales[Item] <> "Unknown Item")
VAR TopItemTable = TOPN(1, FilteredItems, [Total Units Sold], DESC)
RETURN CONCATENATEX(TopItemTable, retail_store_sales[Item], ", ")
```

Only three measures read the data directly (Total Revenue, Total Orders, Total Units Sold); all others are built from them. `DIVIDE` returns 0 instead of an error when a slicer selection has no orders.

---

## 📈 Power BI Dashboard Overview

The report has **three pages**.

### Page 1 – Executive Sales & Revenue Overview
- Year and Location slicers
- KPI cards: **Total Orders (13K)**, **Avg Order Value (130.11)**, **Total Units Sold (70K)**, **Total Revenue ($1.64M)**
- Monthly Revenue Trend (area chart)
- Total Revenue by Location (column chart)
- Revenue by Product Category (bar chart)
- Weekday vs Weekend Revenue (column chart)

### Page 2 – Customer, Payment & Discount Performance
- Location, Year and Category slicers
- KPI cards: **Avg Units per Order (5.56)**, **Discount Rate % (33.6%)**, **Discounted Orders (4,219)**, **Total Units Sold (70K)**
- Units Share by Payment Method (pie chart)
- Discounted Orders by Year (area chart)
- Order Share by Payment Method & Discount Status (100% stacked column chart)
- Total Units Sold by Discount Status (column chart)

### Page 3 – Item Performance & Sales Explorer
- Category and Location slicers
- KPI cards: **Top Item Units (676)**, **Avg Units per Item (314.45)**, **Top Selling Item (Item_2_Bev)**, **Total Items (200)**
- Avg Spent per Unit and Total Units Sold by Item and Category (scatter plot)
- Total Units Sold by Category (treemap)
- Category & Item Revenue Matrix (expandable matrix)

---

## 💡 Key Insights

### Overview
- **12,575** orders generated **$1.64M** in revenue and **69,900** units, with an average order value of **130.11** and **5.56** units per order.
- Online (**$831.15K**) and In-Store (**$805.05K**) bring almost equal revenue.
- Butchers (**$217.40K**) and Electric Household Essentials (**$213.40K**) lead in revenue; Milk Products (**$190.88K**) is lowest. Unit volumes are steady across all 8 categories (8,465 to 8,873).
- Item_2_Bev is the top-selling item with **676** units; across **200** items the average is **314.45** units per item.
- Monthly revenue is steady at roughly **$40K to $52K** (peak of about $56K in January 2022). The drop in January 2025 is due to partial data.

### Descriptive
- Cash (34.37%), Digital Wallet (32.9%) and Credit Card (32.74%) are used in almost equal shares.
- Regular Price orders account for 46K units and Discounted orders for 23K units.
- Weekday revenue (**$1,164.87K**) is higher in total than weekend revenue (**$471.32K**).

### Diagnostic
- Revenue is stable because demand is spread across categories, channels and payment methods, not one product line.
- Weekday revenue is higher in total only because weekdays cover five days against two; revenue per day is about the same.
- Price and quantity have almost no link, so price does not decide how many units an item sells.
- ⚠️ 4,199 orders have no discount information and were counted as Regular Price, so the 33.6% discount rate is a lower bound. Among the 8,376 orders with a known status, about **50.4%** were discounted.

### Predictive (indicative – no formal model built)
- Monthly revenue should stay in roughly the same $40K to $52K band under normal operations.
- Item-level demand is better forecast from each item's own sales history than from its price.
- **Next step:** a forecasting model for monthly revenue once full-year 2025 data is available.

---

## 🚀 Business Recommendations

1. **Keep inventory strong in both channels** – Online and In-Store perform almost equally.
2. **Keep inventory and staffing consistent on all days** – daily sales are similar on weekdays and weekends.
3. **Forecast item demand from item history** – price does not predict units sold.
4. **Review margins on discounted orders** before expanding discount offers.
5. **Record discount information for every order** so discount impact can be measured fully.
6. **Track full-year 2025 data** against the 2022 to 2024 baseline.

---

## ⚠️ Limitations

- 1,213 records have no item name (Unknown Item, 7,011 units); they are left out of item-level metrics but kept in revenue, order and unit totals.
- 4,199 orders (33%) have no discount information and were counted as Regular Price.
- 2025 contains only partial data, and the dataset has no cost or profit information, so margins cannot be measured.
- No predictive model has been trained yet.

---

## 🏁 Conclusion

Python and Power BI worked well together for an end-to-end analysis, from a raw CSV file to an interactive dashboard. Revenue of **$1.64M** is balanced across Online and In-Store channels, payment methods and product categories, and price does not decide how many units an item sells. Fixing the data gaps (Unknown Items and missing discount information) and tracking full-year 2025 data would make the next analysis stronger.

---

## 👩‍💻 Author

**Sivasri S**
Aspiring Data Analyst

- 🐙 GitHub: [sivasri0507](https://github.com/sivasri0507/Retail-Sales-Analysis)
