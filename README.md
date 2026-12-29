# Aquaculture Water Quality Analysis and Classification

## 1. Introduction

Water quality is one of the most important factors influencing fish health, growth, survival, and overall productivity in aquaculture. Poor water quality can expose fish to stressful conditions, increase their susceptibility to diseases, and negatively affect farm performance.

With the increasing availability of aquaculture data, data analysis and machine learning can provide useful ways to examine water quality patterns and identify conditions associated with water quality falling outside acceptable ranges.

This project explores fish farm water quality records using **Exploratory Data Analysis (EDA)** and **Machine Learning classification techniques**. The aim is to understand patterns in the dataset, identify important water quality indicators, and develop a model that classifies recorded water quality conditions as either within range or out of range.

## 2. Project Objectives

- Explore and understand the fish farm water quality dataset.
- Identify patterns, trends, and relationships among water quality parameters.
- Examine missing values and data quality issues.
- Develop machine learning classification models.
- Compare model performance using appropriate evaluation metrics.
- Identify the features that contribute most to the model's classification performance.

## 3. Dataset

The dataset used in this project was obtained from the Fish Welfare Initiative Farm Data India project.

**Source:** https://github.com/fish-welfare-initiative/fwi-farm-data-india

The water quality records cover fish farms in Andhra Pradesh, India, including the Eluru and Nellore regions.

The original water quality dataset contains 12,431 records and 53 columns.

## 4. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Project Workflow

The project follows these major stages:

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Data visualization
5. Feature selection and engineering
6. Machine learning model development
7. Model comparison and evaluation
8. Feature importance analysis

## 6. Machine Learning Task

The classification target is **Is WQ in range?**

The target was encoded as:

- `1` – Within range
- `0` – Out of range

Different classification algorithms were evaluated to identify the best-performing model.

## 7. Key Findings

The Gradient Boosting classifier achieved the best performance among the models evaluated, with:

- Accuracy: 95.90%
- Precision (out-of-range class): 89.91%
- Recall (out-of-range class): 88.40%
- F1-score (out-of-range class): 89.15%
- ROC-AUC: 97.14%

Dissolved Oxygen (DO) and pH were the two most influential features in the permutation importance analysis.

## 8. Limitations

- The dataset contains substantial missing values in several parameters.
- The records represent farms in Andhra Pradesh, India, and may not represent other aquaculture regions.
- The model classifies existing water quality assessments; it does not predict future water quality conditions.
- The random train-test split may include records from the same ponds in both sets. Pond-level validation would be useful in future work.

## 9. Project Notebook

The complete analysis, visualizations, model development, evaluation, and feature importance results are documented in the Jupyter Notebook:

`Aquaculture_Water_Quality_Analysis.ipynb`

## 10. Acknowledgements

I acknowledge the Fish Welfare Initiative for making the farm dataset available for research and learning.

