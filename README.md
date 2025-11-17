# TMLE Causal Inference Project
### Understanding How Hypertension Affects Stroke Risk

## 1. Project Overview
This project explores whether having hypertension actually increases a person's chances of getting a stroke. The data we use is observational, which means people were not randomly assigned to have hypertension. Because of this, normal statistical models can easily give biased results.

To solve this problem, the project uses Targeted Maximum Likelihood Estimation TMLE. TMLE combines machine learning models with a correction step so that the final estimate reflects the causal effect more accurately.

The main goal is to estimate the Average Treatment Effect ATE, which tells us how much having hypertension changes the probability of stroke.

## 2. Dataset Description
The analysis uses the healthcare-dataset-stroke-data.csv file. It includes demographic, lifestyle, and medical information.

Treatment variable
- hypertension

Outcome variable
- stroke

Covariates
- age
- BMI
- average glucose level
- gender
- marital status
- work type
- residence type
- smoking status
- heart disease

These variables were selected because they influence both hypertension and stroke.

## 3. Data Preparation
The dataset was loaded and inspected. Missing BMI values were filled using the median. Binary variables were converted to numeric form. Categorical variables were filled with the most frequent value and one hot encoded.

The final dataset is fully numeric and complete.

## 4. Covariate Balance Check
Standardized Mean Differences SMD were used to measure differences between the hypertension and non hypertension groups. The largest imbalances were found in:
- age
- BMI
- glucose
- marital status
- smoking status

This confirmed the need for proper causal adjustment using TMLE.

## 5. Machine Learning Models
TMLE uses two models: one for treatment prediction and one for outcome prediction.

Propensity score model g:
A logistic regression model predicts the chance of having hypertension. It was chosen because it is stable, avoids overfitting, and achieved an AUC of about 0.81.

Outcome model Q:
A Random Forest model predicts the chance of stroke based on treatment and covariates. It handles nonlinear patterns well, works well with rare outcomes like stroke, and had an AUC of about 0.92.

## 6. TMLE Procedure
TMLE improves the initial Random Forest predictions using information from the logistic regression model.

Steps:
1. Predict stroke risk under hypertension and without hypertension.
2. Compute the clever covariate using the propensity scores.
3. Estimate a small update value called epsilon.
4. Adjust the predictions using epsilon.
5. Average the updated differences to get the ATE.

## 7. Results
TMLE ATE: about 0.084  
This means hypertension increases the chance of stroke by around 8.4 percentage points.

Confidence interval: 0.064 to 0.104  
Standard error: about 0.010  
Epsilon value: small, indicating reasonable initial predictions.

## 8. Comparison With Standard Regression
A basic logistic regression (without TMLE) estimated the effect as:
Naive ATE: about 0.018

This is much lower than the TMLE estimate, showing that TMLE corrected important biases.

## 9. Output Files
The project outputs tmle_results_summary.csv, which contains:
- ATE
- confidence interval
- standard error
- epsilon

Other files:
- stroke_project.py
- healthcare-dataset-stroke-data.csv
- README.md

## 10. Requirements
- pandas
- numpy
- scikit learn
- statsmodels
- scipy

## 11. How to Run
Run:
python3 stroke_project.py

## 12. Conclusion
TMLE provides a reliable estimate of how hypertension affects stroke risk. It corrects for confounding and captures nonlinear patterns. The method is suitable for observational health studies where randomized experiments are not available.
