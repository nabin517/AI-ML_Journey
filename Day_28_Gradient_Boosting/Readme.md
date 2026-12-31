# Gradient Boosting Classifier — Wine Classification

## Project Overview

This project implements a **Gradient Boosting Classifier** using Scikit-learn to classify wine samples into three different classes.

Gradient Boosting is an ensemble learning algorithm that builds decision trees sequentially. Each new tree attempts to correct the errors made by the existing ensemble by fitting the negative gradients of a selected loss function.

The project explores model training, evaluation, feature importance, and hyperparameter optimization using GridSearchCV.

## Dataset

- **Dataset:** Scikit-learn Wine Dataset
- **Total samples:** 178
- **Features:** 13 numerical features
- **Target classes:** 3
- **Missing values:** 0
- **Duplicate records:** 0

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Load and explore the Wine dataset.
2. Perform exploratory data analysis (EDA).
3. Check missing values and duplicate records.
4. Analyze feature correlations.
5. Split data into training and testing sets using stratification.
6. Train a baseline Gradient Boosting Classifier.
7. Evaluate model performance.
8. Analyze feature importance.
9. Perform hyperparameter tuning using GridSearchCV.
10. Evaluate and compare the tuned model with the baseline.

## Baseline Model

Initial hyperparameters:

- `n_estimators=100`
- `learning_rate=0.1`
- `max_depth=3`
- `random_state=42`

Results:

- Training Accuracy: 100%
- Testing Accuracy: 94.44%

## Hyperparameter Tuning

GridSearchCV was used with 5-fold cross-validation.

Parameter search space:

- `n_estimators`: [50, 100, 150, 200]
- `learning_rate`: [0.01, 0.05, 0.1, 0.2]
- `max_depth`: [1, 2, 3]

**Best Parameters:**

```python
{
    'learning_rate': 0.05,
    'max_depth': 1,
    'n_estimators': 150
}
```

Best cross-validation accuracy: **98.62%**

## Tuned Model Performance

- Training Accuracy: 100%
- Testing Accuracy: 100%
- Correct predictions: 36 out of 36

### Confusion Matrix

```text
[[12  0  0]
 [ 0 14  0]
 [ 0  0 10]]
```

Precision, recall, and F1-score were 1.00 for all three classes on the test split.

## Model Comparison

| Model | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| Baseline Gradient Boosting | 100% | 94.44% |
| Tuned Gradient Boosting | 100% | 100% |

## Key Learnings

- Understood sequential ensemble learning.
- Learned how Gradient Boosting uses negative gradients to improve predictions.
- Explored the impact of learning rate, number of estimators, and tree depth.
- Compared baseline and tuned model performance.
- Used GridSearchCV for hyperparameter optimization.
- Analyzed feature importance.

## Conclusion

The tuned Gradient Boosting Classifier achieved 100% accuracy on the held-out test split, improving upon the baseline model's 94.44% accuracy.

Although the result is promising, the test set contains only 36 samples. Additional validation on independent data would be useful to assess generalization.

## Repository Structure
```text
Day_28_Gradient_Boosting/
│
├── README.md
│
├── notebooks/
│   └── Gradient_Boosting_Wine_Classification.ipynb
│
├── images/
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│
└── requirements.txt
```

## Author

AI/ML Learning Journey — Day 28
