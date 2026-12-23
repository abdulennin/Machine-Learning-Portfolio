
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

## Selected Results

| Association Rule | Support | Confidence | Lift |
|---|---:|---:|---:|
| Survived + High Fare → First Class | 11.50% | 93.58% | 3.84 |
| Adult + High Fare → First Class | 13.42% | 88.81% | 3.65 |
| High Fare → First Class | 15.67% | 86.88% | 3.57 |
| First Class + Female → Survived | 10.26% | 96.81% | 2.51 |
| Third Class → Did Not Survive | 41.49% | 75.56% | 1.23 |

## Key Findings

- Approximately 96.81% of female first-class passengers in the dataset survived.
- High ticket fares were strongly associated with first-class travel.
- Lowering the minimum support threshold helped uncover less frequent patterns.
- Confidence alone does not determine the strength of an association; lift and support provide additional context.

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
