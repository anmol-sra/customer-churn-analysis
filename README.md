# Customer Churn Analysis
**Anmol Sra | Started November 8, 2026**

## Project Overview
This project analyzes telecommunications customer data to identify patterns associated with customer churn! Using Python, I explored customer characteristics, cleaned the dataset, and created visualizations to better understand factors associated with customers leaving the company.

The ultimate goal is to identify trends that could help a telecommunications company improve customer retention.

## Tools used:
- Python 3.11.9
- Pandas --> data cleaning and analysis
- Matplotlib --> data visualization
- Jupyter Notebook --> interactive data analysis
- VS Code --> development environment

## Dataset
Source: [IBM Telco Customer Churn Dataset](https://github.com/IBM/telco-customer-churn-on-icp4d)
The dataset contains 7043 customer records and 21 columns that include customer demographics, contract types, monthly charges, customer tenure, and churn status.

## Data Cleaning
There was a data quality issue in the 'TotalCharges' column during data exploration.

### Issue identified:
- The 'TotalCharges' column was stored as a string instead of a numeric data type (either float or int)
- 11 out of the 7043 customers had blank 'TotalCharges' values.
- All 11 affected customers had a tenure of 0 months

### Solution:
- Converted 'TotalCharges' to a numeric data type using Pandas
- Replaced non-numeric values with 'NaN' (Not a Number) to represent missing data
- Retained all 7043 customer records rather than deleting customers with missing charges

### Reasoning:
Preserving these records prevents unnecessary data loss! Missing values are represented rather than incorrectly assuming customers had zero total charges.

## Data Validation
- Checked the dataset for missing values
- Identified 11 missing values in TotalCharges
- Confirmed there were no duplicate customer IDs
- Calculated overall customer churn rate:  26.54%

## Key Findings

### 1. Contract Type and Customer Churn

![Customer Churn by Contract Type](images/churn_by_contract.png)

- Month-to-month contracts had a churn rate of approximately 42.7%.
- One-year contracts had a churn rate of approximately 11.3%.
- Two-year contracts had a churn rate of approximately 2.8%.
- Customers on shorter contracts experienced significantly higher churn rates.

### 2. Monthly Charges and Customer Churn

![Average Monthly Charges by Churn](images/avg_monthly_charges_by_churn.png)

- Customers who churned had average monthly charges of approximately $74.44.
- Customers who stayed had average monthly charges of approximately $61.27.
- Higher monthly charges were associated with customer churn.

### 3. Customer Tenure and Churn

![Average Customer Tenure by Churn](images/tenure_by_churn.png)

- Customers who churned had an average tenure of approximately 18 months.
- Customers who stayed had an average tenure of approximately 38 months.
- Shorter customer tenure was associated with churn.

## Preliminary Business Recommendations
- Investigate retention strategies for month-to-month customers.
- Evaluate customer satisfaction and pricing concerns among higher-paying customers.
- Explore onboarding and early customer engagement programs.

These findings show associations rather than proven causal relationships.

## How to Run the Project:
1. Download or clone this repository
2. Install the required Python libraries: 'pip install pandas matplotlib jupyter ipykernel'
3. Open notebooks/customer_churn_analysis.ipynb in VS Code or Jupyter Notebook
4. Run all notebook cells from top to bottom.

## Project Structure:
```text
customer-churn-analysis/
├── data/
│   └── Telco-Customer-Churn.csv
├── images/
│   ├── churn_by_contract.png
│   ├── avg_monthly_charges_by_churn.png
│   └── tenure_by_churn.png
├── notebooks/
│   └── customer_churn_analysis.ipynb
├── .gitignore
└── README.md
```

## Conclusion
This project helped me develop practical experience using Python for data cleaning, exploratory data analysis, and visualization. By examining contract types, monthly charges, and customer tenure, I identified patterns associated with customer churn and developed potential business recommendations based on the results.