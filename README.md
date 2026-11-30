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

> [!NOTE]
> ### ⚡ PROJECT OVERVIEW
> An interactive Business Intelligence dashboard built in **Microsoft Power BI** for the **Digital Egypt Pioneers Initiative (DEPI)**. Using the **Superstore Sales Dataset**, the report tracks sales performance, customer retention, shipping delays, and revenue at risk—combining clean Power Query ETL steps, a Star Schema data model, DAX measures, and an interactive Decomposition Tree to break down delayed revenue.

<br>

## 🎯 STAKEHOLDERS & KEY METRICS

---

| Who Uses It | What They Care About | Main KPIs Tracked |
| :--- | :--- | :--- |
| **Management** | Overall sales growth, regional performance, customer loyalty, and strategic action items. | Gross Revenue ($), YoY & MoM Growth %, Repeat Loyalty %, Revenue at Risk ($) |
| **Sales & Product Teams** | Best-selling categories, sub-category demand, and order value tiers. | Sales by Category/Sub-Category, Top Products, Average Order Value (AOV), Order Count |
| **Operations & Logistics** | On-time delivery rates, shipping mode performance, and delay bottlenecks. | SLA On-Time Rate %, Late vs. On-Time Orders, Average Delay (Days), Shipping Cycle |

<br>

## 🗓️ PROJECT WORKFLOW

---

- **Step 1 — Data Cleaning (Power Query):** Imported the raw dataset, fixed missing postal codes, removed extra spaces and duplicates, and created helper columns like shipping duration, SLA target days, and SLA status.
- **Step 2 — Data Modeling (Star Schema):** Split the flat table into *Fact_Sales* and five dimension tables (*Dim_Customer*, *Dim_Product*, *Dim_Geography*, *Dim_Orders*, *Dim_Date*).
- **Step 3 — DAX Calculations & KPIs:** Built business, time intelligence, and shipping SLA measures inside organized measure folders.
- **Step 4 — Dashboard Pages & Root-Cause Breakdown:** Designed a dark emerald and orange report across key views (*Home*, *Commercial Performance*, *Logistics & SLA*, *Customer & Product*, *Strategic Insights*, and *AI Diagnostics*).
- **Step 5 — Final Presentation:** Summarized the main findings, prepared recommended actions, and built the presentation deck and demo walkthrough.

<br>

## 🧬 TEAM ROLES & DELIVERABLES

---

> [!TIP]
> ### 01. ABDALLAH ELSAYED
> ![](https://img.shields.io/badge/Module-Data_Modeling_&_Dimension_Engineering_[Model_View]-062417?style=flat-square&labelColor=04120B)
>
> * **Star Schema & Dimension Splitting:** Split the flat table into *Fact_Sales* and five deduplicated dimension tables (*Dim_Customer*, *Dim_Product*, *Dim_Geography*, *Dim_Orders*, and custom *Dim_Date* calendar), including customer *First Purchase Date* cohorts via `Table.Group`.
> * **Relationships & Keys:** Set up **1:\*** single-direction relationships using clean composite keys (*GeoKey*, *ProductKey*) to handle shared ZIP codes and duplicate product IDs.
> * **Model Organization:** Configured active/inactive date links (*Order Date* and *Ship Date*) for `USERELATIONSHIP` evaluation, hid key columns, and organized measure folders.

<br>

> [!TIP]
> ### 02. YOUSSEF EHAB
> ![](https://img.shields.io/badge/Module-ETL_&_Data_Cleaning_[Power_Query_Editor]-062417?style=flat-square&labelColor=04120B)
>
> * **Power Query Pipelines:** Built repeatable cleaning steps in Power Query to prepare the raw Superstore data for modeling.
> * **Data Formatting:** Standardized date formats (`Order Date`, `Ship Date`), currency fields (`Sales`), and 5-digit text postal codes (`Postal Code`).
> * **Fixing Errors & Duplicates:** Filled missing postal codes (`05401`), cleaned hidden whitespace characters, and removed duplicate rows.

<br>

> [!TIP]
> ### 03. ABDALLAH MOHAMED
> ![](https://img.shields.io/badge/Module-Data_Profiling_&_Feature_Engineering_[Power_Query_Diagnostics]-062417?style=flat-square&labelColor=04120B)
>
> * **Data Quality Checks:** Used Power Query Column Profile and Column Quality to check for nulls, errors, and inconsistencies across all columns.
> * **Pattern & Issue Detection:** Checked value distributions across segments, regions, and categories, spotting shared ZIP codes and product name mismatches.
> * **New Analytical Columns:** Added calculated columns in Power Query for *Shipping Days*, *SLA Target Days*, and *SLA Status* (`On-Time` vs. `Late`).

<br>

> [!TIP]
> ### 04. MOHAMED ABDELMONEM
> ![](https://img.shields.io/badge/Module-DAX_Measures_&_SLA_Metrics_[DAX_Engine]-062417?style=flat-square&labelColor=04120B)
>
> * **Sales & SLA KPIs:** Wrote core DAX measures for *Total Sales*, *Total Orders*, *Average Order Value*, *SLA Fulfillment Rate %*, *Late Orders*, *Avg Delay Breach Severity Days*, and *Revenue at Risk*.
> * **Time Intelligence:** Created **YTD**, **YoY%**, and **MoM%** calculations, plus *Sales by Shipped Date* using `USERELATIONSHIP`.
> * **Measure Organization & Formatting:** Structured all measures into clean display folders and applied conditional formatting rules to highlight SLA thresholds and performance trends.

<br>

> [!TIP]
> ### 05. MOHAMED AHMED
> ![](https://img.shields.io/badge/Module-Dashboard_UI/UX_&_Visual_Breakdown_[Report_Canvas]-062417?style=flat-square&labelColor=04120B)
>
> * **Dark Emerald & Orange Layout:** Built the multi-page dashboard layout, custom HTML/SVG visual components, interactive slicers, and page navigation flow.
> * **Root-Cause Breakdown Page:** Built a dedicated **AI Diagnostics** view using Power BI's **Decomposition Tree** to break down delayed revenue by shipping mode, segment, region, and product.
> * **Tooltips & Drill-Throughs:** Added custom hover tooltips and drill-through pages so users can inspect detailed order and product breakdowns.

<br>

> [!TIP]
> ### 06. MOHAMED YASSER
> ![](https://img.shields.io/badge/Module-Business_Insights_&_Storytelling_[Presentation]-062417?style=flat-square&labelColor=04120B)
>
> * **Data Storytelling:** Turned sales trends, customer repeat behavior, and shipping delay numbers into clear business takeaways.
> * **Strategic Insights Page:** Wrote the key findings and practical recommendations displayed on the **Strategic Insights** and **AI Diagnostics** pages.
> * **Presentation & Demo:** Put together the final PowerPoint slides and demo script explaining the dashboard from a business perspective.

---

<br>

<div align="right">

**Instructor & Mentor**  
### Eng. Mohamed Assem 🎓  
*Digital Egypt Pioneers Initiative (DEPI)*

</div>
```[cite: 3, 4, 5]
