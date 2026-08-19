# HR Analytics: Employee Attrition Prediction

## Project Overview

Employee attrition is an important challenge for organizations because workforce turnover can affect productivity, organizational knowledge, recruitment costs, and team stability.

This project explores employee data to identify factors associated with attrition and develops machine-learning models to predict whether an employee is likely to leave the organization.

The analysis combines **exploratory data analysis, data preprocessing, statistical interpretation, machine learning, and deep learning** to examine employee attrition from both analytical and predictive perspectives.

---

## Business Objective

The primary objective of this project is to better understand employee attrition and develop predictive models that can help identify employees who may be at risk of leaving.

The analysis investigates questions such as:

* How does employee age relate to attrition?
* Is monthly income associated with an employee's likelihood of leaving?
* Does job satisfaction influence attrition?
* How does work-life balance relate to employee retention?
* Are stock options associated with lower attrition?
* Does the number of years spent at the company or in the current role influence attrition?
* Can employee characteristics be used to predict future attrition?

Understanding these relationships can help HR teams identify workforce patterns and support data-informed employee retention strategies.

---

## Dataset

The project uses the **IBM HR Analytics Employee Attrition dataset**, containing information about **1,470 employees across 35 variables**.

The variables include employee demographics, compensation, job characteristics, satisfaction measures, work experience, and organizational history.

The target variable is:

* **Attrition = 0:** Employee stayed
* **Attrition = 1:** Employee left

The target distribution is:

* **1,233 employees remained**
* **237 employees left**

Approximately **16% of employees experienced attrition**, making this an imbalanced classification problem.

---

## Exploratory Data Analysis

Exploratory data analysis was performed to understand employee characteristics and investigate patterns associated with attrition.

The analysis examined relationships between attrition and variables including:

* Age
* Monthly income
* Department
* Environment satisfaction
* Job satisfaction
* Stock option level
* Work-life balance
* Years at company
* Years in current role
* Years with current manager
* Total working years
* Number of companies worked

Several patterns emerged from the analysis.

Employees with **lower monthly income** showed higher levels of attrition, while attrition generally decreased as income increased.

Employee satisfaction also appeared to be associated with retention. Higher levels of **job satisfaction and environment satisfaction** were generally associated with lower attrition.

Career stage and organizational experience were also important. Employees earlier in their careers and employees with shorter tenure in their current roles showed greater tendencies toward attrition.

These patterns provide useful context for understanding the factors that may contribute to employee turnover.

---

## Data Preprocessing

The dataset contains both numerical and categorical variables, requiring several preprocessing steps before model development.

The preprocessing workflow included:

1. Inspecting the dataset structure, variable types, and missing values
2. Separating the target variable from the predictor variables
3. Encoding categorical variables
4. Combining categorical and numerical predictors
5. Splitting the dataset into training and testing sets
6. Scaling numerical model inputs using **MinMaxScaler**
7. Fitting the scaler on the training data and applying the learned transformation to the test data

Separating the training and testing data before fitting the scaler ensures that information from the test set is not introduced during model training.

---

## Predictive Modeling

Multiple classification approaches were explored to compare their ability to predict employee attrition.

### Logistic Regression

Logistic Regression was used as an interpretable baseline classification model.

The model estimates the probability of employee attrition based on the available employee characteristics and provides a useful benchmark against which more complex models can be compared.

Regularization and model parameters were explored to improve predictive performance.

### Random Forest

A Random Forest classifier was implemented to capture more complex and potentially nonlinear relationships between employee characteristics and attrition.

Unlike Logistic Regression, Random Forest can naturally model interactions between variables and nonlinear decision boundaries.

### Deep Neural Network

A neural-network classifier was also developed using TensorFlow/Keras.

The network consisted of multiple fully connected hidden layers with ReLU activation functions and a sigmoid output layer for binary classification.

The model was trained using:

* **Adam optimizer**
* **Binary cross-entropy loss**
* **ReLU hidden-layer activation**
* **Sigmoid output activation**

This provided an opportunity to compare traditional machine-learning approaches with a deep-learning model on the same employee attrition problem.

---

## Model Evaluation

The models were evaluated on unseen test data using several classification measures, including:

* Accuracy
* Confusion matrices
* Classification reports

Because employee attrition represents a minority of the observations, overall accuracy alone does not provide a complete assessment of predictive performance.

A model can achieve high overall accuracy by correctly classifying the much larger non-attrition group while being less effective at identifying employees who leave.

For this reason, model evaluation considers the performance of the classifiers across both employee groups alongside their overall predictive accuracy.

This allows the models to be assessed not only by their aggregate predictive performance, but also by how well their predictions align with the practical objective of employee attrition analysis.

---

## Model Comparison

The different modeling approaches demonstrate the trade-offs involved in predicting employee attrition.

Logistic Regression provides a strong and interpretable baseline, while Random Forest allows more complex relationships and interactions between employee characteristics to be captured. The neural-network model provides an additional comparison using a more flexible nonlinear modeling approach.

Rather than selecting a model solely because it produces the highest accuracy, the models can be compared based on their overall predictive behavior and their usefulness for the underlying HR objective.

This comparison highlights an important principle in applied machine learning:

> **Model selection should reflect the business problem being solved, not simply the highest individual performance metric.**

---

## Business Value

Predictive attrition analysis can support HR decision-making by helping organizations better understand workforce turnover patterns.

A model that identifies employees with characteristics associated with attrition could help HR teams investigate potential retention issues and support initiatives related to:

* Employee engagement
* Compensation
* Career development
* Job satisfaction
* Work-life balance
* Management relationships
* Employee retention

The predictions should not be interpreted as deterministic judgments about individual employees. Instead, predictive modeling can serve as an analytical tool to identify patterns and support broader HR decision-making.

---

## Project Workflow

```text
Data Collection
      ↓
Data Inspection
      ↓
Exploratory Data Analysis
      ↓
Categorical Encoding
      ↓
Train/Test Split
      ↓
Feature Scaling
      ↓
Model Development
      ↓
Logistic Regression
Random Forest
Neural Network
      ↓
Model Evaluation
      ↓
Business Interpretation
```

---

## Technologies Used

**Programming**

* Python

**Data Manipulation**

* pandas
* NumPy

**Machine Learning**

* scikit-learn
* Logistic Regression
* Random Forest
* Grid Search / Cross-Validation

**Deep Learning**

* TensorFlow
* Keras

**Data Visualization**

* Matplotlib
* Seaborn

**Development Environment**

* Jupyter Notebook

---

## Key Takeaways

This project demonstrates an end-to-end approach to an applied classification problem, from exploratory analysis and preprocessing through model development and evaluation.

Key lessons from the analysis include:

* Employee attrition is associated with several demographic, compensation, satisfaction, and career-related factors.
* Class imbalance should be considered when evaluating employee attrition models.
* Proper separation of training and testing data is important for preventing data leakage during preprocessing.
* Different classification algorithms provide different trade-offs between interpretability and predictive flexibility.
* Model performance should be interpreted in the context of the underlying business objective rather than relying on a single metric.
* Predictive analytics can complement exploratory HR analysis by identifying patterns that may help organizations better understand employee turnover.

---

## Future Improvements

Potential extensions of this project include:

* Additional feature engineering
* Further hyperparameter optimization
* Cross-validation-based model comparison
* Feature importance and model interpretability analysis
* Additional ensemble-learning methods
* Probability-based employee risk analysis
* Evaluation on additional employee datasets to assess model generalizability

---

## Data Source

**IBM HR Analytics Employee Attrition & Performance Dataset**

The dataset contains anonymized employee information designed for exploring employee attrition and workforce analytics.

---

## Author

**Mona Meghdari Miardan**

Data Science | Machine Learning | Statistical Modeling | Python | R | SQL
