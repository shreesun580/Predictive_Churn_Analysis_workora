# Customer Churn Prediction using Machine Learning

Workora Internship

## Project Overview
This project predicts customer churn probability using machine learning classification algorithms. It analyzes customer information and assigns Low, Medium, or High churn-risk categories to support customer retention strategies.

## Objectives
- Analyze customer churn patterns.
- Preprocess numerical and categorical data.
- Train and compare Logistic Regression and Random Forest models.
- Evaluate model performance using classification metrics.
- Generate customer-level churn probability and risk scores.

## Dataset
- Total records: 800 customers
- Total columns: 13
- Missing values: 0
- Duplicate records: 0
- Target variable: `Churn`
- Churn rate: 41.75%

The project uses a synthetic customer churn dataset.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab

## Methodology
1. Data loading and inspection
2. Data quality checking
3. Feature selection
4. 80:20 stratified train-test split
5. One-Hot Encoding for categorical features
6. MinMax Scaling for numerical features
7. Model training
8. Model evaluation
9. ROC curve visualization
10. Churn probability prediction and risk categorization

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 63.75% | 60.62% |
| Precision | 57.63% | 53.03% |
| Recall | 50.75% | 52.24% |
| F1 Score | 53.97% | 52.63% |
| ROC-AUC | 0.6808 | 0.6456 |

Logistic Regression achieved the best overall performance across most evaluation metrics.

## Customer Risk Segmentation

| Risk Category | Customers | Percentage |
|---|---:|---:|
| Low Risk | 327 | 40.88% |
| Medium Risk | 281 | 35.12% |
| High Risk | 192 | 24.00% |

Average predicted churn probability: **41.69%**

Risk categories are based on project-defined probability thresholds:
- Low Risk: Below 30%
- Medium Risk: 30%–60%
- High Risk: Above 60%

## Project Files
- `Predictive_Churn_Analysis.ipynb` – Complete machine learning workflow.
- `customer_churn_risk_predictions.csv` – Customer-level churn probability and risk predictions.

## Conclusion
Logistic Regression performed better overall than Random Forest on the test dataset. The project demonstrates an end-to-end customer churn prediction workflow, from data preprocessing to customer risk scoring.

The model's performance is moderate and can be improved through feature engineering, hyperparameter tuning, and further validation.

## Disclaimer
This project uses synthetic data for educational and portfolio purposes. Predictions are estimates and should not be treated as confirmed customer churn outcomes.

## Author
**S. SHREE VATHY**
