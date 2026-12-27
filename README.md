# 🌱 Soybean Market Price Analysis Dashboard

## 📌 Project Overview

This project analyzes historical soybean mandi (market) prices across India using **MySQL** and **Power BI**. The objective is to identify seasonal price trends, compare market performance across states, and generate business insights that can support farmers, traders, and agricultural analysts in making informed decisions.

The project follows a complete data analytics workflow from data cleaning to interactive dashboard creation.

---

## 🚀 Features

- Analysis of **1.19+ million soybean price records**
- Data cleaning and preprocessing
- SQL-based data analysis using MySQL
- SQL Views for optimized reporting
- Interactive Power BI dashboard
- Seasonal and yearly price trend analysis
- State-wise market comparison
- Top-performing market identification
- Business insights for agricultural decision-making

---

## 🛠️ Tech Stack

- **Database:** MySQL
- **Query Language:** SQL
- **Visualization:** Power BI
- **Data Processing:** Python (Google Colab)
- **Dataset:** Indian Agricultural Market (Mandi) Price Dataset

---

## 📂 Project Workflow

1. Data Collection
2. Data Cleaning & Preprocessing
3. Import Data into MySQL
4. SQL Analysis
5. Create SQL Views
6. Connect MySQL with Power BI
7. Build Interactive Dashboard
8. Generate Business Insights

---

## 🗄️ Database Schema

Main Table:

- `soyabean_prices`

Important Columns:

- State
- District
- Market
- Commodity
- Variety
- Grade
- Arrival_Date
- Min_Price
- Max_Price
- Modal_Price
- Year
- Month
- Month_Name

---

## 📊 SQL Views

The dashboard is built using the following SQL views:

- **monthly_price_trend**
- **yearly_price_trend**
- **state_price_analysis**
- **top_markets**

These views reduce query complexity and improve dashboard performance.

---

## 📈 Dashboard Highlights

### KPI Cards

- Average Soybean Price
- Highest Recorded Price
- States Covered
- Markets Covered

### Visualizations

- Monthly Price Trend
- Year-wise Price Trend
- State-wise Average Price Comparison
- Top 10 Markets by Average Price

### Filters

- State Slicer

---

## 🔍 Key Insights

- Average soybean prices show clear seasonal variation.
- Prices generally peak during **April**.
- Lower average prices are observed during **October–November**.
- Significant price differences exist across Indian states and markets.
- Historical market trends can support better selling and procurement decisions.

---

## 📁 Project Structure

```text
Soybean-Market-Price-Analysis/
│
├── data/
│   └── soyabean_clean.csv
│
├── sql/
│   ├── create_database.sql
│   ├── analysis_queries.sql
│   └── create_views.sql
│
├── powerbi/
│   └── Soybean_Price_Dashboard.pbix
│
├── images/
│   └── dashboard.png
│
└── README.md
```

---

## 📷 Dashboard Preview

> Add a screenshot of your Power BI dashboard in the `images` folder and update this section.

Example:

```markdown
![Dashboard](images/dashboard.png)
```

---

## 🎯 Future Improvements

- Price forecasting using Machine Learning
- District-level drill-down analysis
- Interactive map visualization
- Dynamic date filters
- DAX measures for advanced KPIs
- Real-time market data integration

---

## 👩‍💻 Author

**Sakshi Patil**

B.Tech Computer Science & Engineering (Data Science)

---

## ⭐ If you found this project useful, consider giving it a star!
