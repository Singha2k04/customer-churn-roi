# Customer Churn Prediction and Retention ROI Analysis

## Problem
Which telecom customers are likely to leave, and is a retention offer worth its cost?

## Data
Telco Customer Churn (IBM sample dataset) from Kaggle: 7,043 customers.

## Method
Cleaning, exploratory analysis, logistic regression, ROI scenarios, Power BI dashboard.

## Results
- Overall churn: 26.54%
- Month-to-month churn: 42.7%
- ROC-AUC: 0.841 | Recall: 0.79 | Precision: 0.51
- Estimated net revenue benefit (test group): 58,273 (ROI 183%, base case)

## Recommendation
Pilot a retention offer, such as an annual-contract incentive, on customers whose expected benefit exceeds its cost, and compare them with a control group.


## Limitations
ROI assumes offer cost 50, success rate 30% and 12 extra months. It counts revenue, not profit.

![Dashboard](dashboard.png)

## Files
- churn_analysis.ipynb
- churn_dashboard.pbix
- churn_presentation.pdf

## Tools
Python, pandas, scikit-learn, matplotlib, Power BI, Google Notebook, GitHub.
