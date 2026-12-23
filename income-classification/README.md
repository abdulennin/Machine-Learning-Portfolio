
# Income Classification Using Decision Trees

Author: Abdul Ennin

Course: Data Mining and Machine Learning, Marquette University

## Overview

This project applies supervised machine learning to classify whether an individual's annual income is above $50,000 based on demographic, educational, and employment characteristics.

The project compares two decision tree splitting criteria, Gini Impurity and Entropy, to evaluate their performance on the same classification problem.

## Dataset

The modified Adult Income dataset initially contained 10,000 observations. After identifying and removing records with missing values, 9,223 observations remained.

The predictor variables include:

- Age
- Education
- Employment classification
- Marital status
- Race
- Sex
- Weekly working hours

## Methodology

- Exploratory data analysis
- Missing value identification and removal
- Numerical data conversion
- One-hot encoding of categorical variables
- 80/20 training and testing split
- Decision tree classification
- Model performance comparison

## Results

| Model | Splitting Criterion | Test Accuracy |
|---|---|---:|
| Decision Tree | Gini Impurity | 76.15% |
| Decision Tree | Entropy | 76.21% |

## Key Findings

- Entropy achieved a slightly higher classification accuracy than Gini Impurity.
- Both splitting criteria produced comparable results, with a difference of 0.06 percentage points.
- Data preprocessing transformed categorical and incomplete data into a format suitable for machine learning.
- The results demonstrate the importance of comparing alternative model configurations.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Run the Project

1. Install the required packages using `python -m pip install -r requirements.txt`.
2. Place an authorized copy of `adult-modified (1).csv` in the project folder.
3. Start JupyterLab using `jupyter lab`.
4. Open `income-classification.ipynb` and run all cells.

## Data Source

Modified Adult Income dataset provided through the Data Mining and Machine Learning course at Marquette University.

## Limitations and Ethical Considerations

Accuracy alone may not adequately represent model performance when income classes are imbalanced. Further evaluation using precision, recall, F1-score, and a majority-class baseline would strengthen the analysis.

Demographic variables such as race and sex may introduce or reinforce historical socioeconomic biases. Further fairness evaluation is necessary before considering any practical application. This project is intended for educational purposes.
