# Titanic Survival Prediction using Logistic Regression

## Project Overview

This project implements a **Logistic Regression** model to predict whether a passenger survived the Titanic disaster. The project follows the complete Machine Learning workflow, including data exploration, preprocessing, model training, evaluation, and hyperparameter tuning.

The objective is to classify passengers into one of two categories:

- **0** – Did Not Survive
- **1** – Survived

The project was developed as part of a Machine Learning assignment to demonstrate the implementation of a binary classification model using Scikit-learn.

---

## Dataset
- **Link:** [https://www.kaggle.com/datasets/heptapod/titanic](https://www.kaggle.com/datasets/heptapod/titanic)
- **Dataset:** Titanic Survival Dataset
- **Source:** Kaggle
- **Records:** 1,309
- **Features Used:** 8
- **Target Variable:** Survived

### Features

- Age
- Fare
- Sex
- SibSp
- Parch
- Pclass
- Embarked
- Passengerid (removed before training)

Target:

- **Survived**
  - 0 → Did Not Survive
  - 1 → Survived

---

## Project Workflow

1. Import Libraries
2. Load Dataset
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
   - Handle Missing Values
   - Remove Unnecessary Columns
   - Feature Scaling
5. Train-Test Split
6. Logistic Regression Model
7. Model Evaluation
8. Hyperparameter Tuning using GridSearchCV
9. Business Insights

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Machine Learning Algorithm

- Logistic Regression

---

## Data Preprocessing

The following preprocessing steps were performed:

- Removed constant-value columns (`zero`, `zero.1`, ..., `zero.18`)
- Filled missing values in the **Embarked** column using the mode
- Removed **Passengerid**
- Standardized numerical features using **StandardScaler**
- Split data into **80% training** and **20% testing**

---

## Model Evaluation

The model achieved the following performance on the test dataset:

| Metric | Score |
|---------|------:|
| Accuracy | 76.72% |
| Precision | 64.29% |
| Recall | 36.99% |
| F1-Score | 46.96% |

Confusion Matrix:

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 174 | 15 |
| Actual 1 | 46 | 27 |

---

## Hyperparameter Tuning

GridSearchCV was used to optimize the Logistic Regression model.

**Best Parameters**

- C = 0.1
- Solver = liblinear
- Max Iterations = 100

The tuned model produced performance similar to the default model.

---

## Key Insights

- Gender (Sex) was the strongest predictor of survival.
- Passenger Class (Pclass) significantly influenced survival.
- Age had a moderate impact on survival.
- Logistic Regression provided good baseline performance with approximately **77% accuracy**.

---

## Project Structure

```
Titanic_Logistic_Regression/
│
├── Titanic_Logistic_Regression.ipynb
├── README.md
├── requirements.txt
└── dataset/
    └── Titanic.csv
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/AbuObaida01/titanic-logistic-regression.git
```

Move into the project directory:

```bash
cd titanic-logistic-regression
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook:

```bash
jupyter notebook
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## Future Improvements

- Apply advanced classification algorithms such as Random Forest and XGBoost.
- Perform feature engineering to improve prediction accuracy.
- Address class imbalance using resampling techniques.
- Compare multiple machine learning models.

---

## Author

**Name:** Abu Obaida

**Course:** B.Tech Computer Science Engineering

**Project:** Titanic Survival Prediction using Logistic Regression

**Year:** 2026

---