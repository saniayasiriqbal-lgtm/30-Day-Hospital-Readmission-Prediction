# 30-Day Hospital Readmission Prediction

## Project Overview

This project focuses on the development, internal validation, and comparison of statistical and machine learning models for predicting hospital readmission within 30 days of discharge using synthetic data.

The study evaluates whether increasing model complexity improves predictive performance, calibration, and potential clinical utility.

## Research Objectives

- Develop and internally validate three prediction models.
- Compare statistical and machine learning approaches.
- Evaluate discrimination, calibration, and overall predictive performance.
- Identify influential predictors using SHAP.
- Assess potential clinical utility through decision curve analysis.
- Evaluate model performance across demographic subgroups.

## Dataset

| Characteristic | Details |
|---|---|
| Dataset | Hospital Readmission Prediction |
| Source | Kaggle |
| Author | Siddharth Vora |
| Data type | Synthetic |
| Total records | 30,000 |
| Predictors | 11 |
| Readmission events | 3,674 |
| Event prevalence | 12.25% |
| Prediction horizon | 30 days |
| License | CC0 |

[Download Dataset from Kaggle](https://www.kaggle.com/datasets/siddharth0935/hospital-readmission-predictionsynthetic-dataset)

## Prediction Models

1. Ridge-Penalized Linear Logistic Regression
2. Ridge-Penalized Restricted Cubic Spline Logistic Regression
3. Histogram-Based Gradient Boosting Decision Trees (HGBDT)

## Methodology

- Data quality assessment and preprocessing
- Formal sample size assessment
- Predictor standardization and categorical encoding
- Restricted cubic spline transformation
- Hyperparameter optimization using Grid Search
- Nested Stratified Cross-Validation
  - 10 outer folds
  - 5 inner folds
- Out-of-fold prediction
- 1,000 bootstrap resamples for overall performance
- 500 bootstrap resamples for subgroup performance

## Performance Evaluation

### Discrimination

- Area Under the ROC Curve (AUROC)
- Area Under the Precision-Recall Curve (AUPRC)
- Average Precision (AP)
- Average Precision Lift

### Calibration

- Calibration intercept
- Calibration slope
- Observed-to-Expected Ratio
- LOWESS calibration curves

### Overall Predictive Performance

- Brier Score
- Scaled Brier Score
- Log Loss

### Clinical Utility

- Decision Curve Analysis (DCA)
- Net Benefit
- Treat-all and treat-none strategies

## Key Results

| Model | AUROC | Brier Score | Log Loss |
|---|---:|---:|---:|
| Linear LR | 0.5788 | 0.1062 | 0.3666 |
| RCS LR | 0.5764 | 0.1063 | 0.3668 |
| HGBDT | 0.5732 | 0.1062 | 0.3662 |

All three models demonstrated limited discrimination and broadly satisfactory calibration. Increasing model complexity did not meaningfully improve overall predictive performance.

## Model Explainability

SHapley Additive exPlanations (SHAP) were used to investigate global feature importance and individual predictions.

Important predictors included:

- Discharge destination
- Diabetes
- Hypertension

## Subgroup Analysis

Model performance was evaluated across age and gender groups to investigate potential differences in predictive performance.

## Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Statsmodels
- Matplotlib
- Plotly
- SHAP
- Joblib
- Pillow

## How to Run

1. Download the notebook from this repository.
2. Download the dataset from Kaggle.
3. Place hospital_readmissions_30k.csv in the same working directory as the notebook.
4. Install the required Python libraries.
5. Open the notebook in Jupyter Notebook or VS Code.
6. Select the Python kernel and run all cells.

## Main Analysis File

[View Complete Analysis Notebook](Hospital_Readmission_Final.ipynb)

## Reproducibility

The analysis uses a fixed random seed of 42 and nested cross-validation. Preprocessing transformations are fitted within training folds to prevent data leakage.

The notebook generates performance tables, fitted models, regression equations, visualizations, interactive dashboards, and a compressed results archive.

## Reporting Guidelines

The study follows the TRIPOD+AI reporting framework for clinical prediction model research.

- [TRIPOD+AI Official Website](https://www.tripod-statement.org/)
- [TRIPOD+AI Statement](https://doi.org/10.1136/bmj-2023-078378)

## Limitations

The study uses synthetic data and internal validation only. External validation using real-world clinical data is required before considering clinical implementation.

## Disclaimer

This project is intended for academic and research purposes only. The developed models are not intended for clinical decision-making.
