# 📊 Customer Churn Analysis & Prediction

## Project Overview
An end-to-end Data Analytics and Machine Learning project that analyzes customer churn in a telecommunications company and predicts which customers are likely to leave.

The project uses Python for data analysis and machine learning, and Power BI for interactive business intelligence visualization.

## 🎯 Business Problem
Customer churn affects revenue and business growth. The objective of this project is to:
- Analyze customer behavior and churn patterns.
- Identify factors associated with customer churn.
- Build machine learning models to predict customer churn.
- Present business insights through a Power BI dashboard.

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Power BI
- DAX

## 📁 Project Files
- `Customer_Churn_Prediction.ipynb` – Python data analysis and machine learning implementation.
- `Customer_Churn_Analysis.pbix` – Interactive Power BI dashboard.

## 🤖 Machine Learning Models

Two classification algorithms were implemented:

1. Logistic Regression
2. Random Forest Classifier

### Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 77.64% |
| Random Forest | 79.56% |

Random Forest achieved higher overall accuracy in this experiment.

However, its recall for the churn class was 50%, indicating that further model improvement is needed to identify more customers likely to leave.

## 📈 Power BI Dashboard

The interactive dashboard includes:

- Total Customers
- Customers Churned
- Churn Rate
- Churn by Contract Type
- Churn by Internet Service
- Churn by Payment Method
- Churn by Customer Tenure
- Churn by Monthly Charges

## 💡 Key Business Insights

- Month-to-month contract customers show comparatively high churn.
- Customers using electronic checks show comparatively high churn.
- Customer tenure is an important factor to investigate.
- Monthly charges can help identify customer segments with different churn patterns.

## 📊 Project Results

- Total Customers: 7,043
- Customers Churned: 1,869
- Overall Churn Rate: 26.54%
- Best Accuracy: 79.56% (Random Forest)

## 🚀 Future Improvements

- Improve churn prediction recall.
- Perform hyperparameter tuning.
- Explore additional classification algorithms.
- Improve feature selection.
- Develop more customer retention strategies.

## 👩‍💻 Author

Aspiring Data Analyst | Python | SQL | Power BI | Machine Learning

This project was developed as part of my practical learning journey in Data Analytics and Machine Learning.
