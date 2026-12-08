🌳 Decision Tree Classification
A hands-on implementation of Decision Tree Classification, starting from scratch with NumPy and progressing to Scikit-Learn, model evaluation, and hyperparameter tuning.
📁 Project Structure
02_Decision_Tree/
│
├── 01_Decision_Tree_From_Scratch.ipynb
├── 02_Decision_Tree_Using_Scikit_Learn.ipynb
├── README.md
└── requirements.txt
🧠 Topics Covered
	•	Gini Impurity and Entropy
	•	Information Gain and Weighted Gini
	•	Best Split Selection
	•	Decision Tree from Scratch using NumPy
	•	Decision Tree Classification using Scikit-Learn
	•	Confusion Matrix and Classification Report
	•	Tree Visualization and Feature Importance
	•	Overfitting, Pruning, and Hyperparameters
	•	GridSearchCV and 5-Fold Cross-Validation
📊 Dataset
Wine Classification Dataset — Scikit-Learn
	•	178 samples
	•	13 numerical features
	•	3 target classes
	•	Multiclass classification problem
⚙️ Model & Hyperparameter Tuning
Used DecisionTreeClassifier and optimized the following parameters with GridSearchCV:
	•	criterion
	•	max_depth
	•	min_samples_split
	•	min_samples_leaf
Best Parameters:
{
    'criterion': 'gini',
    'max_depth': 3,
    'min_samples_leaf': 2,
    'min_samples_split': 2
}
📈 Results
Metric
Original Model
Tuned Model
Test Accuracy
94.44%
100%
Tree Depth
4
3
Number of Leaves
8
7
Note: Results are based on one train-test split with 36 test samples.
🛠️ Technologies Used
	•	Python
	•	NumPy
	•	Pandas
	•	Matplotlib & Seaborn
	•	Scikit-Learn
	•	Jupyter Notebook
🚀 Run Locally
pip install -r requirements.txt
jupyter notebook
🎯 Key Takeaway
Learned how Decision Trees work internally, implemented split selection from scratch, built a classification model, and improved its performance through hyperparameter tuning.

Part of my AI/ML Job Readiness Journey.
