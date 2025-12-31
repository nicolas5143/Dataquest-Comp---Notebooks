# Dataquest Competition: Bank Marketing Prediction
This repository contains the code and workflow used for the Dataquest competition. The goal of this project is to build a machine learning model to predict whether a customer will subscribe to a term deposit based on their demographic and behavioral data.

## Project Overview
The problem is a binary classification task where the target variable is `berlangganan_deposito` (subscribed to deposit). The dataset appears to be a localized version of the classic Bank Marketing dataset, with features such as age, job, marital status, and economic indicators.

## Repository Structure
The project is divided into two main Jupyter Notebooks:
1. `dataquest_terserahmu_lah_EDA_briefpreprocessing.ipynb`
  * To do exploratory Data Analysis (EDA) and initial data understanding.
  * **Key Activities**:
    * Loading data from Google Drive.
    * Data cleaning (e.g., mapping month names to integers).
    * Visualizing the distribution of the target variable (checking for class imbalance).
    * Analyzing relationships between categorical features (like job, education, default history) and the target.
    * Feature inspection (e.g., analyzing the "previous default" status).
   
2. `dataquest_terserahmu_lah_preprocessing_modelling.ipynb`
  * To do feature engineering, preprocessing, and model training.
  * **Key Activities**:
    * Feature Engineering: Creating new interaction features (e.g., interactions between economic indices and contact history).
    * Preprocessing: Handling categorical variables (encoding) and preparing data for training.
    * Modeling: Training a Random Forest Classifier.
    * Evaluation: Measuring performance using Precision, Recall, F1-Score, and Accuracy.
   
## Workflow & Methodology

1. Exploratory Data Analysis (EDA)
We started by examining the dataset structure. Key insights included:
  * The dataset contains columns like usia (age), pekerjaan (job), pendidikan (education), and economic indicators like euribor3m.
  * The target class berlangganan_deposito is imbalanced (fewer people subscribe than not).
  * Specific features like gagal_bayar_sebelumnya (previous default) showed strong signals regarding the likelihood of subscription.

2. Preprocessing
To prepare the data for machine learning:
  * Mapping: Converted categorical time features (e.g., month names 'jan', 'feb') into numerical values.
  * Encoding: Categorical variables (like job, marital status) were encoded to be machine-readable.
  * Feature Engineering: Created aggregated features to capture patterns in customer behavior and economic context.

3. Modeling
We utilized a Random Forest Classifier, a robust ensemble method suitable for handling tabular data with mixed feature types.
  * Model: Random Forest
  * Validation: The model was evaluated on a held-out test set.

## Result
The model achieved the following performance metrics on the validation set:

|Metric   |Score|
|---------|-----|
|Accuracy |74%  |
|Precision|76%  |
|Recall   |70%  |
|F1-Score |73%  |

The F1-score indicates a good balance between precision and recall, which is crucial for this marketing use case to ensure potential subscribers are not missed while minimizing false positives.

## Libraries Used
* Pandas & NumPy: Data manipulation and numerical operations.
* Matplotlib & Seaborn: Data visualization.
* Scikit-Learn: Machine learning modeling and evaluation metrics.
