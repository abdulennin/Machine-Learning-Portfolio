
# Heart Disease Prediction Using Machine Learning

Author: Abdul Ennin

Course: Data Mining and Machine Learning, Marquette University

## Overview

This project explores the application of machine learning algorithms to predict heart disease status based on clinical characteristics. The dataset contains 303 observations and 13 input features, with 302 observations remaining after data cleaning.

The project examines how data preprocessing, feature engineering, feature selection, and class balancing influence model performance.

## Methodology

- Data cleaning and exploratory data analysis
- Missing value imputation and feature standardization
- One-hot encoding and feature selection
- Logistic Regression, Gaussian Naive Bayes, and XGBoost
- Five-fold stratified cross-validation
- Random oversampling
- Permutation feature importance

## Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 80.3% | 0.784 | 0.879 | 0.829 | 0.902 |
| Gaussian Naive Bayes | 75.4% | 0.737 | 0.848 | 0.789 | 0.814 |
| XGBoost | 78.7% | 0.778 | 0.848 | 0.812 | 0.853 |

### Performance After Random Oversampling

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 86.9% | 0.915 |
| Gaussian Naive Bayes | 75.4% | 0.808 |
| XGBoost | 78.7% | 0.855 |

## Key Findings

- Logistic Regression outperformed the other models, achieving a mean cross-validation accuracy of 83.0%.
- Random oversampling improved Logistic Regression's observed test accuracy from 80.3% to 86.9%.
- Feature selection and class balancing affected models differently.
- Permutation feature importance helped identify influential variables in the prediction process.

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- XGBoost
- Matplotlib and Seaborn
- Jupyter Notebook

## Run the Project

1. Install the required packages using `python -m pip install -r requirements.txt`.
2. Place the authorized `heart.csv` dataset in the project folder.
3. Start JupyterLab using `jupyter lab`.
4. Open `heart_disease_prediction.ipynb` and run all cells.

## Data Source

Heart disease dataset provided through the Data Mining and Machine Learning course. Original source and redistribution permissions have not been verified.

## Limitations

The relatively small dataset and repeated evaluation on the same test set limit the generalizability of the results. This project is intended for educational and research purposes, not clinical diagnosis.
