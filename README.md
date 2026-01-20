#  Student AI Usage Classification Project

## 📌 Project Overview

This project builds and evaluates multiple **machine learning classification models** to predict whether a student uses AI tools (`Yes/No`) based on demographic and behavioral features.

The workflow compares model performance **before and after hyperparameter tuning**, using standard evaluation metrics and visualizations.

---

## 📂 Dataset

* **File name:** `students_ai_usage.csv`
* **Target column:** `uses_ai`

  * `Yes → 1`
  * `No → 0`

Missing values in the target column are removed before modeling.

---

## ⚙️ Technologies Used

* **Python**
* **Libraries:**

  * pandas, matplotlib, seaborn
  * scikit-learn

---

##  Models Implemented

The following classification algorithms are trained and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Support Vector Machine (RBF Kernel)
5. Naive Bayes

All models are trained using a **Pipeline** that includes preprocessing and model fitting.

---

##  Data Preprocessing

* Numerical features: **StandardScaler**
* Categorical features: **OneHotEncoder** (`handle_unknown='ignore'`)
* Implemented using **ColumnTransformer**

---

##  Train–Test Split

* 80% Training data
* 20% Test data
* Stratified split to preserve class distribution

---

## 📊 Evaluation Metrics

Each model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score

Metrics are calculated:

* **Before hyperparameter tuning**
* **After hyperparameter tuning**

---

## 🔍 Hyperparameter Tuning

Hyperparameter optimization is performed using **GridSearchCV**:

| Model               | Tuned Parameters |
| ------------------- | ---------------- |
| Logistic Regression | C                |
| KNN                 | n_neighbors      |
| Decision Tree       | max_depth        |
| SVM (RBF)           | C, gamma         |
| Naive Bayes         | Not applicable   |

Cross-validation folds are dynamically adjusted based on dataset size.

---

## 📈 Visualization

Seaborn bar plots are used to compare:

* Accuracy
* Precision
* Recall
* F1-Score

**Before vs After Tuning** for all models.

---

## ✅ Key Outcomes

* Demonstrates the impact of hyperparameter tuning
* Shows how preprocessing pipelines simplify ML workflows
* Provides a clean comparison across multiple classifiers

---

## ▶️ How to Run

1. Install dependencies:

```bash
pip install pandas matplotlib seaborn scikit-learn
```

2. Update the dataset path if required:

```python
csv_file = "Downloads/students_ai_usage.csv"
```

3. Run the script in Jupyter Notebook or any Python IDE.

---

##  Author

**Nisha S**
Aspiring Data Scientist | Machine Learning Enthusiast

---

## 🔗 License

This project is for educational and portfolio purposes.
