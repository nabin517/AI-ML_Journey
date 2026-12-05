K-Nearest Neighbors (KNN) — Machine Learning
Overview
This repository demonstrates the K-Nearest Neighbors (KNN) algorithm, a supervised machine learning algorithm used for classification and regression.
I implemented KNN from scratch using NumPy and then used Scikit-learn to build, evaluate, and tune a KNN classification model.
Concepts Covered
	•	KNN algorithm and how it works
	•	Classification vs. regression
	•	Euclidean, Manhattan, and Minkowski distance
	•	Choosing the value of K
	•	Bias-variance tradeoff
	•	Majority voting
	•	Distance-weighted voting
	•	Feature scaling with StandardScaler
	•	Curse of dimensionality
	•	Hyperparameter tuning with GridSearchCV
	•	Preventing data leakage using Pipeline
Implementation
1. KNN from Scratch
Implemented using NumPy:
	•	Calculated distances between training samples and a new sample.
	•	Identified the K nearest neighbors using np.argsort().
	•	Predicted the class using majority voting.
	•	Implemented distance-weighted voting.
2. KNN Using Scikit-learn
Implemented a KNN classifier using:
	•	train_test_split
	•	StandardScaler
	•	KNeighborsClassifier
	•	accuracy_score
	•	confusion_matrix
	•	classification_report
3. Hyperparameter Tuning
Used Pipeline and GridSearchCV to search for suitable KNN parameters.
Parameters explored:
	•	n_neighbors
	•	weights
	•	metric
	•	p
The Pipeline ensures scaling is performed correctly within cross-validation, helping prevent data leakage.
Project Structure
Day_24_KNearestNeighbor/
│
├── 01_KNN_From_Scratch.ipynb
├── 02_KNN_Using_Scikit_Learn.ipynb
├── README.md
└── requirements.txt
Technologies Used
	•	Python
	•	NumPy
	•	Scikit-learn
	•	Jupyter Notebook
Key Learning
This project helped me understand how distance-based machine learning algorithms work internally, why feature scaling is important, and how to tune and evaluate a model using Scikit-learn.
Note on Evaluation
The initial Scikit-learn experiment used a very small illustrative dataset. Its 100% test accuracy is not evidence of strong generalization. Larger-dataset validation is a planned improvement.
Learning Journey
This project is part of my ongoing Machine Learning learning journey, focused on understanding algorithms from fundamentals to practical implementation.
