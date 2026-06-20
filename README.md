# 🚀 Boosting Algorithms Practice

A hands-on collection of practice notebooks covering three of the most widely used **boosting algorithms** in machine learning — **AdaBoost**, **Gradient Boosting**, and **XGBoost**. Each notebook walks through dataset preparation, model training, hyperparameter experimentation, evaluation, and feature importance analysis, with reflection questions to reinforce conceptual understanding.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Regression-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Practice%20%2F%20Learning-yellow)

---

## 📂 Repository Structure

```
Boosting-Algorithm-Practice/
│
├── AdaBoost_Practice_HR.ipynb            # AdaBoost on a synthetic classification dataset
├── Gradient_Boosting_Practice_HR.ipynb   # Gradient Boosting on the Breast Cancer dataset
├── XGBoost_Practice_HR.ipynb             # XGBoost regression on the California Housing dataset
└── README.md
```

---

## 📘 Notebook Overviews

### 1️⃣ AdaBoost (Adaptive Boosting)
**File:** `AdaBoost_Practice_HR.ipynb`

A binary classification practice notebook built on a synthetic dataset generated with `make_classification`.

**Covers:**
- Synthetic dataset generation and visualization
- Baseline weak learner (decision stump, `max_depth=1`)
- `AdaBoostClassifier` training and evaluation
- Weak learner vs. AdaBoost performance comparison
- Effect of `n_estimators` on accuracy (experiment + plot)
- Effect of `learning_rate` on accuracy (experiment + plot)
- Feature importance visualization
- Bonus: swapping the base estimator for Logistic Regression

---

### 2️⃣ Gradient Boosting
**File:** `Gradient_Boosting_Practice_HR.ipynb`

A classification notebook using the **Breast Cancer Wisconsin dataset** (`sklearn.datasets.load_breast_cancer`).

**Covers:**
- Data inspection and class distribution / imbalance check
- Stratified train-test split
- `GradientBoostingClassifier` training
- Evaluation via accuracy, confusion matrix, and classification report
- Effect of `learning_rate` on model accuracy
- Effect of tree depth (`max_depth`) on performance
- Top-10 feature importance ranking and visualization
- Written reflections on overfitting, shallow trees, and Gradient Boosting vs. Random Forest

---

### 3️⃣ XGBoost
**File:** `XGBoost_Practice_HR.ipynb`

A regression notebook using the **California Housing dataset** (`fetch_openml`).

**Covers:**
- Baseline `XGBRegressor` training
- Model evaluation using RMSE and R² Score
- Hyperparameter tuning with `GridSearchCV` across `n_estimators`, `max_depth`, `learning_rate`, `subsample`, and `colsample_bytree`
- Comparison of baseline vs. tuned model performance
- Reflection on the impact of learning rate and tuning on regression performance

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
|---|---|
| Language | Python 3 |
| Data Handling | NumPy, Pandas |
| Visualization | Matplotlib |
| Machine Learning | scikit-learn (AdaBoost, Gradient Boosting), XGBoost |
| Model Tuning | GridSearchCV |
| Environment | Jupyter Notebook |

---

## ⚙️ Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/Boosting-Algorithm-Practice.git
cd Boosting-Algorithm-Practice
```

### 2. Install dependencies
```bash
pip install numpy pandas matplotlib scikit-learn xgboost jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```

Then open any of the three `.ipynb` files to explore the code, run the cells, and review the experiments.

---

## 🎯 Key Learning Outcomes

- Understanding how **sequential ensemble learning** improves on weak learners
- Comparing the mechanics of AdaBoost (weight reweighting) vs. Gradient Boosting (residual fitting) vs. XGBoost (regularized gradient boosting)
- Practical experience tuning hyperparameters like `n_estimators`, `learning_rate`, and `max_depth`
- Interpreting model behavior through feature importance and evaluation metrics
- Recognizing overfitting risks and trade-offs across boosting methods

---

## 👤 Author

**HR Anik**

- 📧 Email: [anik841823@gmail.com](mailto:anik841823@gmail.com)
- 💼 LinkedIn: [linkedin.com/in/hr-anik-3695472a5](https://www.linkedin.com/in/hr-anik-3695472a5/)

---

## 📄 License

This repository is intended for educational and practice purposes. Feel free to fork, study, and build upon it.

⭐ If you find this useful, consider giving the repo a star!
