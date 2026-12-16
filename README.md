# Machine Learning Lab Examination 2026

## Overview

This repository contains Python implementations of three Machine Learning Lab examination questions. Each question demonstrates different machine learning techniques, including regression, classification, model evaluation, data preprocessing, and visualization.

The programs use Python and popular machine learning libraries to train models, evaluate their performance, and visualize the results.

---

## Questions Implemented

### Question 1: Advertising Dataset – Multiple OLS vs TV-Only OLS Regression

**Objective:** Implement Ordinary Least Squares (OLS) regression using the Advertising dataset and compare multiple linear regression with TV-only linear regression.

**Techniques Used:**
- Data loading and preprocessing
- Exploratory Data Analysis (EDA)
- Simple Linear Regression
- Multiple Linear Regression
- Ordinary Least Squares (OLS)
- Train-test splitting
- Model evaluation and comparison

**Libraries Used:**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

**Expected Outputs:**
- Dataset overview and statistical summary
- Regression model results
- Regression coefficients and model summary
- Actual vs predicted values
- Model performance comparison
- Graphical visualizations

---

### Question 2: Glass Dataset – Binary Classification

**Objective:** Build and compare machine learning classification models using the Glass dataset.

The target variable is converted into a binary classification problem:

- **Class 1:** Glass Type 1 or Type 2
- **Class 0:** All other glass types

**Algorithms Implemented:**
1. Gaussian Naive Bayes
2. Logistic Regression

**Techniques Used:**
- Data cleaning and preprocessing
- Duplicate and missing-value handling
- Feature engineering
- Exploratory Data Analysis (EDA)
- Outlier detection using IQR
- Stratified train-test splitting
- Feature scaling and imputation
- Stratified cross-validation
- Hyperparameter tuning using GridSearchCV
- ROC-AUC-based model evaluation

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

**Expected Outputs:**
- Dataset analysis and visualizations
- Missing-value and outlier analysis
- Model performance comparison
- Classification reports
- Confusion matrices
- ROC curves
- Final model comparison

---

### Question 3: Students Performance Dataset – Classification

**Objective:** Predict whether a student's Mathematics score is greater than or equal to 70 using demographic information and Reading and Writing scores.

**Target Variable:**

- **Class 1:** Mathematics Score >= 70
- **Class 0:** Mathematics Score < 70

**Algorithms Implemented:**
1. Entropy Decision Tree – Before Pruning
2. Entropy Decision Tree – After Pruning
3. Gaussian Naive Bayes

**Techniques Used:**
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Numerical and categorical feature handling
- Missing-value imputation
- One-Hot Encoding
- Feature scaling
- Stratified 80:20 train-test split
- 5-Fold Cross-Validation (adaptive if class counts require fewer folds)
- Decision Tree pruning using `ccp_alpha`
- Hyperparameter tuning using GridSearchCV
- Model performance comparison
- Lunch-group error analysis

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Cross-validation performance

**Expected Outputs:**
- Dataset overview and visualizations
- Decision Tree visualizations
- Before-pruning and after-pruning comparison
- Classification reports
- Confusion matrices
- ROC curves
- Model performance comparison
- Lunch-group error analysis
- CSV files containing evaluation results

---

## Technologies and Libraries

The following Python libraries are used across the three questions:

| Library | Purpose |
|---|---|
| NumPy | Numerical computations |
| Pandas | Dataset loading and manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Scikit-learn | Machine learning algorithms and evaluation |
| Statsmodels | OLS regression analysis |

---

## Installation

### Step 1: Install Python

Install Python 3.10 or a compatible version.

### Step 2: Clone the Repository

```bash
git clone <repository-url>
```

### Step 3: Navigate to the Project Folder

```bash
cd <project-folder>
```

### Step 4: Install Required Libraries

```bash
pip install -r requirements.txt
```

If you do not have a `requirements.txt` yet, create one with the following contents:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
statsmodels
```

---

## Dataset Requirements

The following datasets are used:

| Question | Dataset |
|---|---|
| Question 1 | Advertising Dataset (`Advertising.csv`) |
| Question 2 | Glass Dataset (`glass.csv`) |
| Question 3 | Students Performance Dataset (`StudentsPerformance.csv`) |

Make sure the dataset files are uploaded or placed in the appropriate working directory before executing the programs.

---

## How to Run

The programs can be executed using:

- Google Colab
- Jupyter Notebook
- Python IDE (such as VS Code or PyCharm)

### Google Colab

1. Open Google Colab.
2. Upload the required Python program.
3. Upload the corresponding dataset when prompted.
4. Run the notebook cells sequentially.
5. View the printed results and generated graphs.
6. Download the generated CSV outputs where applicable.

### Local Machine

```bash
python Question1_Advertising_OLS/Question1.py
python Question2_Glass_Classification/Question2.py
python Question3_Students_Performance/Question3.py
```

---

## Machine Learning Concepts Covered

This repository demonstrates:

- Supervised Learning
- Regression
- Binary Classification
- Data Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Feature Scaling
- Missing-Value Imputation
- Cross-Validation
- Hyperparameter Optimization
- Decision Tree Pruning
- Model Evaluation
- Confusion Matrix
- ROC Curve and ROC-AUC
- Performance Comparison

---

## Repository Structure

```text
Machine-Learning-Lab/
│
├── Question1_Advertising_OLS/
│   └── Question1.py
│
├── Question2_Glass_Classification/
│   └── Question2.py
│
├── Question3_Students_Performance/
│   └── Question3.py
│
├── datasets/
│   ├── Advertising.csv
│   ├── glass.csv
│   └── StudentsPerformance.csv
│
├── requirements.txt
│
└── README.md
```

*Note: The folder and program names above are suggested. Adjust them to match the actual files in your repository.*

---

## Conclusion

This project demonstrates the practical implementation of different machine learning algorithms on three real-world datasets.

Question 1 focuses on regression using OLS. Question 2 focuses on binary classification using Gaussian Naive Bayes and Logistic Regression. Question 3 compares Decision Tree models before and after pruning with Gaussian Naive Bayes.

The implementations also demonstrate data preprocessing, model evaluation, cross-validation, hyperparameter tuning, and graphical representation of results.

---

## Author

**Machine Learning Lab Examination – 2026**

**Purpose:** Academic coursework and practical implementation of Machine Learning algorithms.
