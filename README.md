<h1> Power BI Dashboard -- Retail Store Analysis<h1/>

## 🔎 Introduction

This project analyzes **retail store performance** using data sourced
from **[Kaggle](https://www.kaggle.com/)**.
The goal is to uncover insights such as:
- How **discounts, weather, and holidays** impact sales
- Which **categories and stores** drive revenue
- How to optimize **inventory vs demand**
- Competitor price positioning vs retail store pricing

Dashboards were built in **[Power BI](https://powerbi.microsoft.com/)**, with initial exploration in
**[Excel](https://www.microsoft.com/en-us/microsoft-365/excel)**, to create interactive insights for decision-making.

------------------------------------------------------------------------

## 📂 Repository Contents

-   **data.csv** → Raw dataset (Kaggle source)
-   **dashboard.pbix** → Power BI dashboard file
-   **Retail project.pptm** → PowerPoint presentation of insights
-   **analysis.png** → Snapshot of overall dashboard
-   **README.md** → Project documentation

------------------------------------------------------------------------

## 🛠️ Tools & Technologies

-   **Power BI** → Interactive dashboards & visualizations
-   **Excel** → Data cleaning & exploration
-   **CSV (Kaggle dataset)** → Raw retail data
-   **PowerPoint** → Presentation of findings

------------------------------------------------------------------------

## 📊 Dashboard Overview

### Visualizations & Why They Were Used

-   **Line Chart** → Competitor Price vs Discounted Price
    -   To show how discounts improve competitiveness compared to
        market prices.
-   **Stacked Bar Chart** → Sales by Region & Weather Condition
    -    To visualize how external factors (weather/region)
        influence sales.
-   **Column Chart** → Holiday vs Non-Holiday Sales
    -    To compare seasonal uplift during holidays.
-   **Clustered Bar Chart** → Units Sold & Inventory by Category & Store
    -   To highlight overstock/understock patterns across product
        categories.
-   **Line Chart** → Monthly Sales & Units Trend (2022--2024)
    -    To detect seasonal patterns and growth trends.
-   **Cards/KPIs** → Sales vs Target, Inventory Levels vs Goal
    -   To quickly communicate key performance metrics.
-   **Pie/Donut Chart** → Sales distribution by Weather Condition
    -    To show proportion of sales by environmental factor.
-   **Table/Matrix** → Sales with/without Discounts per Category
    -   To provide granular breakdowns where exact values
        matter.
-   **Decomposition Tree** → Inventory by Category → Product → Store
    -   To allow drill-down from high-level to product/store
        level.

------------------------------------------------------------------------

## 📸 Dashboard Snapshot

*[Retail store overanalysis dashboard](https://github.com/A8094/Retail-store-Power-Bi-dashboard/blob/main/Retail%20store%20overall%20analysis%20dashboard%20PNG.png)*

------------------------------------------------------------------------

## 📈 Key Insights

-   Discounts improve competitiveness when **competitor prices \>
    \$55**.
-   **Sunny weather** boosts sales in East & South, while **Snowy**
    boosts West.
-   Holidays significantly uplift sales, especially in the **South
    region**.
-   **Furniture & Electronics** drive sales, while **Clothing & Toys**
    show overstock.
-   Inventory is **+49,854% above target**, showing massive stock
    imbalance.
-   Forecasting model achieved **97% accuracy** (vs 90% target).
-   Achieved **96% of sales target** (\$494.97M vs \$513.14M).

------------------------------------------------------------------------

## 🚀 How to Use This Repository

1.  Download or clone the repository.
2.  Open **dashboard.pbix** in Power BI Desktop to interact with
    dashboards.
3.  Explore **data.csv** for raw data understanding.
4.  View **Retail project.pptm** for summarized PowerPoint
    presentation.
5.  Read **README.md** for project context.

------------------------------------------------------------------------

## 📌 References

-   Dataset: **Kaggle -- [Retail Store Dataset (Kaggle)](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset)**
-   Tools: **Power BI, Excel**
