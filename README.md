# HR Analytics & Employee Retention Strategy

## 1. Project Overview

This project focuses on analyzing employee attrition to understand the factors associated with employees leaving an organization.

The goal is to explore employee data, identify patterns related to attrition, and provide data-driven recommendations that may help improve employee retention.

## 2. Problem Definition

Employee attrition refers to employees leaving an organization, either voluntarily or involuntarily.

High employee attrition can create challenges for organizations, including recruitment costs, training expenses, and loss of experienced employees.

This project aims to investigate employee characteristics and workplace factors associated with employee attrition.

## 3. Project Objectives

- Analyze the overall employee attrition rate.
- Identify employee groups with higher attrition rates.
- Explore relationships between employee characteristics and attrition.
- Investigate potential factors associated with employee turnover.
- Develop an interactive HR analytics dashboard.
- Provide actionable recommendations to support employee retention.

## 4. Dataset Overview

- **Dataset Name:** IBM HR Analytics Employee Attrition & Performance.
- **Number of Records:** 1,470 employees.
- **Original Number of Columns:** 35.
- **Target Variable:** Attrition.

The dataset contains employee demographic information, job-related details, compensation information, satisfaction ratings, and work experience.

## 5. Tools & Technologies

The following tools and technologies are used in this project:

- **Python:** Data analysis and manipulation.
- **Pandas:** Data cleaning and data manipulation.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical data visualization.
- **Google Colab:** Development environment.
- **Power BI:** Interactive dashboard development and data visualization.
- **GitHub:** Project documentation and version control.

## 6. Data Cleaning & Preparation

The dataset was inspected and prepared before conducting exploratory data analysis.

### Initial Data Quality Assessment

- The dataset contains 1,470 rows and 35 columns.
- No missing values were detected.
- No fully duplicated records were found.

### Data Cleaning

- Removed `EmployeeCount`, `Over18`, and `StandardHours` because they contain constant values.
- Retained `EmployeeNumber` as an identifier for employee records, but excluded it from analytical features.
- Retained valid zero values in experience-related columns.
- Created readable label columns for ordinal features to improve interpretation and visualization.
- Created an `AgeGroup` column to group employees into age categories.
- Created a `TenureGroup` column to analyze employees based on their years at the company.
- Exported the cleaned dataset to CSV for use in Power BI.

### Outlier Investigation

Potential outliers were identified using the Interquartile Range (IQR) method and visually reviewed using boxplots.

The detected values were considered plausible based on the nature of the employee data. No clear data errors were identified through this review.

Therefore, no records were removed solely because they were detected as statistical outliers.

## 7. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to identify patterns and relationships between employee characteristics and attrition.

The analyses include:

### Employee Demographics
- Overall Employee Attrition Analysis.
- Age Analysis.
- Gender Analysis.
- Marital Status Analysis.

### Job and Workplace Factors
- Department Analysis.
- Job Role Analysis.
- Job Satisfaction Analysis.
- Overtime Analysis.
- Job Level Analysis.
- Work-Life Balance Analysis.

### Compensation and Experience
- Monthly Income Analysis.
- Monthly Income by Job Level and Attrition.
- Years at Company Analysis.
- Total Working Years Analysis.
- Distance from Home Analysis.

## 8. Key Findings

The following findings were identified from the completed exploratory data analysis:

### Overall Attrition
- 237 employees (16.12%) left the company.
- 1,233 employees (83.88%) stayed with the company.

### Age
- Employees aged 18–25 have the highest attrition rate (35.77%).
- Employees aged 36–45 have the lowest attrition rate (9.19%).

### Gender
- Male employees have a slightly higher attrition rate (17.01%) compared to female employees (14.80%).

### Marital Status
- Single employees have the highest attrition rate (25.53%).
- Divorced employees have the lowest attrition rate (10.09%).

### Department
- Sales has the highest attrition rate (20.63%).
- Research & Development has the lowest attrition rate (13.84%).

### Job Role
- Sales Representatives have the highest attrition rate (39.76%).
- Research Directors have the lowest attrition rate (2.50%).

### Overtime
- Employees working overtime have an attrition rate of 30.53%.
- Employees not working overtime have an attrition rate of 10.44%.

### Job Satisfaction
- Employees with Low Job Satisfaction have the highest attrition rate (22.84%).
- Employees with Very High Job Satisfaction have the lowest attrition rate (11.33%).

### Monthly Income
- Employees who left had a lower average monthly income (4,787.09) compared to employees who stayed (6,832.74).
- Monthly income generally increases with job level.

### Job Level
- Level 1 employees have the highest attrition rate (26.34%).
- Level 1 employees account for approximately 60.3% of all employees who left.

### Years at Company
- Employees with 0–1 year of service have the highest attrition rate (approximately 34.9%).
- Attrition decreases across longer tenure groups, reaching approximately 8.1% among employees with more than 10 years of service.

*Note: These findings describe patterns and associations in the dataset and do not establish cause-and-effect relationships.*

## 9. Power BI Dashboard

An interactive HR analytics dashboard is being developed using Power BI to present the main findings and allow users to explore employee attrition patterns.

The dashboard is organized into three pages:

### Page 1: HR Overview
Provides an overview of employee attrition through:
- Total Employees.
- Attrition Rate.
- Employees Left.
- Active Employees.
- Attrition by Age Group.
- Attrition by Department.
- Attrition by Job Role.
- Employee Attrition Distribution.

### Page 2: Attrition Analysis
Explores factors associated with employee attrition through:
- Attrition by Job Satisfaction.
- Attrition by Years at Company.
- Attrition by Job Level.
- Average Monthly Income by Job Level and Attrition.
- Additional analyses of workplace and employee characteristics.

### Page 3: HR Recommendations
Presents key findings and practical recommendations based on the analysis, helping translate data insights into potential HR actions.

## 10. Business Recommendations

Based on the exploratory analysis, the following recommendations are suggested:

1. **Review Overtime:** Reduce excessive workload and monitor overtime practices.
2. **Improve Onboarding:** Provide early support and regular manager check-ins.
3. **Career Progression:** Improve career and pay opportunities for Level 1 employees.
4. **Monitor Satisfaction:** Conduct regular surveys and follow up on low satisfaction scores.
5. **Address High-Risk Roles:** Investigate working conditions among Sales Representatives and Laboratory Technicians.
6. **Support Young Employees:** Provide mentoring and development opportunities for employees aged 18–25.

These recommendations are based on observed associations and should be further evaluated using additional analysis and business context.

## 11. Conclusion

This project explores employee attrition through data cleaning, exploratory data analysis, and interactive visualization.

The analysis identified employee groups with higher attrition rates and highlighted workplace and compensation patterns associated with employee turnover.

The findings were translated into practical HR recommendations that may support better employee retention strategies and more informed workforce decisions.

The project demonstrates the use of Python and Power BI to transform raw employee data into meaningful business insights.
