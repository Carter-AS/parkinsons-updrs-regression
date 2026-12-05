# Parkinson's Telemonitoring: Predicting total_UPDRS with PyCaret

## Abstract
Parkinson's disease symptom severity is tracked with the Unified Parkinson's Disease Rating Scale (UPDRS), which normally requires a clinic visit. This project uses machine learning to predict a patient's total UPDRS score (total_UPDRS) from voice measurements recorded at home, together with the patient's age, sex, and time since recruitment. The data come from the UCI Parkinson's Telemonitoring repository and contain 5,875 recordings from 42 early-stage patients, with 19 features: age, sex, time since recruitment, and 16 voice measures. The subject ID and motor_UPDRS were excluded. Using PyCaret 4.0, 23 regression models were compared and ranked by RMSE. Tree-based models performed far better than linear models, and Extra Trees performed best in cross-validation (RMSE 1.796, R2 0.9714). On a held-out test set of 1,763 recordings (30%), it reached an MAE of 0.966, an RMSE of 1.682, and an R2 of 0.9749. Hyperparameter tuning with 20 random iterations did not help (test RMSE 4.527), so the default model was kept. Because recordings from the same patient appear in both the training and test sets, performance on new patients may be lower.

## Video
https://www.loom.com/share/416884bedabc46a187552c6b18885680

## Running the notebook
Requires PyCaret 4.0 (alpha) on Python 3.11 to 3.13:

    pip install --pre pycaret ucimlrepo

The data is fetched automatically from the UCI repository (dataset id 189).
