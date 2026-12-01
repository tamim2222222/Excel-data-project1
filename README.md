Bike Buyers Analysis – Excel Pivot Tables & Interactive Dashboard

An end-to-end Excel analytics project that explores **what kind of customers buy bikes**. It covers raw data, data cleaning, pivot tables, charts and an interactive dashboard with slicers.



 Project Overview

| Item | Details |
|---|---|
| Tool | Microsoft Excel (Pivot Tables, Pivot Charts, Slicers, `IF` formulas) |
| Dataset| Bike buyers customer data – 1,026 records, 13 columns |
|Goal | Find out which customer attributes (income, age, commute distance, etc.) relate to buying a bike |
| Output | Interactive "Bike Sales Dashboard" |



 Workbook Structure

The file `pevote_table.xlsx` has 4 sheets:

| # | Sheet | Purpose |
|---|---|---|
| 1 | `bike_buyers` | Raw dataset exactly as received (untouched backup) |
| 2 | `working sheet` | Cleaned copy used for analysis, with labels standardised and a new **Age bracket** column |
| 3 | `pivote table` | 3 pivot tables + pivot charts that feed the dashboard |
| 4 | `dashbord` | Final dashboard with 4 charts and 4 slicers |

---

 Dataset Columns

| Column | Description |
|---|---|
| ID | Customer ID |
| Marital Status | Married / Single (raw: M / S) |
| Gender | Female / Male (raw: F / M) |
| Income | Annual income |
| Children | Number of children (0–5) |
| Education | High School, Partial College, Bachelors, Graduate Degree, etc. |
| Occupation | Clerical, Manual, Skilled Manual, Professional, Management |
| Home Owner | Yes / No |
| Cars | Number of cars owned (0–4) |
| Commute Distance | 0-1, 1-2, 2-5, 5-10, 10+ Miles |
| Region | Europe, North America, Pacific |
| Age | Customer age |
| **Age bracket** *(added)* | Derived category: Adolescent / Middle Age / Old |
| Purchased Bike | Yes / No (target variable) |



 Step-by-Step Workflow

1. Raw data (`bike_buyers`)
Kept as the original source so any change can be traced back.

2. Data preparation (`working sheet`)
- Copied the raw data into a separate working sheet
- Replaced short codes with readable labels (`M/S` → Married/Single, `F/M` → Female/Male)
- Created an **Age bracket** column with a nested `IF` formula:

```excel
=IF(L2>54,"OLD",IF(L2>31,"MIDDLE AGE",IF(L2<31,"ADOLESCENT","OTHERS")))
```

 3. Pivot tables (`pivote table`)
| Pivot table | Rows | Columns | Values |
|---|---|---|---|
| Average income | Gender | Purchased Bike | Average of Income |
| Commute distance | Commute Distance | Purchased Bike | Count of Purchased Bike |
| Age bracket | Age bracket | Purchased Bike | Count of Purchased Bike |

 4. Dashboard (`dashbord`)
- 4 pivot charts (average income by gender, commute distance per customer, age brackets, and a trend chart)
- 4 slicers – **Marital Status, Gender, Income, Age** – to filter every chart at once

 Key Findings

> Overall, **495 of 1,026 customers (≈ 48%)** bought a bike.

Income
- Average income of all customers: **≈ 56,209**
- Male customers average **≈ 58,000** vs female **≈ 54,331**
- Bike buyers average slightly more (**≈ 57,475**) than non-buyers (**≈ 55,028**)

Commute distance (buyers / total)
| Distance | Buyers | Total | Purchase rate |
|---|---|---|---|
| 0–1 miles | 207 | 378 | 54.8% |
| 1–2 miles | 83 | 176 | 47.2% |
| 2–5 miles | 95 | 162 | 58.6% |
| 5–10 miles | 77 | 197 | 39.1% |
| 10+ miles | 33 | 113 | **29.2%** |

 Customers with a **short commute (under 5 miles)** buy bikes far more often than those commuting 10+ miles.

Age bracket
- Middle-age customers (32–54) are the biggest group and have the highest purchase rate (**≈ 55.6%**)
- Old (55+) and adolescent (≤ 30) groups buy at roughly **31%** and **37%**

Other patterns seen in the data
- Customers with **0–1 cars** buy more (≈ 57–60%) than those with 2+ cars (≈ 34–38%)
- **Single** customers (≈ 54%) buy more than **married** ones (≈ 43%)
- Gender makes almost no difference to purchase rate (≈ 48% for both)




How to Use

1. Clone or download this repository
2. Open `pevote_table.xlsx` in Microsoft Excel (2013 or later – slicers required)
3. Go to the **dashbord** sheet and use the slicers to filter by marital status, gender, income and age
4. Check the **pivote table** sheet to see how each chart is built





 Dashboard Preview

> Add a screenshot of your dashboard here:
>
> <img width="1124" height="414" alt="Screenshot 2026-12-02 005909" src="https://github.com/user-attachments/assets/5442fc2a-49d1-43e6-a2f9-2ab5f1111943" />

<img width="1100" height="384" alt="Screenshot 2026-12-02 005810" src="https://github.com/user-attachments/assets/7fadc826-05a5-49e6-8201-5c9427048aa3" />

 Skills Demonstrated

`Data Cleaning` · `Pivot Tables` · `Pivot Charts` · `Slicers` · `Nested IF Formulas` · `Dashboard Design` · `Exploratory Data Analysis`



## 👤 Author

**Your Name**
🔗 [LinkedIn](https://www.linkedin.com/in/your-profile) · 💻 [GitHub](https://github.com/your-username)

⭐ If you found this useful, consider giving the repo a star!
