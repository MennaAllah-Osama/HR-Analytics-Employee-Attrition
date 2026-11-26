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
- **Power BI:** Planned for building an interactive HR analytics dashboard.
- **GitHub:** Project documentation and version control.

## 6. Data Cleaning & Preparation

The dataset was inspected and prepared before conducting exploratory data analysis.

### Initial Data Quality Assessment

- The dataset contains 1,470 rows and 35 columns.
- No missing values were detected.
- No fully duplicated records were found.
- No duplicate EmployeeNumber values were detected.
- No negative values were found in the checked numerical columns.
- All checked ordinal features were within their expected valid ranges.

### Data Cleaning

- Removed `EmployeeCount`, `Over18`, and `StandardHours` because they contain constant values.
- Removed `EmployeeNumber` because it is a unique identifier and does not provide analytical value.
- Retained valid zero values in experience-related columns.
- Created readable label columns for ordinal features to improve interpretation and visualization.
- Created an `AgeGroup` column to group employees into age categories.

### Outlier Investigation

Potential outliers were identified using the Interquartile Range (IQR) method and visually reviewed using boxplots.

The detected values were considered plausible based on the nature of the employee data. No clear data errors were identified through this review.

Therefore, no records were removed solely because they were detected as statistical outliers.

## 7. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to identify patterns and relationships between employee characteristics and attrition.

The completed analyses include:

- Overall Employee Attrition Analysis.
- Age Analysis.
- Gender Analysis.
- Marital Status Analysis.
- Department Analysis.
- Job Role Analysis.
- Overtime Analysis.
- Job Satisfaction Analysis.
- Monthly Income Analysis.
- Monthly Income by Job Level and Attrition.
- Years at Company Analysis.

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

### Years at Company

- Employees with 0–1 year of service have the highest attrition rate (approximately 35%).
- Attrition decreases as employees spend more time at the company, reaching approximately 8% among employees with more than 10 years of service.

*Note: These findings describe patterns and associations in the dataset and do not establish cause-and-effect relationships.*

## 9. Power BI Dashboard

**Status: Planned**

An interactive HR analytics dashboard will be developed using Power BI to present the main findings and allow users to explore employee attrition patterns.

## 10. Business Recommendations

Based on the completed exploratory analysis, the following preliminary recommendations are suggested:

- Improve onboarding and provide additional support for new employees.
- Investigate the reasons behind higher attrition among younger employees.
- Review workload, sales targets, and working conditions for Sales Representatives.
- Evaluate overtime practices and their relationship with employee work-life balance.
- Improve employee engagement and address concerns related to job satisfaction.
- Review compensation differences while considering job level, job role, and work experience.

These recommendations should be further evaluated using additional analysis and business context.

## 11. Conclusion

**Status: In Progress**

The exploratory analysis has identified several employee groups and workplace factors associated with higher attrition rates.

The findings will be used to develop an interactive HR analytics dashboard and provide data-driven recommendations to support employee retention.
