# Hourly Electricity Load Forecasting

## Project Overview

A machine learning project focused on forecasting hourly electricity demand using historical system load, weather observations and calendar features.

The objective was to develop, tune and compare five regression models and generate 8,760 hourly electricity load predictions for 2007.

Completed as part of Machine Learning 2 at Humber Polytechnic.

## My Individual Contribution

Although this project was submitted as a group assignment, I independently designed, developed, trained and optimized the XGBoost forecasting model.

My responsibilities included:

- Data preprocessing and feature engineering
- XGBoost model development
- Hyperparameter optimization using GridSearchCV
- Chronological cross-validation using TimeSeriesSplit
- Model performance evaluation and benchmarking
- Generation of 8,760 hourly electricity load forecasts

My XGBoost model achieved a validation MAPE of 2.4311%, outperforming all other models evaluated within the group and reducing forecasting error by 81.28% compared with the Linear Regression baseline.

According to instructor feedback, my model also achieved the best performance across the cohort when evaluated against withheld 2007 actual electricity load values. The official evaluation metrics for this assessment are not available in this repository.

## Key Achievements 

- Achieved a validation MAPE of 2.4311% using XGBoost.
- Reduced prediction error by 81.28% compared with the Linear Regression baseline.
- Generated 8,760 hourly electricity load forecasts.
- Implemented chronological cross-validation and hyperparameter optimization for XGBoost.
- Selected XGBoost as the best-performing model among five evaluated algorithms.

## Dataset

The dataset contains 35,064 hourly observations covering January 2004 through December 2007.

### Input Features

- Dry bulb temperature
- Dew point temperature
- Hour of day
- Month
- Day of week
- Weekend indicator
- Holiday indicator
- Working-day indicator

Additional cyclical time features were engineered for the KNN model.

### Target Variable

SYSLoad — hourly electricity system load.

## Training and Validation Strategy

| Dataset | Period |
|---|---|
| Training | 2004–2005 |
| Validation | 2006 |
| Final forecast | 2007 |

The selected models were retrained using all available historical observations from 2004–2006 before generating the final forecasts.

Actual 2007 electricity load values were withheld by the instructor for independent evaluation.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Google Colab
- GridSearchCV
- TimeSeriesSplit

## Model Performance

Models were evaluated using Mean Absolute Percentage Error (MAPE).

| Model | Validation MAPE |
|---|---:|
| XGBoost | **2.4311%** |
| K-Nearest Neighbours | 2.8511% |
| MLP Neural Network | 2.9652% |
| Decision Tree | 3.0788% |
| Linear Regression | 12.9873% |

XGBoost achieved the lowest validation error and was selected as the final forecasting model.

## XGBoost Model Optimization

GridSearchCV evaluated 16 hyperparameter combinations using three chronological cross-validation folds.

### Selected Hyperparameters

| Parameter | Value |
|---|---:|
| n_estimators | 400 |
| max_depth | 6 |
| learning_rate | 0.02 |
| subsample | 0.8 |
| random_state | 42 |

## Forecast Output

The final output contains 8,760 hourly predictions for 2007, including individual model forecasts and the selected XGBoost forecast.

Output file:

Group_5_2007_SYSLoad_Forecasts.csv

## Limitations and Future Improvements

- Apply chronological cross-validation consistently across all models.
- Explore additional cyclical and lag-based features.
- Investigate model interpretability using SHAP.
- Evaluate seasonal and peak-demand prediction errors.
- Develop prediction intervals to quantify forecast uncertainty.
- Evaluate sensitivity to weather forecast uncertainty.

The reported MAPE values refer to the 2006 validation dataset. Official evaluation results for the withheld 2007 actual values are not available in this repository.

## Running the Project

Install the required dependencies:

    pip install -r requirements.txt

Place Data.csv and Holidays_list.xls in the notebook's working directory and execute the cells sequentially.

## Contributors

- Anja Asceric
- Imen Farrah
- Serpil Dundar
- Ngozi Oyeka
- Mohammed Shahwar Ahmed

## Academic Information

Humber Polytechnic

Ontario College Graduate Certificate in Data Analytics

Machine Learning 2 — Semester 2

