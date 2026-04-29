# 📊 CEE Market Intelligence Dashboard for MNC Expansion

## 🧭 Project Overview

This project develops a **market intelligence dashboard** to evaluate Central & Eastern European (CEE) countries as potential expansion markets for multinational companies (MNCs).

The analysis integrates **SQL, Excel, and Power BI** to simulate a real-world consulting workflow — transforming raw economic and consumer data into actionable strategic insights.

The final output is an **interactive Power BI dashboard** designed to support **market entry decisions** across the CEE region.

---

## 🎯 Business Objective

To identify the most attractive CEE markets for multinational expansion based on:

* Economic performance
* Foreign direct investment (FDI) trends
* Consumer market potential
* Business environment indicators

---

## 🌍 Markets Analyzed

* Poland
* Czech Republic
* Hungary
* Romania
* Slovakia
* Bulgaria
* Serbia
* Croatia

---

## 🧱 Project Architecture

### 1️⃣ Data Layer — SQL (SQLite)

A structured relational database was created using SQLite, consisting of five core tables:

* `countries` — country profiles (EU membership, currency, population)
* `economic_indicators` — GDP, growth, inflation, unemployment
* `fdi_investment` — FDI inflows and leading sectors
* `consumer_market` — spending, middle class, e-commerce, internet usage
* `market_scores` — business environment and attractiveness indicators

---

### 2️⃣ Analysis Layer — SQL Queries

SQL was used to extract and analyze key insights, including:

* GDP ranking and growth trends
* Top FDI destinations
* Consumer market comparisons
* Multi-table joins for full market scorecards
* Aggregations using `SUM`, `AVG`, and `GROUP BY`

---

### 3️⃣ Business Logic Layer — Microsoft Excel

Excel was used as the core business analysis tool to transform SQL outputs into decision-ready insights:

* Data cleaning and structuring of exported SQL tables
* Use of **XLOOKUP / VLOOKUP** to merge datasets across multiple sheets
* Creation of **Pivot Tables** for GDP trends, FDI analysis, and consumer insights
* Development of **Pivot Charts** for quick visual exploration
* Calculation of **year-over-year (YoY) growth rates**
* Design of a **composite MNC Market Attractiveness Score** using weighted metrics
* Application of **conditional formatting** (color scales, data bars) for quick comparison

**Key Excel functions:**
`XLOOKUP` · `VLOOKUP` · `SUM` · `AVERAGE` · `ROUND` · growth formulas

---

### 4️⃣ Visualization Layer — Power BI

Power BI was used to create an interactive dashboard with:

#### 📍 Market Overview

* GDP comparison by country
* Economic size and growth trends

#### 📍 Investment Attractiveness

* FDI inflows by country
* Ease of doing business
* Composite attractiveness ranking

#### 📍 Consumer Market Insights

* Consumer spending vs e-commerce penetration
* Middle class distribution

#### 📍 Final Recommendation Dashboard

* Fully interactive ranking table
* Filters (year, EU membership, country)
* Strategic comparison of all markets

---

## 📊 Key Insights

* The Czech Republic ranks highest in overall market attractiveness due to strong economic stability and business environment
* Poland represents the largest market by GDP and attracts the highest FDI inflows
* Romania shows the fastest growth in consumer market potential
* EU member states offer greater regulatory stability and lower entry risk
* Digital adoption (e-commerce and internet usage) is rapidly increasing across all markets

---

## 🛠️ Tools & Technologies

* **SQL (SQLite)** — data storage and querying
* **Microsoft Excel** — data cleaning, modeling, and business analysis
* **Power BI** — interactive dashboard and data visualization

---

## 📁 Repository Structure

```
cee-market-intelligence-dashboard/
│
├── cee_market_data.db              # SQLite database
├── queries.sql                    # SQL queries for analysis
├── CEE_Market_Intelligence.xlsx   # Excel analysis, pivots, and scoring model
├── powerbi_dashboard.pbix         # Power BI dashboard file
└── README.md                      # Project documentation
```

---

## 📚 Data Sources

* World Bank Open Data
* UNCTAD Investment Reports
* Eurostat
* Public economic datasets

*Note: Data has been approximated and structured for educational and portfolio purposes.*

---

## 🎓 Skills Demonstrated

### Data Analysis & Tools

**SQL (SQLite)**

* SELECT, WHERE, JOIN, GROUP BY, ORDER BY
* Aggregations (SUM, AVG)
* Multi-table relational queries

**Microsoft Excel**

* XLOOKUP / VLOOKUP for data integration
* Pivot Tables and Pivot Charts
* Growth rate calculations (YoY)
* Weighted scoring models
* Conditional formatting and business dashboards

**Power BI**

* Interactive dashboard development
* KPI visualization and ranking analysis
* Slicers and dynamic filtering

---

## 💼 Use Case

This project simulates how a consulting firm or strategy team would:

* Evaluate international expansion opportunities
* Compare emerging markets
* Present data-driven recommendations to stakeholders

---

## 📌 Notes

This is a portfolio project designed to demonstrate **data analysis, business thinking, and visualization skills** in a consulting-style framework.
