# Diabetes Prediction Using Machine Learning

## 1. Project Overview
Diabetes Prediction is a Machine Learning project that predicts the possibility of diabetes using patient medical information. It analyses health-related features such as glucose level, blood pressure, insulin, BMI and age to identify patterns in the data.

## 2. Objective
The main objective of this project is to develop a Machine Learning model that predicts diabetes outcomes using patient medical data.

## 3. Dataset Description
**Dataset Name:** `04_Diabetes_Prediction_Sample.csv`

The dataset contains 30 sample patient records with 10 columns.

Important features include:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age
- Outcome

The `Outcome` column is the target variable:
- 0 – Diabetes not indicated in the dataset
- 1 – Diabetes indicated in the dataset

## 4. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 5. Machine Learning Algorithms
The following algorithms are used:
1. Logistic Regression
2. Support Vector Machine (SVM)
3. Random Forest

## 6. Project Workflow
1. Import the required Python libraries.
2. Load the diabetes dataset.
3. Explore and understand the dataset.
4. Check for missing values.
5. Remove the unnecessary Patient ID column.
6. Separate input features and target values.
7. Split the dataset into training and testing data.
8. Train the three Machine Learning models.
9. Evaluate and compare model performance.
10. Predict the outcome for a new patient sample.

## 7. Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

## 8. Expected Output
The model predicts whether diabetes is indicated by the model based on the medical information provided.

## 9. Conclusion
This project demonstrates how Machine Learning can analyse medical data and predict diabetes outcomes. It provides practical knowledge of data preprocessing, classification, model training and evaluation.

## 10. Project Files
- `04_Diabetes_Prediction_Sample.csv` – Dataset
- `TASK4_DISEASE_PREDICTION_FROM_MEDICAL.ipynb` – Python implementation
- `Project_Explanation.docx` – Project documentation
- `README.m` – Project information
- `diabetes_prediction_model.pkl`

## 11. Disclaimer
This project is developed for educational purposes only. It is based on a small sample dataset and is not a medical diagnosis or a replacement for professional medical advice.

## 12. Internship
**CodeAlpha Machine Learning Internship – Task 4**
