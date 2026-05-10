# 📊 Customer Churn Prediction & Risk Segmentation

## 🔍 Project Overview

This project focuses on predicting customer churn for a telecom company using Machine Learning techniques. The goal of the project is to identify customers who are likely to leave the company and analyze the key factors contributing to churn.

The project includes:
- Data cleaning and preprocessing
- Feature engineering
- Machine Learning model training
- Model evaluation and comparison
- Customer risk segmentation
- Business insights and recommendations
- Data visualization

---

# 📁 Dataset Information

- Dataset: Telco Customer Churn Dataset
- Source: IBM Sample Dataset
- Total Records: 7043 customers
- Problem Type: Binary Classification

Target Variable:
- `Churn`
  - Yes → Customer left
  - No → Customer stayed

---

# 🛠️ Technologies & Libraries Used

## Programming Language
- Python

## Libraries Used
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# ⚙️ Project Workflow

## 1️⃣ Data Loading & Exploratory Data Analysis (EDA)

Performed:
- Dataset loading using Pandas
- Shape and datatype inspection
- Null and hidden missing value detection
- Summary statistics
- Correlation heatmap analysis
- Churn distribution analysis

---

## 2️⃣ Data Cleaning & Preprocessing

Performed:
- Converted `TotalCharges` from object to numeric
- Handled hidden missing values using coercion
- Filled missing values logically based on business understanding
- Converted column names into snake_case format

---

## 3️⃣ Feature Engineering

Created new features such as:
- `charges_per_month`
- `senior_with_no_support`

These features helped improve churn pattern understanding.

---

## 4️⃣ Encoding & Scaling

Performed:
- One-Hot Encoding for categorical variables
- Label Encoding for target variable
- Feature scaling using `StandardScaler`
- Stratified train-test split (80/20)

---

# 🤖 Machine Learning Models Used

The following classification models were trained and compared:

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

---

# 📈 Model Evaluation Metrics

Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

Additional evaluation techniques:
- Confusion Matrix
- ROC Curve Comparison

---

# 🏆 Best Performing Model

## Tuned Logistic Regression

### Final Performance:
| Metric | Score |
|---|---|
| Accuracy | 81% |
| Precision | 67.7% |
| Recall | 54.3% |
| F1-Score | 60.2% |
| ROC-AUC | 0.845 |

The Tuned Logistic Regression model achieved the best overall performance and was selected as the final model.

---

# ⚠️ Customer Risk Segmentation

Customers were segmented into 3 risk categories based on churn probability:

| Risk Tier | Probability |
|---|---|
| 🔴 High Risk | ≥ 0.70 |
| 🟡 Medium Risk | 0.40 – 0.69 |
| 🟢 Low Risk | < 0.40 |

Risk analysis helped identify:
- High-risk customer patterns
- Contract behavior
- Monthly charge trends
- Customer tenure patterns

---

# 📊 Visualizations Included

The project includes multiple visualizations such as:
- Feature Importance Chart
- Churn Rate by Contract Type
- Tenure Distribution by Churn
- Confusion Matrices
- ROC Curve Comparison
- Risk Tier Distribution
- Scatter Plot (Monthly Charges vs Tenure)

---

# 💡 Key Insights

- Customers with month-to-month contracts are more likely to churn.
- High monthly charges increase churn probability.
- Customers with low tenure are at higher risk of leaving.
- Long-term contracts significantly reduce churn risk.

---

# ✅ Business Recommendations

1. Encourage customers to move to long-term contracts using discounts and loyalty rewards.

2. Improve onboarding and support for new customers to reduce early churn.

---

# ⚠️ Limitations

- Limited customer behavior information in dataset
- No customer satisfaction or complaint data
- Basic feature engineering used
- More advanced models and additional data could improve performance further

---

# 🚀 Future Improvements

Possible future improvements:
- Advanced feature engineering
- XGBoost implementation
- Hyperparameter optimization
- Customer lifetime value analysis
- Deployment using Streamlit or Flask

---

# 📂 Project Structure

```text
customer-churn-prediction/
│
├── analysis.ipynb
├── requirements.txt
├── README.md
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── charts/
```

---

# ▶️ How to Run the Project

## Clone Repository

```bash
git clone https://github.com/yourusername/customer-churn-prediction.git
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run Notebook

Open:
```text
analysis.ipynb
```

and run all cells.

---

# 📌 Learning Outcomes

This project helped in understanding:
- Real-world data preprocessing
- Feature engineering
- Classification models
- Model evaluation
- Churn prediction
- Business-focused data analysis
- Risk segmentation

---

# 👨‍💻 Author

Saransh Malik

```
