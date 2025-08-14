# Credit Risk Prediction Model

## 📌 Project Overview
This project aims to build an **end-to-end machine learning solution** to predict the likelihood of loan defaults for a lending company. The solution supports risk management by identifying high-risk borrowers, enabling better credit approval decisions, and reducing potential financial losses.

## 🎯 Objectives
- Predict loan default risk using supervised machine learning models.
- Improve recall for high-risk borrowers while maintaining balanced performance.
- Provide actionable business insights through data visualization and feature importance analysis.

## 📂 Dataset
The dataset consists of loan application records, including borrower information, loan details, and repayment status. It contains both **accepted and rejected loan applications**.

**Data Files:**
- `loan_data.csv` → main dataset
- `data_dictionary.xlsx` → column descriptions

## ⚙️ Workflow
1. **Business Understanding**
   - Define objectives and business metrics (focus on recall for high-risk loans).
   
2. **Data Understanding**
   - EDA: missing value analysis, outlier detection, target imbalance.
   
3. **Data Preparation**
   - Handle missing values (drop >20%, impute <20%).
   - Encode categorical variables (Ordinal, Label Encoding, One-Hot Encoding).
   - Outlier handling using IQR method.
   - Feature engineering (credit age, loan-to-income ratio, interaction features).
   - Data balancing using SMOTE.

4. **Modeling**
   - Algorithms: Logistic Regression, Random Forest, XGBoost.
   - Model evaluation using ROC-AUC, Precision, Recall, F1-score.
   - Threshold tuning to optimize recall.

5. **Evaluation & Insights**
   - Identify top predictive features.
   - Visualize results for stakeholder communication.

6. **Presentation**
   - Designed infographic & visual dashboard for business teams.

## 📊 Results
- **Best Model:** XGBoost with threshold tuning.
- **Improved Recall:** Increased detection rate for high-risk borrowers.
- **Key Predictors:** Interest rate, sub-grade, credit history age, revolving utilization.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn, Imbalanced-learn
- **Visualization:** Matplotlib, Seaborn, Infographics
- **Environment:** Jupyter Notebook / Google Colab

## 📌 Key Takeaways
- Data preprocessing and feature engineering significantly improve model performance.
- Business metrics (recall for high-risk loans) can be more important than accuracy.
- Communicating results visually helps stakeholders understand and trust the model.

---
