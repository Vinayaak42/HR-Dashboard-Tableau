# HR Dashboard — Tableau

An interactive HR analytics dashboard built in Tableau Public/Desktop, analysing workforce data for 161 employees. It covers headcount by job role, gender split, age distribution, salary comparisons, education vs. salary, leave balances, and staff growth over time.

![HR Dashboard preview]([images/dashboard-preview.png](https://github.com/Vinayaak42/HR-Dashboard-Tableau/blob/main/HR_Dashboard.png))

## Key Insights

- **Largest roles:** Packaging Associate (22) and Production Operator (20) have the most staff.
- **Gender split:** 88 female and 73 male employees.
- **Age:** Most staff are between 30 and 40 years old, with the 30–35 bracket being the largest.
- **Pay:** Salaries range from $28,900 to $85,000 (median ≈ $51,100). Product Manager has the highest average salary among roles.
- **Education vs. salary:** Master's Degree holders show the highest salary band; High School Diploma holders the lowest.
- **Growth:** Headcount grew every year from 2017 to 2023, reaching 161 employees by June 2023.

## Dashboard Sections

| Section | Visualization | Question it answers |
|---|---|---|
| Who works with us? | Horizontal bar chart | How many employees hold each job title? |
| Gender Split | Pie chart | What is the male/female ratio? |
| Age distribution | Stacked histogram by gender | Which age groups make up the workforce? |
| Who gets more money? | Bar chart by employee | Which employees have the highest salaries? |
| Top Earners by Job | Bar chart | What is the average salary per job title? |
| Employee filter by starting letter | Crosstab | Average leave balance and staff with 20+ days' leave, by job and gender |
| Qualification vs. Salary | Box plot | How does salary vary across education levels? |
| Staff growth trend | Running-total line chart | How has headcount grown since 2017? |

The dashboard includes an **Emp ID highlight** filter to focus on a single employee in the growth chart.

## Dataset

**File:** `data/hr-data-analysis.xlsx` (also provided as `data/hr-data-analysis.csv`)
**Rows:** 161 employees · **Columns:** 9 · **Missing values:** none · **Duplicate Emp IDs:** none

| Column | Type | Description |
|---|---|---|
| Name | Text | Employee name |
| Emp ID | Text | Unique employee ID (e.g. `AC0001`) |
| Gender | Text | Male / Female |
| Education Qualification | Text | Bachelor's Degree, Master's Degree, Diploma, High School Diploma |
| Date of Join | Date | Joining date (2017-04-11 to 2023-06-22) |
| Job Title | Text | One of 10 job titles |
| Salary | Integer | Annual salary (USD) |
| Age | Decimal | Employee age |
| Leave Balance | Integer | Remaining leave days |

> **Note:** The dataset appears to be sample/synthetic data. Replace it with your own HR data if you adapt this project.

## Tools Used

- **Tableau** (Desktop or Public) — dashboard design and interactivity
- **Microsoft Excel** — source data
- **Python / pandas** (optional) — data checks and CSV conversion

## How to View

**Option 1 – Tableau Public (easiest):**
Open the published version at: `https://public.tableau.com/app/profile/YOUR_USERNAME/viz/YOUR_WORKBOOK_NAME`

**Option 2 – Tableau Desktop / Reader:**
1. Download `dashboard/HR_Dashboard.twbx`.
2. Open it in Tableau Desktop or Tableau Reader (free).

## Repository Structure

```
hr-dashboard-tableau/
├── dashboard/          # Tableau workbook (.twbx)
├── data/               # Source dataset (.xlsx and .csv)
├── images/             # Dashboard preview screenshot
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/hr-dashboard-tableau.git
   ```
2. Open `dashboard/HR_Dashboard.twbx` in Tableau.
3. If Tableau can't find the data, re-point the data source to `data/hr-data-analysis.xlsx` (Data → Edit Data Source).

## Possible Improvements

- Add KPI cards for total headcount, average salary, and average leave balance
- Add attrition or tenure analysis
- Add salary-by-gender comparison within each job title
- Publish to Tableau Public and link it here

## Author

**Your Name**
[LinkedIn](https://linkedin.com/in/YOUR_PROFILE) · [Tableau Public](https://public.tableau.com/app/profile/YOUR_USERNAME)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
