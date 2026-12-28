# 🚀 Kickstarter Crowdfunding Analytics — Power BI Dashboard

An interactive, 4-page **Power BI** dashboard analyzing **375K Kickstarter projects** totaling **$3.4B in pledged funding** and **40M backers**. Built to help **creators, analysts, and stakeholders** understand what drives crowdfunding success, identify high-performing categories, and avoid common pitfalls of failed campaigns.

---

## 🖼️ Dashboard Preview

### Overview
![Overview](screenshots/01-overview.png)

### Successful Projects Analysis
![Successful Projects Analysis](screenshots/02-successful-projects.png)

### Failed Projects Analysis
![Failed Projects Analysis](screenshots/03-failed-projects.png)

### Backers Analysis
![Backers Analysis](screenshots/04-backers-analysis.png)

---

## 📊 Executive Snapshot (Key KPIs)
* **Total Projects:** 375K
* **Total Pledged:** $3.4B | **Total Goal:** $17.2B
* **Successful Projects:** 134K (**35.71%** success rate)
* **Failed Projects:** 198K (**52.72%** failure rate)
* **Total Backers:** 40M (**35M** on successful projects vs. **3M** on failed projects)[cite: 11, 12, 13, 14]

---

## 🧭 Report Pages (4 Interactive Pages)
1. **Overview:** Top 5 projects by pledged amount (**Pebble Time** leading at **$20M**), Top 10 projects by country (**United States** leading at **293K**), successful vs. failed projects by category, total projects launched by year (peaking at **75K** in **2015**), and category volume treemap.
2. **Successful Projects Analysis:** Breakdown of **134K** successful projects (**35.71%** rate, **$3.0B** pledged vs. **$1.3B** goal), interactive decomposition tree by Country/Category/Subcategory, pledged vs. goal by subcategory (**Product Design** leading at **$577.05M**), and average goal vs. average pledged by category.
3. **Failed Projects Analysis:** Deep-dive into **198K** failed projects (**52.72%** rate, **$12.5B** goal vs. **$261.1M** pledged), decomposition tree of failure drivers, and category-level average goal vs. pledged comparison.
4. **Backers Analysis:** Total backers by country (**United States** leading at **33.1M**), category (**Games** at **11M**, **Design** at **7M**), subcategory (**Product Design** at **6.2M**, **Tabletop Games** at **6.0M**), backers by project status, and global geographic distribution map.[cite: 11, 12, 13, 14]

---

## 🔍 Key Business Insights
* **Unrealistic Goals Drive Failure:** Failed campaigns asked for **$12.5B** in total goals (average goal of **$122.77K** in *Film & Video* and **$120.34K** in *Technology*) but only raised **$261.1M**, whereas successful campaigns kept average goals much more attainable (**$26K** in *Technology*, **$15K** in *Design* and *Games*).
* **Heavy Geographic Concentration:** The **United States** dominates both project volume (**293K** projects) and backer engagement (**33.1M** backers), followed by the **United Kingdom** (**34K** projects, **2.86M** backers) and **Canada** (**15K** projects, **1.30M** backers).
* **Category Performance Split:** **Music** (**24K** successful vs. smaller failed count) and **Comics** show strong success efficiency, while **Technology** (**21K** failed vs. **6K** successful) and **Food** (**16K** failed vs. **6K** successful) carry significantly higher failure risk.
* **Backer Engagement:** **87.5%** of all backers (**35M** out of **40M**) supported successful campaigns, with **Games** (**11M** backers) and **Product Design** (**6.2M** backers) generating the highest community momentum.
* **Historical Trend:** Project launches grew rapidly from **1K** (2009) to a peak of **75K** in **2015**, before gradually declining to **53K** in **2017**.[cite: 11, 12, 13, 14]

---

## 🛠️ Tools & Skills Demonstrated
* **Microsoft Power BI Desktop**
* **Power Query** (Data Cleaning & Transformation)
* **DAX** (KPI Measures, Success/Failure Rates, Aggregations)
* **Data Visualization & Storytelling** (Decomposition Trees, Treemaps, Area Charts, Maps, Clustered/Stacked Bar Charts, and Interactive Navigation)

---

## 📁 Repository Contents
* `data/` — Power BI report file (`.pbix`) and raw dataset (`.csv`)
* `screenshots/` — Preview images of all 4 dashboard pages (`01-overview.png` to `04-backers-analysis.png`)

---

## 🚀 How to Use
1. Download the `.pbix` file from the `data/` folder.
2. Open it in **Power BI Desktop**.
3. Use the left navigation panel or bottom page tabs to explore Overview, Successful Projects, Failed Projects, and Backers Analysis.
