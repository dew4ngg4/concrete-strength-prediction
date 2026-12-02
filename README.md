# Concrete Strength Prediction Using Multiple Linear Regression

## Project Overview
This project aims to predict concrete compressive strength using **Multiple Linear Regression**. The analysis uses concrete composition variables and curing age to examine their relationship with concrete compressive strength.

The project covers data preprocessing, exploratory data analysis (EDA), model development, statistical diagnostics, and model evaluation.

## Dataset
- **Dataset:** Concrete Compressive Strength
- **Source:** UCI Machine Learning Repository
- **Original Study:** Yeh (1998)
- **Alternative Source:** Kaggle – `sinamhd9/concrete-comprehensive-strength`
- **Initial Observations:** 1,030
- **Final Observations:** 1,005

### Features
The dataset contains eight predictor variables:
- Cement
- Blast Furnace Slag
- Fly Ash
- Water
- Superplasticizer
- Coarse Aggregate
- Fine Aggregate
- Age

**Target Variable:** Concrete Compressive Strength (MPa).

## Project Workflow
1. Data loading and preparation.
2. Initial data inspection.
3. Duplicate detection and removal.
4. Exploratory Data Analysis (EDA).
5. Data preprocessing and outlier analysis.
6. Train-test splitting (80:20).
7. Multicollinearity analysis using VIF.
8. Multiple Linear Regression modeling.
9. Model evaluation and residual diagnostics.
10. 5-Fold Cross-Validation.
11. Statistical interpretation and reporting.

## Methodology
- Multiple Linear Regression
- Exploratory Data Analysis
- Interquartile Range (IQR) for outlier detection
- Variance Inflation Factor (VIF)
- Residual diagnostics
- 5-Fold Cross-Validation

Outliers were identified but retained because the observations were considered valid laboratory measurements.

## Data Visualizations

### 1. Distribution of Concrete Compressive Strength
![Histogram](images/01_histogram.png)

### 2. Correlation Heatmap
![Correlation Heatmap](images/02_heatmap_korelasi.png)

### 3. Actual vs Predicted Values
![Actual vs Predicted](images/06_aktual_vs_prediksi.png)

### 4. Residual Diagnostics
![Residual Diagnostics](images/07_diagnostik_residual.png)

## Model Evaluation

The model was evaluated using an 80:20 train-test split.

| Metric | Training Set | Testing Set |
|---|---:|---:|
| R² | 0.6098 | 0.5801 |
| Adjusted R² | 0.6059 | 0.5626 |
| RMSE | 10.0025 | 11.1922 |
| MAE | 7.9606 | 8.8960 |

### 5-Fold Cross-Validation

| Metric | Average Score |
|---|---:|
| R² | 0.5939 |
| RMSE | 10.3356 |
| MAE | 8.2080 |

## Key Findings
- The dataset initially contained 1,030 observations, with 25 duplicate rows removed.
- No missing values were found during initial inspection.
- No predictor variable showed a VIF value above 10.
- The model achieved an R² score of 0.5801 on the testing set.
- Cement showed the strongest positive standardized coefficient among the predictor variables.
- Residual diagnostics indicated heteroscedasticity based on the Breusch-Pagan test.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## Conclusion
The Multiple Linear Regression model provides a baseline approach for predicting concrete compressive strength. The testing results indicate that the model explains approximately 58.01% of the variation in concrete strength.

Further improvements may include feature transformation, model refinement, and addressing residual heteroscedasticity.

## Project Status
Initial multiple linear regression model completed. Further model development and improvement are possible.

---

*Developed as part of a learning journey in Data Analytics and Statistical Modeling.*
