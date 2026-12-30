# Student Productivity Predictor

## Overview

This project was developed for the Machine Learning Fundamentals course during our Bachelor's degree in Information Technology at the Faculty of Sciences of the University of Lisbon (FCUL), in the 2025/2026 academic year.

We explored how study habits, digital behaviour, lifestyle and mental health relate to student productivity. Our goal was to predict productivity scores, identify students at risk of low productivity and understand the characteristics associated with different student profiles.

## Objectives

- Predict student productivity scores using regression models.
- Identify students at risk of low productivity using binary classification.
- Identify student profiles through unsupervised learning.
- Compare machine learning models and interpret their predictions.

## Dataset

The dataset was provided as part of the course.

| | |
|---|---:|
| Student records | 5,000 |
| Original variables | 21 |
| Missing values | 2,150 |
| Variables with missing values | 6 |
| Training / test split | 80% / 20% |

The dataset includes study hours, screen time, social media usage, sleep, physical activity, academic background and mental health indicators.

The regression target is `productivity_score`. For classification, scores below 40 are labelled as at risk (class 1), and scores of 40 or above as not at risk (class 0), following the original notebook implementation.

## Methodology

### Phase 1 — Data Analysis and Baseline Models

- Exploratory data analysis: distributions, missing values and correlations.
- Preprocessing: missing-value imputation using SimpleImputer and KNNImputer, categorical encoding and standardization.
- Baseline models: Linear Regression, K-Nearest Neighbors and Decision Tree.
- Model evaluation using MAE, R², accuracy, precision, recall, F1-score and ROC curves.
- 5-fold cross-validation.

### Phase 2 — Model Optimization and Interpretation

- Correlation-based feature selection.
- Random Forest and Multi-Layer Perceptron (MLP) models for regression and classification.
- Hyperparameter tuning with GridSearchCV.
- K-Means clustering and the Elbow Method.
- SHAP-based model interpretation and comparison with Decision Trees.

## Results

The main findings reported in both the final notebook and the technical report are:

- **Regression:** Linear Regression achieved an R² of approximately 0.876 on the test set.
- **Classification:** MLP achieved 88.3% accuracy on the test set after hyperparameter tuning.
- **Feature selection:** The feature set was reduced from 19 to 11 attributes (approximately 42%), while maintaining a similar R² for Linear Regression.
- **Clustering:** K-Means identified three student profiles: Focused and Balanced, Disengaged, and Overloaded.

For the full model comparisons, evaluation metrics, visualizations and methodological discussion, see the [Jupyter notebook](student_productivity.ipynb) and the [technical report](reports/technical_report.pdf).

## Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3776AB?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-B95783?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Related Academic Work

As part of the same course, our group created an educational video about Decision Trees, one of the algorithms used in the project.

**How We Make Decisions — Decision Trees**

[![Watch the video on YouTube](https://img.youtube.com/vi/HfqPKkmbX3Y/hqdefault.jpg)](https://www.youtube.com/watch?v=HfqPKkmbX3Y)

[Watch on YouTube](https://www.youtube.com/watch?v=HfqPKkmbX3Y)

## Repository Structure

- `student_productivity.ipynb` — final academic notebook, including both phases.
- `student_records_missing.csv` — dataset used in the project.
- `reports/technical_report.pdf` — original technical report.
- `requirements.txt` — Python dependencies.

## Getting Started

1. Clone or download this repository.
2. Install the dependencies with `pip install -r requirements.txt`.
3. Open `student_productivity.ipynb` in Jupyter Notebook.
4. Keep `student_records_missing.csv` in the same directory as the notebook and run the cells in order.

The original notebook was developed with Python 3.9.12.

## Limitations

This repository preserves the original academic implementation. The results are historical notebook outputs, not newly reproduced benchmarks. Some reported values and class labels differ between the notebook and the academic report. Preprocessing and feature selection before cross-validation, as well as target-informed feature selection for clustering, are areas for future methodological improvement.

The findings are exploratory and should not be interpreted as causal relationships or as a validated tool for making decisions about individual students.

## Authors

- Manuel Martinho
- David Simões
- Chenxie Sun

## Academic Context

- **Degree:** BSc in Information Technology
- **Institution:** Faculty of Sciences, University of Lisbon (FCUL)
- **Course:** Machine Learning Fundamentals
- **Academic year:** 2025/2026
