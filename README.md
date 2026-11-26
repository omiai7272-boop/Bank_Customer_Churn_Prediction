# Bank Customer Churn Prediction 🏦

A **Bank Customer Churn Prediction** project developed using **Python** and **Power BI** to predict which customers are likely to leave the bank, identify the key drivers of churn, and present the insights in an interactive dashboard.

### 📌 Project Features
- Customer churn analysis
- Churn rate analysis
- Churn by geography
- Churn by gender
- Churn by age group
- Churn by number of products
- Churn by active membership
- Churn by tenure
- Machine learning model comparison
- Feature importance analysis

### 🛠️ Tools Used
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Scikit-learn
- XGBoost
- Jupyter Notebook
- Power BI
- Data Cleaning
- Data Analysis
- Data Visualization
- Dashboard Development

### 📊 Dataset Fields
The analysis uses data containing:
- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Has Credit Card
- Is Active Member
- Estimated Salary
- Exited (Target)

The dataset has **10,000 customers** and **14 columns**, with no missing values or duplicates. The overall churn rate is **20.37%**.

### 🤖 Model Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.8080 | 0.5891 | 0.1867 | 0.2836 | 0.7748 |
| Random Forest | 0.8630 | 0.7759 | 0.4595 | 0.5772 | 0.8522 |
| XGBoost | 0.8535 | 0.6926 | 0.5037 | 0.5832 | 0.8333 |

### 🔍 Key Findings
- About 1 in 5 customers churned
- Age is the most important predictor of churn
- Balance, Credit Score, Estimated Salary and Number of Products also play a major role
- Random Forest and XGBoost clearly outperform Logistic Regression
- XGBoost achieved the best F1-score

### 📈 Power BI Dashboard
- KPI cards for Total, Churned and Retained Customers and Churn Rate
- Churn breakdown by Geography, Gender, Age Group, Active Membership, Products and Tenure
- Feature importance chart
- Slicers for Geography, Gender and Active Membership
- Second page with tenure trend and churn by geography

### 📁 Files in This Repository
- `Bank_Customer_Churn_Prediction.ipynb` – Python notebook
- `Bank_Churn_Dashboard.pbix` – Power BI dashboard
- `Churn_Modelling.csv` – Dataset

### 🎯 Objective
The objective of this project is to analyze bank customer data, predict customer churn using machine learning, and present the results in an interactive Power BI dashboard that helps the bank design targeted customer retention strategies.
