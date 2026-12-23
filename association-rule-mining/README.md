
# Association Rule Mining — Titanic Dataset

Author: Abdul Ennin

Course: Data Mining and Machine Learning, Marquette University

## Overview

This project applies association rule mining to identify relationships between passenger characteristics, ticket fares, passenger class, and survival outcomes using the Titanic dataset.

The dataset contains 887 passenger records. The Apriori algorithm was implemented to discover frequent patterns and evaluate meaningful relationships using support, confidence, and lift.

## Methodology

- Exploratory data analysis and data preprocessing
- Discretization of age and fare into categories
- One-hot encoding of categorical variables
- Frequent itemset discovery using the Apriori algorithm
- Association rule generation
- Evaluation and ranking using support, confidence, and lift

## Experimental Settings

Three combinations of minimum support and confidence thresholds were evaluated.

| Experiment | Minimum Support | Minimum Confidence | Rules Generated |
|---|---:|---:|---:|
| 1 | 50% | 60% | 18 |
| 2 | 30% | 70% | 312 |
| 3 | 10% | 80% | 501 |


## Results

### Top 5 Association Rules by Confidence

The following rules were identified using a minimum support of 30% and a minimum confidence of 70%.

| Antecedent (IF) | Consequent (THEN) | Support | Confidence | Lift |
|---|---|---:|---:|---:|
| Male, Low Fare, No Siblings/Spouses, Did Not Survive | No Parents/Children | 31.57% | 99.29% | 1.307 |
| Adult, Male, Low Fare, No Siblings/Spouses | No Parents/Children | 31.34% | 99.29% | 1.307 |
| Male, Low Fare, No Siblings/Spouses | No Parents/Children | 35.29% | 98.74% | 1.299 |
| Adult, Male, Low Fare | No Parents/Children | 32.92% | 98.65% | 1.298 |
| Adult, Low Fare, No Siblings/Spouses, Did Not Survive | No Parents/Children | 30.44% | 98.54% | 1.297 |

These results demonstrate a consistent association between the identified passenger groups and traveling without parents or children aboard.

### Top 5 Association Rules by Lift

| Antecedent (IF) | Consequent (THEN) | Support | Confidence | Lift |
|---|---|---:|---:|---:|
| Survived, High Fare | First Class | 11.50% | 93.58% | 3.84 |
| Adult, High Fare | First Class | 13.42% | 88.81% | 3.65 |
| High Fare, No Parents/Children | First Class | 10.15% | 88.24% | 3.62 |
| High Fare | First Class | 15.67% | 86.88% | 3.57 |
| First Class, Female | Survived | 10.26% | 96.81% | 2.51 |

## Key Findings

- Passengers who survived and paid a high fare were 3.84 times as likely to have traveled in first class as passengers overall.
- Approximately 96.81% of female first-class passengers survived, corresponding to a lift of 2.51.
- Rules with the highest confidence did not necessarily have the highest lift.
- Evaluating support, confidence, and lift together provides a more comprehensive understanding of relationships within the dataset.
- Association rules reveal patterns and relationships but do not establish causation.

## Business Applications

The techniques demonstrated in this project can be applied to market basket analysis, customer behavior analysis, product recommendations, cross-selling strategies, and identifying meaningful relationships within business datasets.


## Business Applications

Association rule mining can be applied to market basket analysis, customer behavior analysis, product recommendations, customer segmentation, and the discovery of relationships within business data.

## Technologies Used

- Python
- Pandas
- NumPy
- Mlxtend
- Jupyter Notebook
- Matplotlib and Seaborn

## Run the Project

1. Install the required packages using `python -m pip install -r requirements.txt`.
2. Place an authorized copy of `titanic.csv` in the project folder.
3. Start JupyterLab using `jupyter lab`.
4. Open `association_rule_mining.ipynb` and run all cells.

## Data Source

Titanic passenger dataset provided through the Data Mining and Machine Learning course at Marquette University.

## Limitations

Association rules identify relationships within the observed dataset and do not establish causation. The findings are influenced by the selected support and confidence thresholds and the categorization of numerical variables.
