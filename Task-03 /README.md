# Task 03 – Train and Evaluate Baseline Models

## Project Overview
This project focuses on building and evaluating baseline machine learning models for customer churn prediction using a synthetic practice dataset.

The main objective is to compare a Majority Class Baseline with Logistic Regression and understand how basic machine learning models perform on customer churn data.

## Objective
- Understand and prepare the customer churn dataset.
- Split the dataset into training and testing sets before preprocessing.
- Build a majority class baseline model.
- Train a Logistic Regression model.
- Evaluate and compare both models using standard classification metrics.
- Perform validation checks to ensure the workflow is correct.

## Dataset Description
The project uses the provided `practice-data.csv` synthetic dataset.

The dataset contains the following columns:

| Column | Description |
|---|---|
| customer_id | Unique synthetic customer identifier |
| tenure months | Number of months a customer has stayed |
| monthly charge | Monthly customer charges |
| tickets | Number of customer support tickets |
| contract | Customer contract type |
| churn | Target variable (0 = Not Churned, 1 = Churned) |

The `customer_id` column is excluded from model training because it is an identifier rather than a predictive feature.

## Methodology

### 1. Data Inspection
- Loaded the dataset using Pandas.
- Checked dataset dimensions and column information.
- Examined missing values and duplicate records.
- Analysed the distribution of the churn target variable.

### 2. Train-Test Split
The dataset was divided into training and testing sets using an 80:20 ratio.

Stratified splitting was used to maintain the churn class distribution.

The data was split before preprocessing to avoid data leakage.

### 3. Data Preprocessing
- Missing numerical values were handled using median imputation.
- Missing categorical values were handled using most frequent value imputation.
- Numerical features were standardized using StandardScaler.
- Categorical features were encoded using OneHotEncoder.

Preprocessing was implemented using Scikit-learn pipelines.

### 4. Model Training

Two models were trained:

**Majority Class Baseline**
- Implemented using DummyClassifier.
- Predicts the most frequent class from the training data.
- Used as a reference model for comparison.

**Logistic Regression**
- Implemented using Logistic Regression.
- Used to predict customer churn based on available features.
- Trained with preprocessing integrated into a pipeline.

###
