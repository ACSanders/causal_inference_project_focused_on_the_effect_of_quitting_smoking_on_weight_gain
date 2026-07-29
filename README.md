# Causal Inference: Quitting Smoking and Substantial Weight Gain

This project demonstrates an applied causal inference workflow in Python using the NHEFS complete-case dataset.

The goal is to estimate the causal effect of quitting smoking on the probability of substantial weight gain.

## Causal Question

What is the causal effect of quitting smoking on substantial weight gain?

## Treatment

`quit_smoking = 1` if the participant quit smoking between baseline and follow-up.

`quit_smoking = 0` otherwise.

## Outcome

`substantial_weight_gain = 1` if the participant gained at least 5kg between baseline and follow-up.

The 5kg threshold is used to define a clear and interpretable binary outcome rather than modeling small weight fluctuations.

## Methods

The notebook walks through:

- Exploratory data analysis
- Naive treated-versus-control comparisons
- Frequentist and Bayesian proportion tests
- Propensity score modeling
- Covariate-balance assessment using standardized mean differences and love plots
- Inverse probability weighting
- DAG-based causal identification with DoWhy
- Regression adjustment
- Propensity score stratification
- Doubly robust estimation with EconML
- Alternative nuisance models using LightGBM and XGBoost
- Robustness checks and estimator comparison

## Key Result

Under the stated causal assumptions, the adjusted estimators suggest that quitting smoking increased the probability of gaining at least 5 kg by approximately 16–18 percentage points.

The results are consistent across regression adjustment, inverse probability weighting, propensity score stratification, and doubly robust learners using different nuisance models.

## Dataset

This notebook uses the NHEFS complete-case dataset, loaded directly in the notebook.

## Tools Used

- Python
- pandas
- NumPy
- scikit-learn
- statsmodels
- DoWhy
- EconML
- LightGBM
- XGBoost
- matplotlib
- seaborn

## How to Run

Install the required packages and run the notebook:

```bash
pip install -r requirements.txt
