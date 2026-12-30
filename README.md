# Employee Attrition Prediction Using Ensemble Techniques

### Comparative Ensemble Learning for Employee Attrition Prediction | Team Analytics Avengers

![Python](https://img.shields.io/badge/Python-3-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-orange?logo=scikitlearn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

## Project Overview

Employee attrition is a significant challenge for organizations, resulting in recruitment costs, onboarding expenses, reduced productivity, and loss of experienced employees. This project focuses on predicting employee attrition using historical HR data and machine learning techniques.

The primary objective is to develop and evaluate ensemble-based classification models that can identify employees who are more likely to leave an organization. The project explores employee demographics, job-related attributes, compensation, work environment, and satisfaction levels to understand the factors associated with employee turnover.

## Project Notebooks

This repository contains two Jupyter notebooks, representing the initial project implementation and the subsequently revised implementation.

### 1. Employee_Attrition_Prediction_Using_Ensemble_Technique.ipynb

This notebook contains the **updated and comprehensive implementation of the project**, incorporating the required concepts and methodologies specified in the original problem statement.

It includes:

- Exploratory Data Analysis (EDA) and visualization.
- Data preprocessing and feature engineering.
- Handling categorical and numerical features.
- Implementation of Gradient Boosting Classifier.
- Implementation of Random Forest Classifier.
- Implementation of AdaBoost Classifier.
- Implementation of XGBoost Classifier.
- Comparative evaluation of all four ensemble models.
- Performance assessment using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.
- Feature importance analysis and interpretation.

This notebook was developed and updated by the team following the additional instructions and requirements provided by our professor to ensure that the implementation comprehensively addresses the problem statement.

### 2. Employee_Attrition_AdaBoost_Analytics_avengers.ipynb

This notebook contains the **initial project implementation used to prepare the team presentation**.

It represents the earlier approach adopted by our team, primarily focusing on the AdaBoost Classifier with SMOTE for handling class imbalance.

The notebook includes the analysis, implementation, visualizations, model evaluation, and results that formed the basis of our original project presentation.

**Note:** The original implementation and presentation were completed first. Subsequently, based on our professor's instructions, the team revised and extended the implementation in the new ensemble techniques notebook to fulfil all the requirements specified in the problem statement.

## Dataset

The project uses the IBM HR Analytics Employee Attrition dataset, containing employee demographic, professional, financial, and satisfaction-related information.

| Property | Value |
|---|---:|
| Employee records | 1,470 |
| Original features | 35 |
| Employees who stayed | 1,233 |
| Employees who left | 237 |
| Missing values | 0 |

**Target Variable:** `Attrition` — Yes (1) indicates that an employee left the organization, while No (0) indicates that the employee remained.

The dataset includes attributes related to employee demographics, job roles, compensation, job satisfaction, work-life balance, professional experience, and working conditions.

## Technology Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Boosting Framework | XGBoost |
| Development Environment | Jupyter Notebook / Google Colab |

## Ensemble Techniques

The updated implementation explores four ensemble learning algorithms:

- **Gradient Boosting:** Sequentially builds decision trees to minimize prediction errors.
- **Random Forest:** Combines predictions from multiple decision trees using ensemble learning.
- **AdaBoost:** Improves classification performance by assigning greater importance to previously misclassified observations.
- **XGBoost:** Uses an optimized gradient boosting framework with regularization and efficient tree construction.

## Model Evaluation

The models are evaluated using the following classification metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Since employee attrition is an imbalanced classification problem, particular attention is given to Recall and F1-Score to assess the models' ability to identify employees who actually leave the organization.

## Project Objectives

- Analyze employee data to identify patterns associated with attrition.
- Develop supervised binary classification models.
- Implement and compare multiple ensemble learning techniques.
- Evaluate model performance using appropriate classification metrics.
- Understand the important factors associated with employee turnover.
- Explore how predictive analytics can support employee retention strategies.

## Repository Structure

```text
Employee-Attrition-Prediction-Using-AdaBoost/
│
├── README.md
├── employee_attrition.csv
│
├── Employee_Attrition_Prediction_Using_Ensemble_Technique.ipynb
│
├── Employee_Attrition_AdaBoost_Analytics_avengers.ipynb
│
└── presentation.pdf
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Adrija-verse/Employee-Attrition-Prediction-Using-AdaBoost.git
```

### 2. Navigate to the project directory

```bash
cd Employee-Attrition-Prediction-Using-AdaBoost
```

### 3. Install the required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost imbalanced-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the required notebook

Open `Employee_Attrition_Prediction_Using_Ensemble_Technique.ipynb` for the updated implementation covering all the ensemble techniques specified in the problem statement.

The earlier `Employee_Attrition_AdaBoost_Analytics_avengers.ipynb` is retained for reference to the implementation used during the original project presentation.

## Conclusion

This project explores the application of ensemble learning techniques to employee attrition prediction through data analysis, preprocessing, model development, and comparative performance evaluation.

By maintaining both the original presentation-based implementation and the subsequently revised comprehensive implementation, the repository documents the evolution of the project and the improvements made in accordance with the problem statement and our professor's instructions.

The overall objective is to demonstrate how machine learning and predictive analytics can help organizations better understand employee attrition patterns and develop informed employee retention strategies.

## Contributors

**Team Analytics Avengers — The Manhattan Project**

- Adrija Sil
- Parthivjit Basak
- Ritav Paul
- Rohan Kumar