# Employee Attrition Prediction & HR Analytics

## Overview

Employee turnover can affect workforce stability, productivity, recruitment needs, and organizational knowledge. This project explores how **data science and machine learning can be used to analyze employee attrition and identify employees who may be at greater risk of leaving an organization**.

Using the **IBM HR Analytics Employee Attrition dataset**, I performed exploratory data analysis (EDA), data preprocessing, visualization, and predictive modeling to investigate employee turnover patterns.

### Business Questions

This project explores:

* Which employees are more likely to leave?
* What characteristics distinguish employees who stay from those who leave?
* How are factors such as **overtime, job satisfaction, compensation, job role, experience, and tenure** related to attrition?
* Can machine-learning models identify employees at greater risk of leaving?
* How can HR analytics support more informed employee-retention strategies?

---

## Dataset

**Source:** [IBM HR Analytics Employee Attrition & Performance — Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

The dataset contains:

* **1,470 employee records**
* **35 original variables**
* **1,233 employees who stayed**
* **237 employees who left**
* Approximately **16% employee attrition**

The target variable is **`Attrition`**, indicating whether an employee stayed or left the organization.

The dataset includes information related to:

* Demographics
* Job role and department
* Compensation
* Overtime
* Job satisfaction
* Environment satisfaction
* Work-life balance
* Job involvement
* Work experience
* Years at the company
* Years in the current role
* Years with the current manager
* Distance from home

Because substantially fewer employees left than stayed, employee attrition represents an **imbalanced classification problem**.

---

## Exploratory Data Analysis

Exploratory data analysis was used to examine differences between employees who stayed and employees who left.

The analysis investigates variables such as:

* Age
* Monthly income
* Daily rate
* Job role
* Job satisfaction
* Environment satisfaction
* Job involvement
* Overtime
* Stock option level
* Distance from home
* Total working years
* Years at the company
* Years in the current role
* Years with the current manager

Visualizations were used to explore distributions and relationships between these employee characteristics and attrition.

> **Note:** Relationships identified in this analysis represent associations within the dataset and should not be interpreted as causal relationships.

---

## Data Preprocessing

The data was prepared for machine learning through several preprocessing steps.

### Categorical Encoding

Categorical variables were transformed into numerical features using **one-hot encoding**.

Binary variables such as `Attrition` and `OverTime` were also converted into numerical representations.

### Feature Selection

Variables that did not provide useful predictive information were removed, including constant or employee-identification fields.

### Train-Test Split

The data was separated into training and testing sets so that model performance could be evaluated on unseen observations.

### Feature Scaling

Numerical features were scaled using **MinMaxScaler**.

The scaler was fitted on the training data and subsequently applied to the test data to prevent information from the test set from influencing model training.

---

# Predictive Modeling

Three different classification approaches were explored:

### 1. Logistic Regression

Logistic Regression was used as an interpretable baseline model.

Because employee attrition is the minority class, the model incorporated:

* **Balanced class weights**
* **GridSearchCV**
* **5-fold cross-validation**
* **F1-score-based model selection**

The final Logistic Regression model achieved approximately:

**78.8% test accuracy**

Rather than optimizing only overall accuracy, the model was developed with the class imbalance problem in mind so that employees who leave receive greater consideration during training.

---

### 2. Random Forest

A **Random Forest Classifier** was developed to capture nonlinear relationships and interactions among employee characteristics.

The model achieved approximately:

**86.4% test accuracy**

Random Forest produced the highest overall accuracy among the models evaluated.

However, because the majority of employees in the dataset stayed, overall accuracy alone is not sufficient for determining which model is most useful for identifying attrition risk.

---

### 3. Artificial Neural Network

A fully connected **Artificial Neural Network** was developed using TensorFlow/Keras.

The model used multiple Dense layers with ReLU activation and a sigmoid output layer for binary classification.

The neural network achieved approximately:

**85.1% test accuracy**

---

## Model Comparison

| Model                     | Test Accuracy |
| ------------------------- | ------------: |
| Logistic Regression       |     **78.8%** |
| Random Forest             |     **86.4%** |
| Artificial Neural Network |     **85.1%** |

Random Forest achieved the highest overall accuracy.

However, this project also demonstrates an important consideration when working with imbalanced classification problems:

> **The model with the highest accuracy is not necessarily the model that best addresses the business objective.**

Since the objective is to identify employees who may leave, model evaluation must consider the minority attrition class rather than relying solely on overall accuracy.

---

## HR & Business Value

Predictive analytics can help HR teams move from purely descriptive reporting toward more proactive workforce analysis.

An employee-attrition model could potentially support:

* Identification of employee groups that may require additional attention
* Employee engagement initiatives
* Career-development programs
* Work-life balance initiatives
* Compensation reviews
* Management support
* Workforce planning
* Targeted retention strategies

Model predictions should not be used to make automatic employment decisions. Instead, they can serve as an analytical tool to help HR professionals investigate workforce patterns and identify areas where additional support or organizational changes may be valuable.

---

## Project Workflow

```text
IBM HR Employee Data
        │
        ▼
Data Exploration & Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Categorical Encoding
        │
        ▼
Train/Test Split
        │
        ▼
Feature Scaling
        │
        ▼
Predictive Modeling
        │
        ├── Logistic Regression
        ├── Random Forest
        └── Neural Network
        │
        ▼
Model Evaluation
        │
        ▼
HR & Retention Insights
```

---

## Technologies Used

**Programming & Analysis**

* Python
* pandas
* NumPy

**Visualization**

* Matplotlib
* Seaborn

**Machine Learning**

* scikit-learn
* Logistic Regression
* Random Forest
* GridSearchCV
* MinMaxScaler
* One-Hot Encoding
* Cross-Validation

**Deep Learning**

* TensorFlow
* Keras
* Artificial Neural Networks

**Model Evaluation**

* Accuracy
* F1-based model selection
* Classification reports
* Confusion matrices

---

## Key Takeaways

This project demonstrates an end-to-end application of data science to an HR analytics problem, including:

* Exploratory data analysis
* Data cleaning and preprocessing
* Visualization
* Categorical feature encoding
* Feature scaling
* Handling class imbalance
* Machine-learning classification
* Hyperparameter tuning
* Cross-validation
* Neural-network modeling
* Model evaluation
* Translation of analytical results into an HR business context

A particularly important lesson from the project is that **accuracy alone can be misleading when the target variable is imbalanced**.

The goal is therefore not simply to build a model with the highest accuracy, but to develop an analytical approach that can help identify employees at risk of attrition and provide useful information for workforce-retention decisions.

---


## Data Source

IBM HR Analytics Employee Attrition & Performance Dataset
Kaggle — Pavan Subhasht

---

## Author

**Mona Meghdari Miardan**

Data Science | Machine Learning | Statistical Modeling | Python | R | SQL
