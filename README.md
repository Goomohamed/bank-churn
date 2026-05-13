# 🏦 Bank Churn Prediction — Big Data Analytics with PySpark

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![PySpark](https://img.shields.io/badge/PySpark-3.x-orange?style=for-the-badge&logo=apachespark)
![MLlib](https://img.shields.io/badge/MLlib-Machine%20Learning-green?style=for-the-badge)
![Colab](https://img.shields.io/badge/Google%20Colab-Ready-yellow?style=for-the-badge&logo=googlecolab)

> **Predict which bank customers are likely to churn using a full Big Data pipeline built with Apache Spark.**

---

## 📌 Project Overview

This project builds a complete **Big Data Machine Learning pipeline** to analyze bank customer behavior and predict customer churn (whether a customer will leave the bank or stay).

Using **PySpark** and **MLlib**, the pipeline processes data at scale, performs distributed analytics with **Spark SQL**, engineers meaningful features, trains classification models, and evaluates their performance — all in a single Google Colab notebook.

---

## 🗂️ Dataset

| Column | Description |
|---|---|
| `CustomerId` | Unique customer identifier |
| `CreditScore` | Customer credit score |
| `Geography` | Country (France, Germany, Spain) |
| `Gender` | Male / Female |
| `Age` | Customer age |
| `Tenure` | Years with the bank |
| `Balance` | Account balance |
| `NumOfProducts` | Number of bank products used |
| `HasCrCard` | Has credit card (1/0) |
| `IsActiveMember` | Is active member (1/0) |
| `EstimatedSalary` | Estimated annual salary |
| `Exited` | **Target** — 1 = Churned, 0 = Retained |

---

## 🏗️ Project Structure

```
Bank_Churn/
│
├── bank_churn_pyspark_colab.ipynb   ← Main notebook (run on Colab)
├── train.csv                         ← Dataset
└── README.md
```

---

## ⚙️ Big Data Concepts Applied

| Concept | How It's Used |
|---|---|
| **Volume** | Processing large-scale customer data |
| **Distributed Processing** | Spark distributes computation across cores |
| **Lazy Evaluation** | Transformations run only when an action is called |
| **Partitioning** | `repartition(4)` for parallel processing |
| **Caching** | `cache()` to avoid recomputing DataFrames |
| **ETL Pipeline** | Extract → Transform → Load workflow |

---

## 🔄 Pipeline Steps

```
Raw CSV Data
    │
    ▼
Load with Spark (inferSchema)
    │
    ▼
Explore (show, printSchema, describe)
    │
    ▼
Clean (dropna, remove outliers)
    │
    ▼
Feature Engineering
(Gender encode, Geography encode, AgeGroup, HasBalance)
    │
    ▼
Spark SQL Analytics
(Churn rate by Geography, Gender, Age)
    │
    ▼
Optimization (cache + repartition)
    │
    ▼
VectorAssembler → Feature Vector
    │
    ▼
Train/Test Split (80/20)
    │
    ├──► Logistic Regression
    └──► Random Forest (20 trees)
              │
              ▼
        Evaluate (AUC + Accuracy)
              │
              ▼
        Visualize Results
              │
              ▼
        Save Best Model
```

---

## 🤖 Machine Learning Models

### Logistic Regression
- Binary classification model
- Outputs probability of churn (0–1)
- Fast and interpretable baseline

### Random Forest Classifier
- Ensemble of 20 decision trees
- Majority vote across all trees
- Higher accuracy, handles non-linear patterns
- Provides **Feature Importance** scores

---

## 📊 Evaluation Metrics

| Metric | Description |
|---|---|
| **Accuracy** | % of correct predictions overall |
| **AUC (ROC)** | Model's ability to distinguish churned vs retained (1.0 = perfect) |

> AUC is prioritized over Accuracy because the dataset may be imbalanced (more retained than churned customers).

---

## 🔍 Key Features Used

```python
feature_columns = [
    'CreditScore',       # Financial health
    'Geography_encoded', # Country
    'Gender_encoded',    # Gender
    'Age',               # Customer age
    'Tenure',            # Loyalty duration
    'Balance',           # Account balance
    'NumOfProducts',     # Products held
    'HasCrCard',         # Credit card ownership
    'IsActiveMember',    # Activity level
    'EstimatedSalary',   # Income estimate
    'AgeGroup',          # Engineered: age category
    'HasBalance'         # Engineered: has non-zero balance
]
```

---

## 📈 Visualizations

- 🌍 Churn Rate by Geography
- 👤 Age Distribution: Churned vs Retained
- 🌲 Feature Importance (Random Forest)
- 🏆 Model Comparison: AUC & Accuracy

---

## 💡 Business Insights

1. 🌍 **Germany** has the highest churn rate among all countries
2. 👤 **Older customers** are significantly more likely to churn
3. 💰 **Account Balance** is one of the strongest churn predictors
4. 🏃 **Inactive members** are far more likely to leave
5. 🌲 **Random Forest** outperforms Logistic Regression on AUC

---

## 🚀 How to Run

### On Google Colab:

1. Open [Google Colab](https://colab.research.google.com/)
2. Upload `bank_churn_pyspark_colab.ipynb`
3. Upload `train.csv` via the Files panel (📁)
4. Click **Runtime → Run All**

### Requirements (auto-installed in notebook):
```
pyspark
```

---

## 🔮 Future Improvements

- [ ] Hyperparameter tuning with `CrossValidator`
- [ ] Add Gradient Boosted Trees model
- [ ] Real-time prediction with Spark Structured Streaming
- [ ] Deploy model as REST API using FastAPI
- [ ] Interactive dashboard with Streamlit or Power BI

---

## 👤 Author

**Mohamed** — [@Goomohamed](https://github.com/Goomohamed)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
