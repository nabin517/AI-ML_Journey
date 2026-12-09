# 🌳 Random Forest Classification

A hands-on implementation of Random Forest Classification, covering ensemble learning, bagging, bootstrap sampling, Out-of-Bag (OOB) evaluation, feature importance, and hyperparameter optimization using Scikit-Learn.

## 📚 Topics Covered

- Ensemble Learning: Bagging, Boosting and Stacking
- Bootstrap Sampling and Bagging
- Random Forest Architecture
- Decision Tree vs Random Forest
- Random Feature Selection
- Majority Voting
- Out-of-Bag (OOB) Evaluation
- Random Forest Hyperparameters
- Feature Importance (MDI)
- Permutation Feature Importance
- GridSearchCV
- RandomizedSearchCV
- Model Evaluation and Overfitting Analysis

## 📁 Project Structure

```text
03_Random_Forest/
│
├── 01_Random_Forest_Theory.ipynb
├── 02_Random_Forest_Implementation.ipynb
├── 03_Hyperparameter_Tuning.ipynb
├── README.md
└── requirements.txt
```

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

## 📊 Dataset

Used the built-in Wine dataset from Scikit-Learn.

- Samples: 178
- Features: 13
- Classes: 3

## 🚀 Implementation

Implemented and evaluated Random Forest using:

- `RandomForestClassifier`
- Training and testing predictions
- Accuracy, confusion matrix and classification report
- Feature importance analysis
- OOB score evaluation
- GridSearchCV
- RandomizedSearchCV
- Permutation importance

## 📈 Results

| Evaluation | Result |
|---|---:|
| Training Accuracy | 100% |
| OOB Score | 97.89% |
| Test Accuracy | 100% |
| GridSearchCV Best CV Score | 98.62% |
| RandomizedSearchCV Best CV Score | 98.62% |

*Results are specific to the experiment and train-test split used. They do not guarantee the same performance on unseen datasets.*

## 🎯 Key Learnings

- Understood how Random Forest combines multiple Decision Trees.
- Learned how bootstrap sampling and random feature selection create tree diversity.
- Understood OOB evaluation and its role in model validation.
- Compared impurity-based and permutation feature importance.
- Practiced efficient hyperparameter optimization.

## 👨‍💻 Author

Continuously learning and building practical Machine Learning projects as part of my AI/ML job-readiness journey.
