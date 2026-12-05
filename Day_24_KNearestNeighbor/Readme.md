# K-Nearest Neighbors (KNN) — Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![NumPy](https://img.shields.io/badge/NumPy-Used-blue?logo=numpy)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Used-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-success)

##  Overview

This repository demonstrates the **K-Nearest Neighbors (KNN)** algorithm, a supervised machine learning algorithm used for classification and regression.

The goal of this project was to understand how KNN works internally by implementing it from scratch using NumPy, followed by building, evaluating, and tuning a KNN classification model using Scikit-learn.

---

## 📚 Concepts Covered

- KNN algorithm and how it works
- Classification vs. regression
- Euclidean, Manhattan, and Minkowski distance
- Choosing the optimal value of K
- Bias-variance tradeoff
- Majority voting
- Distance-weighted voting
- Feature scaling using StandardScaler
- Curse of dimensionality
- Hyperparameter tuning using GridSearchCV
- Preventing data leakage using Pipeline

---

## ⚙️ Implementation

### 1. KNN From Scratch (NumPy)

Implemented the KNN algorithm step by step using NumPy.

**Key operations:**

- Calculated distances between training samples and a new data point.
- Used `np.argsort()` to identify the nearest neighbors.
- Retrieved labels of the nearest neighbors.
- Implemented majority voting for classification.
- Implemented distance-weighted voting.
- Applied feature scaling to improve distance calculations.

**Notebook:** `01_KNN_From_Scratch.ipynb`

### 2. KNN Using Scikit-learn

Built a KNN classification model using Scikit-learn.

**Key components:**

| Component | Purpose |
|---|---|
| `train_test_split` | Split data into training and testing sets |
| `StandardScaler` | Standardize numerical features |
| `KNeighborsClassifier` | Build the KNN classification model |
| `accuracy_score` | Evaluate prediction accuracy |
| `confusion_matrix` | Analyze classification predictions |
| `classification_report` | Evaluate precision, recall, and F1-score |

**Notebook:** `02_KNN_Using_Scikit_Learn.ipynb`

### 3. Hyperparameter Tuning

Used `Pipeline` and `GridSearchCV` to find suitable KNN hyperparameters.

**Parameters explored:**

| Hyperparameter | Description |
|---|---|
| `n_neighbors` | Number of nearest neighbors |
| `weights` | Uniform or distance-based voting |
| `metric` | Distance calculation method |
| `p` | Power parameter for Minkowski distance |

**Why Pipeline?**

Using a Pipeline ensures that feature scaling is fitted separately within each cross-validation training fold. This helps prevent data leakage.

---

##  Project Structure

```text
Day_24_KNearestNeighbor/
│
├── 01_KNN_From_Scratch.ipynb
│
├── 02_KNN_Using_Scikit_Learn.ipynb
│
├── README.md
│
└── requirements.txt
```

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

---

## 💡 Key Learnings

Through this project, I developed a practical understanding of:

- How distance-based machine learning algorithms work internally.
- How different distance metrics affect KNN.
- Why feature scaling is important for distance-based algorithms.
- How majority voting and weighted voting work.
- How to implement KNN without relying on Scikit-learn.
- How to evaluate classification models.
- How to tune hyperparameters using GridSearchCV.
- How to prevent data leakage using Scikit-learn Pipeline.

---

## 📊 Evaluation Note

The initial Scikit-learn experiment used a very small illustrative dataset. Although it produced 100% test accuracy, this result is not sufficient to establish generalization performance.

Validation on a larger dataset is a planned improvement.

---

## Learning Journey

This project is part of my ongoing **Machine Learning Learning Journey**, where I focus on understanding algorithms from mathematical fundamentals to practical implementation.

**Next Step:** Decision Tree Algorithm 

---

 If you find this repository useful, feel free to explore the notebooks and share your feedback.
