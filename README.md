# ITCS-3156_Final_Project
## Introduction to Machine Learning Final Project: Predicting Level of Income Using Census Data
Jonathan Ford

**Question:** Can we predict whether a person earns more than 50K/year from demographic/employment features, and which of those features matter the most?

**Data:** Adult (Census Income) dataset from the UCI ML Repository: https://archive.ics.uci.edu/dataset/2/adult

**Models:** Logistic regression (baseline) and K-nearest neighbors, evaluated and compared using accuracy, precision, recall, and F1 score.

## How to run
1. Install packages from `requirements.txt` (pandas, numpy, scikit-learn, matplotlib, seaborn, ucimlrepo)
2. Open `notebooks/adult_income_analysis.ipynb`
3. Run all cells. Data is downloaded automatically through ucimlrepo

## Files
- `notebooks/adult_income_analysis.ipynb`: full analysis of data, preprocessing, models, and results
- `figures/`: saved plots used for the report
- `requirements.txt`: packages used