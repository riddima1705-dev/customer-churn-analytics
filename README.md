# customer-churn-analytics
# End-to-End Customer Churn Prediction & Analytics

An end-to-end data analytics and machine learning project analyzing the **Telco Customer Churn** dataset (7,043 records) using **MySQL**, **Python (Pandas, NumPy, Matplotlib, Seaborn)**, and **Scikit-learn**.

## What This Project Does
- **SQL Exploration (`churn_queries.sql`):** Aggregates churn rates by contract type, tenure, monthly charges, and isolates high-risk customer segments.
- **Data Cleaning & EDA (`customer_churn_analysis.ipynb`):** Cleans `TotalCharges` type issues, visualizes churn drivers, and prepares features using one-hot encoding.
- **ML Modeling:** Trains and compares **Logistic Regression** vs. **Random Forest** using precision, recall, and F1-score, plus extracts the top 10 features driving churn.

## Key Takeaways
- **Month-to-month contracts** show significantly higher churn than one- or two-year contracts.
- **Tenure**, **TotalCharges**, and **MonthlyCharges** are among the strongest predictors of customer retention.
