# Aqueous Solubility Prediction using Machine Learning

## Overview

An end-to-end machine learning project for predicting the aqueous solubility (LogS) of chemical compounds using molecular descriptors and the AqSolDB dataset.

The project investigates predictive performance, generalization to unseen molecular structures, feature importance and prediction uncertainty through systematic experimentation and chemically informed validation.

## Dataset

AqSolDB is a publicly available dataset containing 9,982 unique chemical compounds, curated from nine aqueous solubility datasets.

- **Target variable:** LogS — logarithm of aqueous solubility in mol/L
- **Input features:** 17 molecular descriptors
- **Domain:** Cheminformatics and molecular property prediction

[Original Dataset]([https://doi.org/10.7910/DVN/OVHAW8](https://www.kaggle.com/datasets/sorkun/aqsoldb-a-curated-aqueous-solubility-dataset?resource=download))

## Methodology

1. **Data Preprocessing:** Data cleaning, molecular structure validation and descriptor preparation.
2. **Baseline Modeling:** Establishing reference performance using statistical and machine learning models.
3. **Model Comparison:** Evaluating 10 regression algorithms against a mean baseline.
4. **Hyperparameter Tuning:** Optimizing Random Forest, Extra Trees and Gradient Boosting models.
5. **Feature Selection:** Investigating performance trade-offs using reduced descriptor sets.
6. **Model Interpretation:** Analyzing permutation importance, grouped feature importance and partial dependence.
7. **Final Evaluation:** Assessing generalization, prediction uncertainty, model stability and error patterns.

## Models Evaluated

- Linear Regression
- Ridge Regression
- Lasso Regression
- Elastic Net
- K-Nearest Neighbors
- Support Vector Regression
- Decision Tree
- Random Forest
- Extra Trees
- Gradient Boosting

## Validation Strategy

To assess model generalization beyond conventional random splitting, the project incorporates:

- **Random cross-validation:** Conventional predictive performance benchmarking.
- **Connectivity-based splitting:** Separating compounds based on molecular connectivity.
- **Scaffold-based splitting:** Evaluating generalization to unseen molecular scaffolds.

## Results

### Final Scaffold-Based Test Performance

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| Mean Baseline | 2.564 | 2.081 | -0.013 |
| Linear Regression | 1.766 | 1.316 | 0.520 |
| Ridge Regression | 1.766 | 1.318 | 0.519 |
| Random Forest | 1.244 | 0.877 | 0.762 |
| Extra Trees | **1.211** | **0.846** | **0.774** |
| Gradient Boosting | 1.224 | 0.858 | 0.769 |

### Key Findings

- Extra Trees achieved the lowest scaffold-based test RMSE.
- Gradient Boosting, the designated final model, achieved a 52.3% reduction in RMSE compared with the mean baseline.
- Reducing the descriptor set from 17 to 7 increased Gradient Boosting's scaffold-based RMSE by approximately 2.5%, demonstrating a relatively small performance trade-off.
- Group-calibrated prediction intervals achieved 90.35% empirical coverage on the scaffold-based test set against a nominal coverage target of 90%.
- Differences between random and scaffold-based validation highlight the importance of chemically informed evaluation.

## Technology Stack

- **Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Cheminformatics:** RDKit
- **Visualization:** Matplotlib, Seaborn
- **Model Serialization:** Joblib
- **Development Environment:** Jupyter Notebook

## Repository Structure

- `data/` — Raw and processed datasets
- `notebooks/` — Sequential experimental notebooks
- `models/` — Serialized machine learning models
- `figures/` — Experimental visualizations
- `results/` — Model comparisons and evaluation results
- `requirements.txt` — Project dependencies
- `README.md` — Project documentation


## Applications

- Computational drug discovery
- Molecular property prediction
- Chemical compound screening
- Materials informatics
- Data-driven scientific research

## Reference

Sorkun, M. C., Khetan, A., & Er, S. (2019). AqSolDB, a curated reference set of aqueous solubility and 2D descriptors for a diverse set of compounds. Scientific Data, 6, 143.

https://doi.org/10.1038/s41597-019-0151-1

## Author(s)

Rishbha Singh  
M.S. in Data Analytics for Science  
Carnegie Mellon University
