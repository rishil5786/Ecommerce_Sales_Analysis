<p align="center">
  <img src="cover.png" width="100%">
</p>

# 🛒 Ecommerce Sales Analysis — Python, MySQL & Power BI

> An end-to-end data analytics project analyzing 5,000 ecommerce transactions to uncover sales trends, customer behavior, regional performance, and actionable business insights.

---

## 📌 Project Summary

| Feature | Details |
|---|---|
| 📦 Dataset | 5,000 Ecommerce Transactions (`2023-10-04` to `2025-10-03`, 0 missing values) |
| 🛠️ Tools | Python (Pandas), MySQL, Power BI |
| 📊 Dashboard | Interactive Power BI Dashboard (`Ecommerce_Sales_Analysis.pbix`) |
| 🧹 Data Cleaning | ✅ Completed (standardized 14 columns across 5,000 orders) |
| 📈 EDA | Exploratory Data Analysis (`Ecommerce_Sales.ipynb`) |
| 🗄️ SQL Queries | 10 Business Queries (`Ecommerce_Sales_Analysis_sql_queries.sql`) |

---

## 🏆 Key Results & Business Metrics (Resume Highlights)

- **Overall Performance (5,000 Orders | 4,844 Unique Customers | 14,963 Units Sold)**:
  - **Total Sales**: `533,666,024.35` | **Total Profit**: `79,708,734.91` | **Average Order Value**: `106,733.20`
- **Regional Breakdown**:
  - **North** led with `143,578,200` Sales (`21,343,004.33` Profit), followed by **East** (`135,811,600` Sales / `20,532,558.12` Profit), **West** (`131,046,000` Sales / `19,580,123.14` Profit), and **South** (`123,230,200` Sales / `18,253,049.32` Profit).
- **Top Categories by Profit** (across 10 categories & 50 sub-categories):
  - **Furniture** (`8,693,087.03`), **Home Decor** (`8,556,846.94`), **Clothing** (`8,445,750.29`), **Books** (`8,076,273.29`), and **Electronics** (`8,042,133.88`). *(By total Sales, Home Decor ranked #1 at `57,233,222.35`, followed by Furniture at `56,647,187.90`.)*
- **Top 5 Cities by Sales** (across 20 cities):
  - **Bangalore** (`29,989,840.85`), **Lucknow** (`29,901,483.40`), **Guwahati** (`29,606,888.90`), **Chandigarh** (`29,331,057.35`), and **Jaipur** (`29,319,402.90`).
- **Discount & Payment Insights**:
  - Discount vs. Profit showed a weak negative Pearson correlation (`-0.0885`).
  - Payment modes were evenly distributed across all 5,000 orders: **Net Banking** (`1,010`), **COD** (`1,005`), **Debit Card** (`1,003`), **Credit Card** (`994`), and **UPI** (`988`).

---

## 🎯 Problem Statement

Businesses generate thousands of ecommerce transactions daily, making it difficult to identify:
- Sales trends over time
- Profitable product categories
- Customer purchasing behavior
- Regional performance differences

This project transforms raw transaction data into **meaningful business insights** using Python, MySQL, and Power BI.

---

## 📊 Dataset Information

| Attribute | Details |
|---|---|
| 📦 Total Orders | 5,000 |
| 🌍 Regions | North, South, East, West |
| 🛍️ Categories | Multiple Product Categories |
| 💳 Payment Modes | COD, Credit Card, Debit Card, Net Banking, UPI |
| 📅 Period | `2023-10-04` to `2025-10-03` |

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| **Language** | Python, SQL |
| **Database** | MySQL |
| **Python Libraries** | Pandas |
| **Visualization** | Power BI |
| **Environment** | Jupyter Notebook |
| **Version Control** | Git & GitHub |

---

## 🔄 Project Workflow

```
Raw Ecommerce Data
        │
        ▼
Data Cleaning & Preprocessing (Python)
        │
        ▼
Exploratory Data Analysis (Python)
        │
        ▼
SQL Business Analysis (MySQL)
        │
        ▼
Power BI Dashboard
        │
        ▼
Business Insights & Reporting
```

---

## 🐍 Python Analysis

Python was used for data preprocessing and exploratory analysis.

### Tasks Performed

- 🧹 Cleaned missing, duplicate, and inconsistent data
- 📊 Exploratory Data Analysis (EDA)
- 📈 Sales and profit trend analysis
- 📦 Category & sub-category breakdown
- 🌍 Regional performance comparison
- 💳 Payment mode distribution
- 📅 Monthly and daily sales trends

---

## 🗄️ SQL Analysis

SQL was used to answer key business questions from the cleaned dataset.

### Queries Performed

| # | Query |
|---|---|
| 1 | 💰 Top 5 customers by total spending |
| 2 | 🛒 Best-selling product categories |
| 3 | 🌍 Regional sales breakdown |
| 4 | 📈 Monthly revenue trends |
| 5 | 💳 Payment mode distribution |
| 6 | 📦 Product quantity analysis |
| 7 | 📅 Daily sales patterns |
| 8 | 💹 Profit margin by region |

---

## 📊 Power BI Dashboard

The cleaned data was visualized in Power BI for interactive business reporting.

### Dashboard Features

- 📦 Total Orders KPI Card
- 💰 Total Sales KPI Card
- 📈 Average Order Value
- 📊 Monthly Sales & Profit Trend (Line Chart)
- 🛍️ Sales by Category (Bar Chart)
- 🌍 Profit by Region (Map / Bar)
- 💳 Payment Mode Distribution (Pie Chart)

---

## 💡 Key Business Insights

- 🏆 Top product categories drive the majority of revenue
- 📈 Sales remained consistent across most months with seasonal peaks
- 🌍 Significant regional performance differences were identified
- 💳 Payment methods are almost equally distributed across customers
- 📦 Certain categories present untapped growth opportunities
- 📊 Interactive dashboard enables faster, data-driven decisions

---

## 📂 Project Structure

```
Ecommerce_Sales_Analysis/
│
├── Ecommerce_Sales.ipynb                   # Python EDA & analysis
├── Ecommerce_Sales_Analysis.pbix           # Power BI dashboard
├── Ecommerce_Sales_Analysis_sql_queries.sql # SQL business queries
├── Ecommerce_Sales_Data_2024_2025.xlsx     # Raw dataset
├── cover.png                               # Project cover image
└── README.md                               # Project documentation
```

---

## 🚀 Future Improvements

- 🌐 Deploy Power BI dashboard online (Power BI Service)
- 📱 Build an interactive web app with Streamlit
- 📈 Predict future sales using Machine Learning (ARIMA, Prophet)
- 🤖 Add AI-powered business recommendations
- ☁️ Connect to a live ecommerce database for real-time analytics

---

## 📜 License

This project is licensed under the **MIT License** — free to use, modify, and distribute for learning purposes.

---

<p align="center">
⭐ If you found this project helpful, consider giving it a star on GitHub!
</p>
