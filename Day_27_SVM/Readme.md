# Support Vector Machine (SVM)

This repository covers my Day 27 learning and practical implementation of **Support Vector Machines (SVM)**, including both classification (SVC) and regression (SVR).

## 📂 Folder Structure

```text
Day_27_SVM/
│
├── 01_SVC_Classification.ipynb
│
├── 02_SVR_Regression.ipynb
|
└── README.md
```

## 📚 Topics Covered

### 1. SVM Fundamentals
- Hyperplane and decision boundary
- Margin and support vectors
- Maximum margin principle
- Hard Margin vs Soft Margin
- Slack variables and Hinge Loss

### 2. SVM Mathematics
- Decision function and geometric margin
- Hard-margin and soft-margin optimization
- Primal vs Dual formulation
- Lagrange multipliers

### 3. Kernels and Hyperparameters
- Kernel Trick
- Linear, Polynomial, RBF and Sigmoid kernels
- C and Gamma parameters
- Degree and coef0
- Class weights and probability estimation
- Feature scaling

### 4. SVC Classification
- Wine dataset classification
- StandardScaler and Pipeline
- Confusion matrix and classification report
- Support vector analysis
- Multiclass classification (One-vs-One)
- Decision scores and probability estimation
- GridSearchCV

### 5. SVR Regression
- Epsilon-insensitive tube
- Diabetes dataset implementation
- MAE, MSE, RMSE and R²
- Hyperparameter tuning using GridSearchCV
- Baseline vs tuned model comparison

## 💻 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 📊 Practical Results

### SVC — Wine Dataset

| Metric | Result |
|---|---:|
| Baseline RBF test accuracy | 97.22% |
| Tuned Linear test accuracy | 97.22% |
| Best CV accuracy | 98.62% |
| RBF support vectors | 61 |
| Linear support vectors | 37 |

### SVR — Diabetes Dataset

| Metric | Baseline | Tuned |
|---|---:|---:|
| MAE | 56.03 | 43.34 |
| MSE | 4332.74 | 2935.91 |
| RMSE | 65.82 | 54.18 |
| R² | 0.1822 | 0.4459 |

**Best SVR configuration:**
- Kernel: Linear
- C: 1
- Epsilon: 1

## 🎯 Key Learning Outcomes

- Understood how SVM maximizes the margin between classes.
- Explored the role of support vectors in defining the decision boundary.
- Learned how kernels handle nonlinear classification.
- Understood the relationship between C, Gamma and regularization.
- Implemented SVC and SVR using Scikit-learn.
- Practiced feature scaling, pipelines and cross-validation.
- Improved regression performance through hyperparameter tuning.

---

**Day 27 of My AI/ML Learning Journey**

*Learning → Implementing → Evaluating → Improving*
