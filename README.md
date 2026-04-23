# 💳 CreditWise Loan Approval System

## 📌 Overview

A machine learning system designed to predict loan approval decisions based on applicant financial and demographic data. The goal is to assist financial institutions in improving decision consistency and reducing manual bias.

---

## ⚙️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib / Seaborn

---

## 🧠 Approach

* Data Cleaning & Preprocessing (handling missing values, encoding)
* Feature Engineering (income ratios, categorical encoding)
* Model Training (Logistic Regression / Decision Tree)
* Model Evaluation (Accuracy, Precision, Recall, F1-score)

---

## 📊 Results

* Achieved balanced performance across precision and recall
* Improved decision consistency compared to manual evaluation
* Suitable baseline model for financial risk assessment systems

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
python src/model_training.py
```

---

## 📁 Project Structure

```
CreditWise-Loan-Approval/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── raw/
│   │   └── loan_data.csv
│   └── processed/
│       └── clean_data.csv
│
├── notebooks/
│   └── Creditwise_Loan.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── feature_engineering.py
│   ├── model_training.py
│   ├── evaluation.py
│   └── utils.py
│
├── models/
│   └── loan_model.pkl
│
└── outputs/
    ├── plots/
    └── results.txt
```

---

## 📈 Key Highlights

* End-to-end ML pipeline from raw data to prediction
* Modular and scalable project structure
* Clear separation of data, code, and outputs
* Reusable components for similar classification problems

---

## 🔮 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Model deployment using Flask/FastAPI
* Integration with real-time financial datasets
* Explainable AI (SHAP / LIME) for decision transparency

---

## 👩‍💻 Author

Archita Mohite
[GitHub Profile](https://github.com/ArchitaM0625)
