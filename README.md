# 🛒 Store Sales - Power BI Dashboard

A comprehensive **Power BI Sales Analytics Dashboard** built on retail store data, covering product performance, sales trends, profit analysis, and customer-level order details.

---

## 📋 Project Overview

This dashboard answers 8 key business questions using interactive visualizations, DAX measures, and drill-through features:

1. Top/Bottom 5 products by Sales, Profit, and Quantity Sold
2. Sales trends over time — daily, monthly, quarterly, and annually
3. Relationship between Sales and Profit
4. Compare Sales/Profit/Quantity Sold between any two user-selected periods
5. Average discount offered in each promotion/discount category
6. Total number of orders
7. Detailed order-level table filtered by Product, Date, Customer ID, and Promotion
8. Sales distribution across different cities

---

## 📁 Data Model

The report uses a **Star Schema** with the following tables:

| Table | Type | Key Fields |
|---|---|---|
| `Fact Table` | Fact | Order ID, CustomerID, ProductID, PromotionID, Date, Total Sales, Net Sales, Profit, Discount Value, Discount Percentage, Units Sold |
| `Dim Customers` | Dimension | Customer ID, Customer Name, City, State, Pincode, EmailID, Phone Number |
| `Dim Product` | Dimension | ProductID, Product Name, Product Line, Price Per Unit (INR) |
| `Dim Promotion` | Dimension | PromotionID, Promotion Name, Ad Type, Coupon Code, Percentage, Price Reduction Type |
| `Date Table 1` | Date | Date 1 (used for Period 1 comparison) |
| `Date Table 2` | Date | Date 2 (used for Period 2 comparison) |
| `Measure Table` | Measures | Total Profit, Sum of Net Sales, Quantity Sold |

---

## 📊 Dashboard Pages

### Page 1 — Top/Bottom 5 Analysis
![Top/Bottom 5 Analysis](images/Top%20%26%20Bottom%205%20analysis.png)

Displays **six horizontal bar charts** side by side showing:

- **Top 5 Products by Sales** — Apple iPhone 14, Apple MacBook Air, Sony Bravia 55" TV, Samsung Galaxy S21, HP Pavilion Laptop
- **Bottom 5 Products by Sales** — Tupperware Lunch Box, L'Oreal Shampoo, Nivea Body Lotion, Dove Soap Pack, Colgate Toothpaste
- **Top 5 Products by Quantity Sold**
- **Bottom 5 Products by Quantity Sold**
- **Top 5 Products by Profit**
- **Bottom 5 Products by Profit**

> 💡 DAX used for dynamic Top N / Bottom N ranking using `RANKX()` and calculated measures.

---

### Page 2 — Overview Sales

![Overview Sales](screenshots/page2_overview.png)

A summary page with four key visuals:

- **Profit V/s Net Sales** — Scatter plot showing a strong positive correlation between profit and net sales across all orders
- **Numbers of Orders** — KPI card displaying total order count (**3,510 orders**)
- **Sales by City** — Bing Maps visual plotting bubble sizes based on sales volume across Indian cities (Delhi, Mumbai, Bangalore, Chennai, Kolkata, Pune, Indore, etc.)
- **Sales Trend by Period** — Line/Bar combo chart showing monthly sales from **2020 to 2024**, revealing seasonality and peaks

> 💡 DAX measures used: `Total Sales`, `Total Profit`, `Net Sales`, and `COUNT(Order ID)` for order count.

---

### Page 3 — Comparison Sales & Profits

![Top Bottom Analysis](images/top_bottom_5_analysis.png)

An interactive **period comparison page** that lets users select two independent date ranges and compare:

- **Total Sales** — Period 1 vs Period 2 (bar chart)
- **Total Profit** — Profit 1 vs Profit 2 (bar chart)
- **Total Quantity Sold** — Quantity 1 vs Quantity 2 (bar chart)

Two separate **date slicer controls** (Date Filter 1 and Date Filter 2) drive the comparison. Each filter connects to its own `Date Table`, allowing fully independent period selection.

> 💡 DAX used: `CALCULATE()` with `USERELATIONSHIP()` to switch between Date Table 1 and Date Table 2 for separate measures — `Sale 1`, `Sale 2`, `Profit 1`, `Profit 2`, `Quantity 1`, `Quantity 2`.

---

### Page 4 — Edit Interaction (Period Comparison — Alternate Layout)

![Edit Interaction](screenshots/page4_editinteraction.png)

An alternate layout of the comparison page showing **side-by-side panels**:

- Left panel: Metrics for **Date Filter 1** (user-selected range)
- Right panel: Metrics for **Date Filter 2** (user-selected range)
- Visuals: Total Sales, Total Profit, Total Quantity Sold — each as a horizontal bar for quick comparison

This page demonstrates **Edit Interactions** used in Power BI to control which visuals respond to which slicers.

---

### Page 5 — Table Visual (Order Detail)

![Table Visual](screenshots/page5_tablevisual.png)

A fully filterable **order-level detail table** displaying every transaction with:

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Order ID | Transaction order number |
| Product ID | Product reference |
| PromotionID | Applied promotion code |
| Date (dd/mm/yyyy) | Order date |
| Sum of Discount Percentage | Discount % applied |
| Sum of Discount Value | Discount amount in INR |
| Sum of Price Per Unit | Price before discount |
| Sum of Net Sales | Revenue after discount |
| Sum of Total Sales | Gross sales amount |

**Filter dropdowns** at the top allow filtering by:
- **Date**
- **Customer Name**
- **Promotion Name**
- **Product Name**

A **Total row** at the bottom aggregates all visible filtered records.

> 💡 This page supports **drill-through** from other pages — click on any product or customer to land here with pre-applied filters.

---

## 🧮 Key DAX Formulas Used

```dax
-- Total Sales
Total Sales = SUM('Fact Table'[Total Sales])

-- Total Profit
Total Profit = SUM('Fact Table'[Profit])

-- Net Sales
Net Sales = SUM('Fact Table'[Net Sales])

-- Quantity Sold
Quantity Sold = SUM('Fact Table'[Units Sold])

-- Total Orders
Total Orders = COUNTROWS('Fact Table')

-- Top N Ranking (used for Top/Bottom 5 visuals)
Product Rank Sales = RANKX(ALL('Dim Product'), [Total Sales], , DESC, Dense)

-- Period 1 Sales (uses Date Table 1)
Sale 1 = CALCULATE([Total Sales], USERELATIONSHIP('Date Table 1'[Date 1], 'Fact Table'[Date (dd/mm/yyyy)]))

-- Period 2 Sales (uses Date Table 2)
Sale 2 = CALCULATE([Total Sales], USERELATIONSHIP('Date Table 2'[Date 2], 'Fact Table'[Date (dd/mm/yyyy)]))

-- Average Discount by Promotion Category
Avg Discount = AVERAGE('Fact Table'[Discount Percentage])
```

---

## 🗂️ File Structure

```
Store-Sales-PowerBI/
│
├── Store_Data.xlsx          # Raw source data (Fact + Dimension tables)
├── StoreReport.pbix         # Power BI report file
├── README.md                # Project documentation
│
└── screenshots/
    ├── page1_topbottom5.png
    ├── page2_overview.png
    ├── page3_comparison.png
    ├── page4_editinteraction.png
    └── page5_tablevisual.png
```

---

## 🚀 How to Run

1. Clone or download this repository
2. Open `StoreReport.pbix` in **Power BI Desktop**
3. If prompted, re-link the data source to `Store_Data.xlsx`
4. Refresh the data model
5. Explore all 5 report pages using the tabs at the bottom

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Report building and visualization
- **DAX (Data Analysis Expressions)** — Calculated measures and columns
- **Power Query (M Language)** — Data transformation and shaping
- **Bing Maps** — Geo-visualization of city-level sales
- **Excel (.xlsx)** — Source data file

---

## 📌 Key Insights

- 📱 **Apple iPhone 14** is the top product by both Sales and Profit
- 🧴 **Tupperware Lunch Box** has the highest volume in bottom products but still generates significant sales (~26K)
- 🏙️ Major sales concentration in metro cities — **Delhi, Mumbai, Bangalore**
- 🏷️ **Weekend Flash Sale** offers the highest average discount (~23K avg discount value)
- 📈 Sales show consistent growth from 2020–2024 with visible seasonal peaks

---

## 👤 Author

Built as part of a Power BI data visualization project using retail store transactional data.
