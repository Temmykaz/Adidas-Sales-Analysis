# Adidas Sales Database Analysis

This repository contains an analysis of the **Adidas Sales Database** dataset sourced from Kaggle.  
The dataset covers retailer transactions from **2020 to 2021** across multiple regions and sales methods.

---

## 📊 Dataset Overview

- **Rows:** 9,648  
- **Columns:** 14  
- **Date Range:** Jan 2020 – Dec 2021  
- **Total Sales:** 899,902,125.00  
- **Unique Retailers:** 6  

**Key Columns:**  
- Retailer, Retailer ID, Invoice Date, Region, State, City  
- Product, Price per Unit, Units Sold, Total Sales, Operating Profit, Operating Margin, Sales Method  

---

## 📸 Dashboard Preview

![Adidas Sales Dashboard](dashboard.png)

---

## 🗂 Sheets in the Excel File

1. **Data Sales Adidas** – The raw transactional dataset.  
2. **Calculations** – Pivot tables and aggregated calculations supporting the dashboard.  
3. **Dashboard** – Visual overview and insights from the data.  

---

## 🔎 Dashboard Highlights

Based on the pivot tables and visualizations in the Dashboard sheet:  
- **Top Retailers by Sales:**  
  1. West Gear — 242,964,333  
  2. Foot Locker — 220,094,720  
  3. Sports Direct — 182,470,997  
  4. Kohl's — 102,114,753  
  5. Amazon — 77,698,912  

- **Regional Performance:** Sales are distributed across multiple U.S. regions, with notable spikes in key metro states.  
- **Sales Methods:** Both **Online** and **In-store** channels are represented, enabling channel performance comparison.  
- **Trends:** Consistent monthly sales with noticeable seasonal peaks.  

---

## 📈 Analysis Approach

- Cleaned headers and standardized column names.  
- Converted `Invoice Date` to datetime for accurate time-series analysis.  
- Aggregated `Total Sales` by **Retailer**, **Region**, and **Year**.  
- Compared online vs. in-store sales performance.  
- Verified pivot table calculations from the **Calculations** sheet.  

---

## 🚀 Key Insights

- **West Gear, Foot Locker, and Sports Direct** dominate Adidas retail sales in the dataset.  
- **2020 vs 2021:** Both years showed strong performance, with some seasonal spikes likely tied to promotions or holidays.  
- **Amazon ranks 5th**, showing Adidas’s direct-to-consumer online channel has growth potential.  
- Operating Profit and Margins vary across retailers, suggesting negotiation and distribution strategies impact profitability.  

---

## 📌 Next Steps

- Extend analysis by adding **visualizations in Power BI / Tableau**.  
- Explore **profitability per region** in more detail.  
- Perform a **time-series forecast** of Adidas sales for 2022+.  

---

## 📁 Repository Contents

- `Adidas Sales - Report.xlsx` — Source dataset with raw data, calculations, and dashboard.  
- `README.md` — This project documentation and analysis summary.  
- `dashboard.png` — Dashboard screenshot included in the README.  

---

## 🙌 Credits

- **Dataset Source:** Kaggle – Adidas Sales Database  
- **Analysis & Dashboard:** Created using Excel (Pivot Tables, Charts, Dashboard design).  

---

💡 Feel free to fork, explore, and enhance the analysis!
