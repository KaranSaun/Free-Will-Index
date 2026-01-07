# 🧠 Free Will Index

Free Will Index is a machine learning project that measures **how predictable a human decision is** based on behavioral factors.

The system predicts whether a person is likely to **repeat** or **change** a decision and converts this predictability into a numerical score called the **Free Will Index**.

---

## 📌 Problem Statement

Humans believe they make free choices, but many decisions follow consistent patterns.
This project aims to measure **behavioral predictability** using machine learning.

The goal is **not philosophical free will**, but understanding **decision patterns** from data.

---

## ⚙️ Tech Stack

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Streamlit  
- Joblib  

---

## 🧠 Machine Learning Approach

- Supervised **classification** problem  
- Target variable: **Repeat / Change decision**
- Features include:
  - Financial stress
  - Decision type
  - Risk level
  - Emotional state
  - Confidence level
  - Past outcome

### Models Used
- Logistic Regression  
- Decision Tree  
- Random Forest  
- Support Vector Machine (SVM)

Models were compared using **training vs testing accuracy** to check overfitting.

---

## 🔧 Hyperparameter Tuning

- Applied **GridSearchCV** on Random Forest  
- Tuned number of trees and tree depth  
- Selected the best performing model without increasing complexity

---

## 📊 Output

The model provides:
- **Decision Prediction** → Repeat or Change  
- **Free Will Index** → Derived from model confidence  

**Formula:**
