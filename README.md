<div align="center">

# 📊 HR Dashboard — Tableau

**An interactive HR analytics dashboard analysing the workforce of 161 employees**

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## 🖼️ Dashboard Preview

![HR Dashboard preview](https://github.com/Vinayaak42/HR-Dashboard-Tableau/blob/main/HR_Dashboard.png)

---

## 📌 Overview

This project turns raw employee records into a single interactive dashboard. It covers headcount by job role, gender split, age distribution, salary comparisons, education vs. salary, leave balances, and staff growth over time.

## 💡 Key Insights

| 🔎 Area | 📈 Finding |
|---|---|
| **Largest roles** | Packaging Associate (22) and Production Operator (20) have the most staff |
| **Gender split** | 88 female and 73 male employees |
| **Age** | 73% of staff are between 30 and 40, with the 30–35 bracket the largest |
| **Pay range** | $28,900 to $85,000, median ≈ $51,100 |
| **Highest-paid role** | Product Manager, with an average salary of about $82,800 |
| **Education vs. salary** | Master's Degree holders have the highest median salary (≈ $70,800); Diploma holders have the lowest (≈ $44,400) |
| **Top earners** | Aarav Verma (AC0121), Ambros Murthwaite (AC0052), and Shayne Stegel (AC0073) earn the top salaries, all above $84,000 |
| **Growth** | Headcount rose every year from 2017 to 2023, reaching 161 by June 2023 |

## 🧩 Dashboard Sections

| # | Section | Visualization | Question it answers |
|:-:|---|---|---|
| 1 | Who works with us? | Horizontal bar chart | How many employees hold each job title? |
| 2 | Gender Split | Pie chart | What is the male/female ratio? |
| 3 | Age Distribution | Stacked histogram by gender | Which age groups make up the workforce? |
| 4 | Who Gets More Money? | Bar chart by employee | Who are the highest-paid employees? |
| 5 | Top Earners by Job | Bar chart | What is the average salary per job title? |
| 6 | Employee Filter | Crosstab | Average leave balance and staff with 20+ days' leave, by job and gender |
| 7 | Qualification vs. Salary | Box plot | How does salary vary across education levels? |
| 8 | Staff Growth Trend | Running-total line chart | How has headcount grown since 2017? |

> 🎯 **Interactive:** Use the **Emp ID highlight** filter to focus on a single employee in the growth chart.

## 🗂️ Dataset

| Property | Value |
|---|---|
| 📁 **Files** | `data/hr-data-analysis.xlsx` and `data/hr-data-analysis.csv` |
| 👥 **Rows** | 161 employees |
| 🧱 **Columns** | 9 |
| ✅ **Missing values** | None |
| 🔑 **Duplicate Emp IDs** | None |
| 📅 **Join dates** | 2017-04-11 to 2023-06-22 |

<details>
<summary><b>📋 Click to view the data dictionary</b></summary>

<br>

| Column | Type | Description |
|---|---|---|
| `Name` | Text | Employee name |
| `Emp ID` | Text | Unique employee ID (e.g. `AC0001`) |
| `Gender` | Text | Male / Female |
| `Education Qualification` | Text | Bachelor's Degree, Master's Degree, Diploma, or High School Diploma |
| `Date of Join` | Date | Joining date |
| `Job Title` | Text | One of 10 job titles |
| `Salary` | Integer | Annual salary (USD) |
| `Age` | Decimal | Employee age |
| `Leave Balance` | Integer | Remaining leave days |

</details>

> ⚠️ **Note:** The dataset appears to be sample/synthetic data. Replace it with your own HR data if you adapt this project.

## 🛠️ Tools Used

- **Tableau** (Desktop or Public): dashboard design and interactivity
- **Microsoft Excel**: source data
- **Python / pandas** (optional): data checks and CSV conversion

## 🚀 How to View

**Option 1: Tableau Public (easiest)**
🔗 [View the live dashboard](https://public.tableau.com/app/profile/YOUR_USERNAME/viz/YOUR_WORKBOOK_NAME)

**Option 2: Tableau Desktop or Reader**
1. Download `dashboard/HR_Dashboard.twbx`.
2. Open it in Tableau Desktop or Tableau Reader (free).

## 📂 Repository Structure

```
HR-Dashboard-Tableau/
├── 📁 dashboard/     # Tableau workbook (.twbx)
├── 📁 data/          # Source dataset (.xlsx and .csv)
├── 📁 images/        # Dashboard preview screenshot
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

## ⚙️ Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vinayaak42/HR-Dashboard-Tableau.git
   ```
2. **Open** `dashboard/HR_Dashboard.twbx` in Tableau.
3. **Re-point the data source** if needed: *Data → Edit Data Source* → select `data/hr-data-analysis.xlsx`.

## 🔮 Possible Improvements

- [ ] Add KPI cards for total headcount, average salary, and average leave balance
- [ ] Add attrition and tenure analysis
- [ ] Add a salary-by-gender comparison within each job title
- [ ] Publish to Tableau Public and link it above

## 👤 Author

**Your Name** · [GitHub](https://github.com/Vinayaak42) · [LinkedIn](https://linkedin.com/in/YOUR_PROFILE)

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
