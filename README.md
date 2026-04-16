# HR Analytics Dashboard

An interactive **Power BI** dashboard built to analyze employee attrition and workforce trends using the `HR_Analytics.csv` dataset. The report provides a clear view of employee demographics, compensation, job roles, satisfaction, and attrition patterns to support HR decision-making.

## Project Overview

This project focuses on understanding employee attrition and identifying key workforce insights such as:
- Which employee groups are more likely to leave.
- How overtime, salary, age, marital status, and job role relate to attrition.
- Workforce distribution across departments, education levels, and gender.
- Average employee metrics such as age, salary, and work time.

The dashboard includes multiple pages and visual summaries for HR analysis, including attrition breakdowns by overtime, marital status, gender, education, age, salary, job role, and years at company.

## Dataset

The dataset used in this project is `HR_Analytics.csv`. It contains 1,480 rows and 38 columns, including fields such as:
- `Age`
- `Attrition`
- `Department`
- `Gender`
- `JobRole`
- `MaritalStatus`
- `MonthlyIncome`
- `OverTime`
- `PercentSalaryHike`
- `YearsAtCompany`

Key dataset facts:
- Total employees: 1,480
- Employees who left: 238
- Employees who stayed: 1,242
- Gender split: 889 Male, 591 Female
- Department split: 967 Research & Development, 450 Sales, 63 Human Resources
- OverTime split: 418 Yes, 1,062 No

## Dashboard Highlights

The dashboard includes visuals such as:
- Attrition by overtime status.
- Attrition by marital status.
- Attrition by gender.
- Attrition by education.
- Attrition by age group.
- Attrition by salary band.
- Attrition by job role.
- Attrition by years at company.
- Job satisfaction analysis.
- KPI cards for total employees, attrition, attrition rate, average age, average salary, and average work time.

## Tools Used

- **Power BI** for data modeling and visualization.
- **CSV dataset** for source data preparation.
- **DAX measures** for KPIs and attrition analysis.

## Files in This Repository

- `HR_Analytics.csv` – source dataset.
- `HR_anlaytics_dashboard_page-0001.jpg` – dashboard preview page 1.
- `HR_anlaytics_dashboard_page-0002.jpg` – dashboard preview page 2.
- `README.md` – project documentation.

## Insights

Some notable observations from the dashboard:
- Attrition is higher among employees who work overtime.
- Single employees show higher attrition compared to married and divorced employees.
- Employees in the `Upto 5k` salary band appear more likely to leave.
- The 26–35 age group contributes the largest number of attritions.
- Human Resources job role appears prominently among attrition cases in the report.

## How to Use

1. Download the dataset.
2. Open the Power BI report file in Power BI Desktop.
3. Refresh the data source if needed.
4. Explore the different dashboard pages and filters.

## Screenshot

### Dashboard Page 1
![HR Analytics Dashboard Page 1](HR_anlaytics_dashboard_page-0001.jpg)

### Dashboard Page 2
![HR Analytics Dashboard Page 2](HR_anlaytics_dashboard_page-0002.jpg)

## Future Improvements

- Add predictive attrition modeling.
- Include drill-through pages for department-level analysis.
- Add more slicers for tenure, education field, and performance rating.
- Publish the report to Power BI Service for online access.

## Author

Created by **Tejas Kheni**.
