# SWYNEX Data Preparation, Exploratory Data Analysis & Predictive Modelling

This repository contains the work completed for the **SWYNEX Technologies Data Science Internship**, covering data preparation, exploratory data analysis (EDA), and predictive modelling of a logistics dataset.

## Problem Statement

Logistics delays disrupt delivery schedules, increase operational costs and reduce reliability. Using historical shipment data ('smart_logistics_dataset.csv', 1,000 records from January to December 2024), this project aims to:

1. **Audit and prepare** the raw operational data to ensure consistency, handle missing values ('Logistics_Delay_Reason'), and optimize memory usage for analysis.
2. **Identify patterns and associations** linked to shipment delays across traffic conditions, temporal factors, fleet assets, and geographical coordinates through Exploratory Data Analysis (EDA).
3. **Predict binary delay occurrences ('Logistics_Delay')** using machine learning while preventing target leakage (excluding 'Shipment_Status') to support proactive monitoring and decision making.

The dataset contains **1,000 records and 16 original columns**, covering logistics activity from January to December 2024. The project investigates patterns associated with logistics delays and explores the use of machine learning to predict delay occurrences.

## Repository Structure

- 'data_preparation.ipynb' — Task 1: Data auditing, data type conversion, whitespace cleanup, missing-value handling, and memory optimisation.
- 'Task_2_EDA.ipynb' — Task 2: Univariate, bivariate and multivariate analysis, correlation analysis, temporal and asset-based patterns, and geographical coordinate assessment.
- 'Modeling_and_Evaluation.ipynb' — Task 3: Feature screening, model development, cross-validation, hyperparameter tuning, and final model evaluation.

## 1. Data Preparation

- **Data audit:** Examined the dataset's structure, data types, missing values, duplicate records, and consistency.
- **Data types:** Converted selected categorical variables, including 'Shipment_Status', 'Logistics_Delay_Reason', and 'Traffic_Status', to category data types.
- **Missing values:** The 'Logistics_Delay_Reason' column contained 263 missing values (26.3%). These were represented as 'Not Recorded' to preserve the records while acknowledging the limitations of the available delay-cause information.
- **Memory optimisation:** Reduced memory usage from approximately 125.1 KB to 105.1 KB through data type optimisation.

## 2. Exploratory Data Analysis

### Key Findings

- **Target distribution:** 566 shipments (56.6%) experienced delays, compared with 434 (43.4%) that did not.
- **Traffic association:** Heavy traffic recorded a 100% delay rate, compared with 35.06% for Clear traffic and 35.94% for Detour conditions. This was identified as a strong association requiring careful consideration during modelling, rather than evidence of causation.
- **Numerical relationships:** Numerical variables generally showed weak linear correlations with 'Logistics_Delay'. 'Waiting_Time' had the strongest observed correlation, at approximately -0.063.
- **Asset patterns:** Truck_10 recorded the highest delay rate (64.76%), while Truck_5 recorded the lowest (49.46%).
- **Temporal patterns:** June recorded the highest monthly delay rate (66.23%), while September recorded the lowest (48.19%). Tuesday and the 17:00 hour also showed relatively high delay rates.
- **Geographical assessment:** Latitude and longitude covered almost the full global coordinate ranges. Their distributions did not reveal clear geographical corridors or consistent spatial patterns, suggesting that the coordinates may not represent meaningful operational routes.

Overall, EDA identified some categorical and temporal associations, but most numerical relationships with the target were weak.

## 3. Predictive Modelling

### Modelling Approach

The modelling stage focused on predicting 'Logistics_Delay' as a binary classification problem.

- Created stratified training and test sets, using an 80:20 split.
- Excluded 'Shipment_Status' from the predictive features due to its potential to introduce target leakage.
- Conducted preliminary feature screening using Mutual Information and statistical tests.
- Compared Logistic Regression, Random Forest, and HistGradientBoosting using stratified cross-validation.
- Applied hyperparameter tuning to identify a suitable HistGradientBoosting configuration.

### Model Comparison

The cross-validation results showed broadly comparable performance:

 Model | ROC-AUC | F1-score 

- Logistic Regression | 0.8025 | 0.7285 
- HistGradientBoosting | 0.8020 | 0.7348 
- Random Forest | 0.7919 | 0.7325 

HistGradientBoosting was selected for further evaluation because it achieved the highest cross-validation F1-score and can capture non-linear relationships and feature interactions.

### Final Model Evaluation

The selected HistGradientBoosting model achieved the following results on the held-out test set:

 Metric | Result :

- ROC-AUC | 0.8338 
- Accuracy | 78.00% 
- Precision | 86.32% 
- Recall | 72.57% 
- F1-score | 78.85% 

The results indicate good ranking performance and relatively high precision, although some actual delays were not identified by the model. The confusion matrix recorded 31 false negatives and 13 false positives.

## Future Work

* **Address false negatives:** Explore probability threshold tuning or class-weighting strategies to improve recall and reduce the 31 false negatives observed on the held-out test set, while monitoring the trade-off with precision.
* **Investigate traffic feature dependency:** Evaluate model performance both with and without 'Traffic_Status' (and inspect feature importances/SHAP values) to ensure the model is not overly reliant on the 100% delay rate observed under heavy traffic conditions.
* **Improve data collection & spatial quality:** Capture more granular, route-level GPS coordinates and reduce missingness in 'Logistics_Delay_Reason' (currently 26.3% 'Not Recorded') to enable meaningful geospatial and root-cause modelling.
* **Expand temporal & asset context:** Incorporate external factors (such as weather, road events, or vehicle maintenance logs) and test time-based validation splits to better capture peak-delay periods (e.g., June, Tuesdays, and the 17:00 hour) and asset-level differences (e.g., 'Truck_10' vs. 'Truck_5').

## Tools & Libraries

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Ensure 'smart_logistics_dataset.csv' is available in the project directory.
3. Open the notebooks in Google Colab or Jupyter Notebook.
4. Install the required Python libraries if they are not already available.
5. Run the notebooks sequentially, following the project stages from data preparation through to model development.
