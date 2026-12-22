# Telecom Customer Churn Analysis

### Python | Pandas | NumPy | Matplotlib | Seaborn

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Objectives](#business-objectives)
3. [Dataset Overview](#dataset-overview)
4. [Tools and Technologies](#tools-and-technologies)
5. [Data Cleaning and Preparation](#data-cleaning-and-preparation)
6. [Exploratory Data Analysis](#exploratory-data-analysis)
7. [Key Findings](#key-findings)
8. [Business Recommendations](#business-recommendations)
9. [Project Structure](#project-structure)
10. [Conclusion](#conclusion)

## Project Overview

This project analyzes customer churn in the telecommunications industry using Python. The objective is to identify customer segments with higher churn rates, understand customer behavior, and provide data-driven recommendations to improve customer retention.

**Internship:** VirtualWorks Data Analytics Internship – Task 2

## Business Objectives

- Calculate the overall customer churn rate.
- Analyze churn based on contract type, tenure, payment method, and monthly charges.
- Identify the top three customer segments associated with higher churn.
- Develop actionable business recommendations to improve customer retention.

## Dataset Overview

- **Total customer records:** 7,043
- **Target variable:** `churn`
- **Data format:** CSV

The dataset contains customer information, including tenure, contract type, payment method, monthly charges, total charges, and internet services.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning and Preparation

- Inspected dataset structure and data types.
- Identified and handled missing values.
- Checked for duplicate records.
- Standardized missing values in the internet service column.
- Created customer tenure groups.
- Segmented monthly charges into quartiles.

## Exploratory Data Analysis

Analyzed customer churn across four dimensions:

1. Contract type
2. Customer tenure
3. Payment method
4. Monthly charge groups

Created visualizations to compare customer churn rates across these customer segments.

## Key Findings

### Overall Churn

- **Total customers:** 7,043
- **Churned customers:** 1,855
- **Retained customers:** 5,188
- **Overall churn rate:** 26.34%

### Top Three High-Risk Segments

| Customer Segment | Churn Rate | Difference vs. Rest |
|---|---:|---:|
| Month-to-month contract | 41.92% | +35.54 percentage points |
| 0–12 months tenure | 42.75% | +30.05 percentage points |
| Highest monthly charge quartile | 37.48% | +14.85 percentage points |

*Note: These findings represent observed associations and do not establish causation.*

## Business Recommendations

### 1. Improve Contract Retention

Encourage month-to-month customers to consider longer-term contracts through loyalty benefits and targeted incentives.

### 2. Strengthen New-Customer Onboarding

Introduce structured onboarding, proactive customer support, and regular follow-ups during the first year.

### 3. Review Pricing Strategies

Evaluate higher-priced service packages and provide suitable pricing options to customers with high monthly charges.

## Project Structure

```text
telecom-customer-churn-analysis/
│
├── telecom_customer_churn_analysis.ipynb
├── telecom_customers.csv
└── VirtualWorks_Telecom_Customer_Churn_Report.docx
```

## Conclusion

The analysis highlights customer segments associated with higher churn rates. Improving contract retention, strengthening new-customer onboarding, and reviewing pricing strategies can help the business develop more effective customer retention initiatives.

---

**Project Type:** Data Analytics  
**Internship:** VirtualWorks Data Analytics Internship  
**Domain:** Telecommunications
