# HR Analytics Dashboard

## Project Overview

This project is an interactive HR Analytics Dashboard developed using Power BI to analyze employee attrition and workforce-related trends. The dashboard helps in understanding key HR metrics such as attrition rate, employee demographics, salary distribution, job satisfaction, and department-wise performance.

The goal of this project is to convert raw HR data into meaningful business insights that can support better employee retention strategies and workforce decision-making.

---

## Business Problem

Employee attrition is one of the major challenges faced by organizations. High attrition can increase hiring costs, reduce productivity, and impact overall business performance.

This dashboard was created to:
- Identify departments with high attrition
- Analyze salary and experience patterns
- Understand employee demographics
- Study job satisfaction levels
- Support HR teams in making data-driven decisions

---

## Dashboard Features

### KPI Metrics
The dashboard includes important HR KPIs such as:
- Total Employees
- Active Employees
- Attrition Count
- Attrition Rate
- Average Employee Age
- Average Employee Experience

---

### Interactive Analysis
The dashboard provides:
- Department-wise filtering
- Dynamic charts and visuals
- Interactive slicers
- Cross-filtering between visuals

---

### Visualizations Used
- KPI Cards
- Donut Chart
- Bar Charts
- Matrix Heatmap
- Trend Analysis Chart
- Pie Chart
- Department Filters/Slicers

---

## Tools & Technologies Used

- Power BI
- DAX (Data Analysis Expressions)
- Data Cleaning & Transformation
- Data Visualization
- CSV Dataset

---

## DAX Measures Used

### Attrition Count
```DAX
AttritionCount = COUNTROWS(FILTER(HR_Analytics, HR_Analytics[Attrition] = "Yes"))
```

### Active Employees
```DAX
ActiveEmployees = [TotalEmployees] - [AttritionCount]
```

### Attrition Rate
```DAX
AttritionRate = DIVIDE([AttritionCount], [TotalEmployees], 0) * 100
```

### Average Age
```DAX
AverageAge = AVERAGE(HR_Analytics[Age])
```

### Average Experience
```DAX
AvgExperience = AVERAGE(HR_Analytics[TotalExperienceYears])
```

---

## Key Business Insights

### 1. High Attrition in Administration Department
The Administration department has the highest employee count as well as the highest attrition rate, indicating possible workload imbalance or employee dissatisfaction.

### 2. Salary Impact on Attrition
Employees in lower and mid salary slabs show higher attrition compared to employees earning higher salaries.

### 3. Experience-Based Attrition
Employees with low-to-mid level experience are more likely to leave the organization than highly experienced employees.

### 4. Workforce Age Distribution
Most employees belong to the 26–35 age group, showing that the organization mainly consists of young professionals.

### 5. Job Satisfaction Analysis
Certain job roles such as Laboratory Technician and Sales Executive show higher attrition along with lower satisfaction levels.

### 6. Gender-Based Analysis
Male employee attrition is comparatively higher than female attrition in the current dataset.

---

## Recommendations to Reduce Attrition

Based on the analysis, the following actions can help improve employee retention:

- Improve employee engagement programs
- Provide better salary and incentive structures
- Focus on career growth opportunities
- Conduct regular employee satisfaction surveys
- Improve work-life balance policies
- Strengthen retention strategies for mid-level employees
- Provide skill development and training programs

---

## Dashboard Preview

![Dashboard](dashboard.png)

---

## Project Files Included

- `HR_ANALYTICS_DASHBOARD.pbix` → Power BI Dashboard File
- `HR_Analytics.csv` → Dataset Used
- `dashboard.png` → Dashboard Screenshot

---

## Skills Demonstrated

This project demonstrates:
- Data Analysis
- Business Intelligence
- Data Visualization
- Dashboard Design
- DAX Calculations
- Business Insight Generation
- HR Data Analysis
- Interactive Reporting

---

## Learning Outcomes

Through this project, I gained hands-on experience in:
- Building professional dashboards in Power BI
- Writing DAX measures and calculations
- Transforming raw HR data into insights
- Creating interactive business reports
- Understanding employee attrition analysis

---




