<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=04150E&customColorList=1&height=210&section=header&text=STORE%20SALES%20BI%20SOLUTION&fontSize=36&fontAlignY=42&fontColor=22C55E&stroke=F97316&strokeWidth=1" width="100%" alt="Header Banner" />

  <p align="center" style="margin-top: -25px;">
    <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=0D1117&labelColor=161B22" alt="Power BI" />
    &nbsp;
    <img src="https://img.shields.io/badge/Power_Query-0078D4?style=flat-square&logo=databricks&logoColor=38BDF8&labelColor=161B22" alt="Power Query" />
    &nbsp;
    <img src="https://img.shields.io/badge/Star_Schema-107C10?style=flat-square&logo=diagram-next&logoColor=4ADE80&labelColor=161B22" alt="Star Schema" />
    &nbsp;
    <img src="https://img.shields.io/badge/DAX-D83B01?style=flat-square&logo=formula1&logoColor=F97316&labelColor=161B22" alt="DAX" />
  </p>

</div>

---

<br>

<div align="center">
  <img src="Dashboard_Screenshots/Home.png" alt="Store Sales Intelligence dashboard, Home page" width="88%" />
</div>

<br>

## Project Name

**Store Sales BI Solution**: an interactive Power BI report on the Superstore Sales Dataset, built for the Digital Egypt Pioneers Initiative (DEPI).

<br>

## Project Idea

> [!NOTE]
> An interactive Business Intelligence dashboard built in **Microsoft Power BI** for the **Digital Egypt Pioneers Initiative (DEPI)**. Using the **Superstore Sales Dataset**, the report tracks sales performance, customer retention, shipping delays, and revenue at risk—combining clean Power Query ETL steps, a Star Schema data model, DAX measures, and an interactive Decomposition Tree to break down delayed revenue.

<br>

## Team Members

| # | Name | Module |
| :--- | :--- | :--- |
| 01 | **Abdallah Elsayed** | Data Modeling & Dimension Engineering (Model view) |
| 02 | **Youssef Ehab** | ETL & Data Cleaning (Power Query Editor) |
| 03 | **Abdallah Mohamed** | Data Profiling & Feature Engineering (Power Query Diagnostics) |
| 04 | **Mohamed Abdelmonem** | DAX Measures & SLA Metrics (DAX Engine) |
| 05 | **Mohamed Ahmed** | Dashboard UI/UX & Visual Breakdown (Report Canvas) |
| 06 | **Mohamed Yasser** | Business Insights & Storytelling (Presentation) |

<br>

## Work Plan

---

- **Step 1 — Data Cleaning (Power Query):** Connected to the raw CSV in Google Drive, filled the missing postal codes with Replace Values, trimmed the text columns, and set the date format and column types.
- **Step 2 — Data Modeling (Star Schema):** Split the flat table into *Fact_Sales* and five dimension tables, keeping one row per key with Remove Duplicates.
- **Step 3 — DAX Calculations & KPIs:** Built the measures in the Model view and filed them into display folders.
- **Step 4 — Dashboard Pages & Root-Cause Breakdown:** Built the multi-page report in the emerald and orange theme, plus the tooltip and drill-through pages.
- **Step 5 — Final Presentation:** Summarized the main findings, prepared recommended actions, and built the presentation deck and demo walkthrough.

<br>

## Roles & Responsibilities

---

> [!TIP]
> ### 01. ABDALLAH ELSAYED
> ![](https://img.shields.io/badge/Module-Data_Modeling_&_Dimension_Engineering_[Model_View]-062417?style=flat-square&labelColor=04120B)
>
> * **Star Schema & Dimension Splitting:** Split the flat table into *Fact_Sales* and five deduplicated dimension tables (*Dim_Customer*, *Dim_Product*, *Dim_Geography*, *Dim_Orders*, and custom *Dim_Date* calendar), including customer *First Purchase Date* cohorts built with Group By.
> * **Relationships & Keys:** Set up **1:\*** single-direction relationships in Model view using clean composite keys (*GeoKey*, *ProductKey*) to handle shared ZIP codes and duplicate product IDs.
> * **Model Organization:** Configured the active *Order Date* link and the inactive *Ship Date* link in Model view, hid the key columns, and organized the measure folders.


<div align="center">
  <img src="Dashboard_Screenshots/Star_Schema_Model.png" alt="Star schema in Model view" width="60%" />
</div>

<br>

> [!TIP]
> ### 02. YOUSSEF EHAB
> ![](https://img.shields.io/badge/Module-ETL_&_Data_Cleaning_[Power_Query_Editor]-062417?style=flat-square&labelColor=04120B)
>
> * **Power Query Pipelines:** Built repeatable cleaning steps in Power Query to prepare the raw Superstore data for modeling.
> * **Data Formatting:** Standardized date formats (`Order Date`, `Ship Date`), currency fields (`Sales`), and 5-digit text postal codes (`Postal Code`).
> * **Fixing Missing Values & Types:** Filled null and empty postal codes with `05401` using Replace Values, kept them as five-digit text, cleaned hidden whitespace with Trim, and changed the type of every column.


<div align="center">
  <img src="Dashboard_Screenshots/Power_Query_ETL.png" alt="Power Query Editor cleaning steps" width="90%" />
</div>

<br>

> [!TIP]
> ### 03. ABDALLAH MOHAMED
> ![](https://img.shields.io/badge/Module-Data_Profiling_&_Feature_Engineering_[Power_Query_Diagnostics]-062417?style=flat-square&labelColor=04120B)
>
> * **Data Quality Checks:** Used Power Query Column Profile and Column Quality to check for nulls, errors, and inconsistencies across all columns.
> * **Pattern & Issue Detection:** Checked value distributions across segments, regions, and categories, spotting shared ZIP codes and product name mismatches.
> * **New Analytical Columns:** Added custom columns for *Shipping Days*, *SLA Target Days*, and *SLA Status* (`On-Time` vs. `Late`).


<div align="center">
  <img src="Dashboard_Screenshots/SLA.png" alt="Power Query Editor, SLA columns" width="90%" />
</div>

<br>

> [!TIP]
> ### 04. MOHAMED ABDELMONEM
> ![](https://img.shields.io/badge/Module-DAX_Measures_&_SLA_Metrics_[DAX_Engine]-062417?style=flat-square&labelColor=04120B)
>
> * **Sales & SLA KPIs:** Wrote core DAX measures for *Total Sales*, *Total Orders*, *Average Order Value*, *SLA Fulfillment Rate %*, *Late Orders*, *Avg Delay Breach Severity Days*, and *Revenue at Risk*.
> * **Time Intelligence:** Created **YTD** and **YoY%** calculations, plus *Sales by Shipped Date*.
> * **Measure Organization & Formatting:** Structured all measures into clean display folders and applied conditional formatting rules to highlight SLA thresholds and performance trends.


<div align="center">
  <img src="Dashboard_Screenshots/DAX_Measures.png" alt="DAX measures list" width="45%" />
</div>

<br>

> [!TIP]
> ### 05. MOHAMED AHMED
> ![](https://img.shields.io/badge/Module-Dashboard_UI/UX_&_Visual_Breakdown_[Report_Canvas]-062417?style=flat-square&labelColor=04120B)
>
> * **Dark Emerald & Orange Layout:** Built the multi-page dashboard layout, KPI cards, visual alignment, interactive slicers, and page navigation flow.
> * **Root-Cause Breakdown Page:** Built a dedicated **AI Diagnostics** view using Power BI's **Decomposition Tree** to break down delayed revenue by shipping mode, segment, region, and product.
> * **Tooltips & Drill-Throughs:** Added custom hover tooltips and drill-through pages so users can inspect detailed order and product breakdowns.


<div align="center">
  <img src="Dashboard_Screenshots/Commercial_Performance.png" alt="Commercial Sales & Revenue Intelligence page" width="88%" />
</div>

<br>

> [!TIP]
> ### 06. MOHAMED YASSER
> ![](https://img.shields.io/badge/Module-Business_Insights_&_Storytelling_[Presentation]-062417?style=flat-square&labelColor=04120B)
>
> * **Data Storytelling:** Turned sales trends, customer repeat behavior, and shipping delay numbers into clear business takeaways.
> * **Strategic Insights Page:** Wrote the key findings and practical recommendations displayed on the **Strategic Insights** and **AI Diagnostics** pages.
> * **Presentation & Demo:** Put together the final PowerPoint slides and demo script explaining the dashboard from a business perspective.


<div align="center">
  <img src="Dashboard_Screenshots/Strategic_Insights.png" alt="Strategic Insights & Actions page" width="88%" />
</div>

<br>

## KPIs

---

- **Gross Revenue:** $2,261,537
- **Order Count:** 4,922
- **Average Order Value:** $459
- **On-Time vs Late Orders:** 3,324 / 1,598
- **On-Time Rate:** 67.5%
- **Revenue at Risk:** $697,956 (30.9% of sales)
- **Repeat Loyalty:** 81.9%
- **Shipping Cycle:** 4.0 days

All figures cover 2015–2018. On-time is judged per ship mode against a project target, and 85% is the project's service-level goal.

Three audiences use the report, and each one tracks its own indicators:

| Who Uses It | What They Care About | Main KPIs Tracked |
| :--- | :--- | :--- |
| **Management** | Overall sales growth, regional performance, customer loyalty, and strategic action items. | Gross Revenue ($), YoY Growth %, Repeat Loyalty %, Revenue at Risk ($) |
| **Sales & Product Teams** | Best-selling categories, sub-category demand, and order value tiers. | Sales by Category/Sub-Category, Top Products, Average Order Value (AOV), Order Count |
| **Operations & Logistics** | On-time delivery rates, shipping mode performance, and delay bottlenecks. | SLA On-Time Rate %, Late vs. On-Time Orders, Average Delay (Days), Shipping Cycle |

<br>

## Instructor

---

<div align="right">

### Eng. Mohamed Assem 🎓  
*Digital Egypt Pioneers Initiative (DEPI)*

</div>

<br>

## Project Files

---

| File | What It Is |
| :--- | :--- |
| [SuperStore Final Project .pbix](PowerBI_Dashboard/SuperStore%20Final%20Project%20.pbix) | The Power BI report file |
| [Superstore Sales Dataset.csv](Raw%20Data/Superstore%20Sales%20Dataset.csv) | The raw dataset used for the analysis |
| [Store_Sales_SLA_Intelligence_Portal.pptx](Presentation/Store_Sales_SLA_Intelligence_Portal.pptx) | The presentation deck |
| [Dashboard_Screenshots](Dashboard_Screenshots) | Screenshots of every report page |
| [Infographic Team 3 .jpeg](Infographic/Infographic%20Team%203%20.jpeg) | The one-page project infographic |

<br>
