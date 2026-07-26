# Customer Churn Analysis and Retention Strategy

## Project Overview
This capstone project analyzes customer churn for a subscription-style business. The goal is to identify why customers leave, predict high-risk customers, and create a practical retention implementation plan.

## Business Problem
The business is losing customers and needs a data-driven approach to reduce churn. The analysis focuses on customer tenure, charges, contract type, payment method, billing behavior, and senior-citizen status.

## Dataset
- Source file: `data/raw_data.csv`
- Cleaned file: `data/cleaned_data.csv`
- Rows: 500
- Columns: 9
- Target variable: `Churn`
- Overall churn rate: 10.6%

## Success Metrics
- Reduce churn rate over time
- Increase retention rate for high-risk customers
- Improve recall of churn prediction model
- Track saved revenue from retention campaigns

## Analysis Techniques
1. Exploratory Data Analysis
2. Statistical hypothesis testing
3. Chi-square analysis for categorical churn drivers
4. Logistic Regression churn prediction
5. Random Forest benchmark model
6. Customer risk segmentation

## Key Findings
- Month-to-month contracts show the highest churn rate at 20.6%.
- Churned customers have much lower average tenure (6.0) than retained customers (40.2).
- Monthly charges are statistically different between churned and retained customers.
- Contract type is a significant churn driver based on chi-square testing.
- The Logistic Regression model achieved recall of 100.0%, making it useful for identifying customers at risk.

## Implementation Plan
1. Launch early-tenure onboarding for customers in their first 6-12 months.
2. Offer contract-upgrade incentives for month-to-month customers.
3. Review pricing and discounts for high monthly-charge customers.
4. Use churn-risk scores to prioritize retention calls and offers.
5. Monitor churn rate, retention campaign conversion, customer lifetime value, and saved revenue monthly.

## Repository Structure
```text
customer_churn_analysis/
├── README.md
├── capstone_analysis.ipynb
├── requirements.txt
├── data/
│   ├── raw_data.csv
│   ├── cleaned_data.csv
│   └── churn_risk_scores.csv
├── notebooks/
│   ├── 1_data_cleaning.ipynb
│   ├── 2_eda.ipynb
│   └── 3_analysis.ipynb
├── reports/
│   ├── executive_summary.pdf
│   ├── technical_report.pdf
│   └── hypothesis_tests_results.txt
├── presentation/
│   └── business_presentation.pptx
├── assets/
│   └── chart images
└── portfolio/
    └── index.html
```

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook capstone_analysis.ipynb
```

## Tools Used
Python, Pandas, NumPy, Matplotlib, SciPy, Scikit-learn, ReportLab, Jupyter Notebook.
