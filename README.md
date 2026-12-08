# 📊 HR Workforce & Attrition Analytics Dashboard (Power BI)

## 📌 Project Overview
An interactive, single-page Power BI executive dashboard analyzing employee demographics, job satisfaction, compensation, and turnover drivers across a workforce of **1,470 employees**. Designed to help HR leadership identify high-risk segments and improve retention strategies.

<img width="1452" height="802" alt="HR Workforce and Attrition Analytics" src="https://github.com/user-attachments/assets/27a229ed-ed13-4988-8264-f46b966b1b35" />


---

## 📈 Key Metrics & Findings
* **Total Employees:** 1,470
* **Active Employees:** 1,233
* **Attrition Count:** 237 (**16.1%** Attrition Rate)
* **Average Monthly Income:** $6,503

### 🔍 Core Insights
1. **Role-Specific Turnover:** *Laboratory Technicians*, *Sales Executives*, and *Research Scientists* experience the highest volume of exits.
2. **Demographic Trends:** Attrition peaks sharply in the **25–34 age band**, with male employees accounting for a higher share of exits across all age brackets.
3. **Work-Life & Overtime Factors:** Employees working **Overtime**—specifically **Single** employees (65 exits)—demonstrate significantly higher turnover than non-overtime staff.
4. **Business Travel:** **66%** of departing employees traveled rarely, while **29%** traveled frequently and **5%** did not travel.
5. **Job Satisfaction Heatmap:** Evaluates satisfaction ratings (`1 = Low` to `4 = Very High`) across all 9 job roles, highlighting morale pockets in *Sales Executive* and *Laboratory Technician* teams despite high top-end satisfaction scores.

---

## 🛠️ Data Modeling & Technical Implementation
* **ETL & Data Cleaning (Power Query):**
  * Removed redundant/constant columns (`Employee Count`, `Over18`, `Standard Hours`).
  * Standardized text values and verified numeric/currency data types.
  * Created a numeric helper column (`Age Band Order`) to enforce chronological sorting (`Under 25` → `Over 55`) via *Sort by Column*.
* **DAX Calculations:**
  * `Total Employees = COUNTROWS('HR_Data')`
  * `Attrition Count = CALCULATE(COUNTROWS('HR_Data'), 'HR_Data'[Attrition] = "Yes")`
  * `Active Employees = CALCULATE(COUNTROWS('HR_Data'), 'HR_Data'[Attrition] = "No")`
  * `Attrition Rate = DIVIDE([Attrition Count], [Total Employees], 0)`
  * `Avg Monthly Income = AVERAGE('HR_Data'[Monthly Income])`
* **Visual Design & UX:**
  * Built on a custom **16:9 canvas** with top-level slicers (**Department**, **Age Band**, **Gender**) for dynamic cross-filtering.
  * Applied a two-tone semantic palette (**Deep Navy `#1E3A8A`** for active workforce metrics, **Coral Red `#EF4444`** for attrition highlights) and dynamic conditional formatting on the Job Satisfaction matrix.

---

## 🚀 How to Use
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the top slicers (**Department**, **Age Band**, **Gender**) to filter the dashboard dynamically.
