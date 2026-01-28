# 🩺 Diabetes Prediction with Imbalanced Data Handling

This project builds a machine learning model to predict diabetes using clinical data, with a focus on handling class imbalance and improving performance through hyperparameter tuning.


## 📊 Dataset

The dataset contains medical features such as glucose level, blood pressure, BMI, age, and other health indicators.

**Target Variable**
- `1` → Diabetes  
- `0` → No Diabetes  


## ⚙️ Approach

- Exploratory Data Analysis (EDA)  
- Handle class imbalance using **SMOTE**  
- Build a **k-Nearest Neighbors (kNN)** classification model  
- Use a **pipeline** to combine scaling, SMOTE, and modeling  
- Apply **GridSearchCV** for automated hyperparameter tuning  

## 📈 Results

Model performance improved after tuning:

- **Accuracy:** 0.65 → **0.74**  
- **F1-score:** 0.51 → **0.67**

Evaluation focused on F1-score and confusion matrix analysis to better detect diabetic cases.

## 🧠 Skills Demonstrated

Machine Learning · Classification · kNN · SMOTE · Imbalanced Data Handling · Hyperparameter Tuning · Model Evaluation · Python · Scikit-learn


## 💻 Code

You can review the full project code in the shared notebook or run it directly in Google Colab:

👉 **[Open the notebook in Google Colab](https://colab.research.google.com/drive/1u5sVNf7Roo_SV1FFwBC0stPE6ycfd4HN?usp=sharing)**
