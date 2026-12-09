# 🌳 Decision Tree Classification

A hands-on implementation of Decision Tree Classification, from scratch using NumPy to Scikit-Learn, including model evaluation and hyperparameter tuning.

## 📁 Project Structure

```text
Day_25_DecisionTreeClassifier/
├── 01_Decision_Tree_From_Scratch.ipynb
├── 02_Decision_Tree_Using_Scikit_Learn.ipynb
├── README.md
└── requirements.txt
```

## 🧠 Topics Covered

- Gini Impurity and Entropy
- Information Gain and Weighted Gini
- Best Split Selection
- Decision Tree from Scratch using NumPy
- Decision Tree Classification using Scikit-Learn
- Confusion Matrix and Classification Report
- Tree Visualization and Feature Importance
- Overfitting, Pruning, and Hyperparameters
- GridSearchCV and 5-Fold Cross-Validation

## 📊 Dataset

**Wine Classification Dataset — Scikit-Learn**

| Property | Value |
|---|---|
| Samples | 178 |
| Features | 13 |
| Classes | 3 |
| Problem Type | Multiclass Classification |

## ⚙️ Model & Hyperparameter Tuning

Used `DecisionTreeClassifier` and `GridSearchCV` to optimize:

- `criterion`
- `max_depth`
- `min_samples_split`
- `min_samples_leaf`

**Best Parameters:**

```python
{
    'criterion': 'gini',
    'max_depth': 3,
    'min_samples_leaf': 2,
    'min_samples_split': 2
}
```

## 📈 Results

| Metric | Original Model | Tuned Model |
|---|---:|---:|
| Test Accuracy | 94.44% | **100%** |
| Tree Depth | 4 | 3 |
| Number of Leaves | 8 | 7 |

> Note: Results are based on one train-test split with 36 test samples.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

## 🚀 Run Locally

```bash
pip install -r requirements.txt
jupyter notebook
```

## 🎯 Key Takeaways

- Implemented Decision Tree split selection from scratch.
- Built and evaluated a multiclass classification model.
- Visualized decision trees and feature importance.
- Improved model performance through hyperparameter tuning.

---

**Part of my AI/ML Job Readiness Journey.**
