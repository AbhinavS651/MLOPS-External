# MLOPS External – Automated Data Pipeline and Feature Management

## Project Overview

This project implements an automated data pipeline for meal demand prediction using attendance-related information. It focuses on data preprocessing, feature engineering, feature storage, machine learning model training, and inference.

The pipeline transforms raw meal-demand data into useful features and reuses those features during model training and prediction. It also uses reusable preprocessing logic to maintain consistency between training and inference.

## What We Implemented

- Loaded and explored a meal-demand dataset containing 30 original records.
- Identified and handled missing values.
- Removed duplicate records.
- Cleaned and standardized categorical data.
- Converted date columns into datetime format.
- Created meaningful features using information available before meal preparation.
- Stored engineered features separately in a CSV file.
- Reused stored features for machine learning model training.
- Trained a Random Forest Regression model.
- Evaluated model performance using MAE and MSE.
- Saved the trained model using Joblib.
- Performed inference using new attendance-related input data.
- Developed reusable preprocessing logic for consistent feature generation.

## Engineered Features

| Feature | Description |
|---|---|
| Day_Type | Identifies whether a day is a weekday or weekend. |
| Attendance_Difference | Calculates the difference between expected attendance and previous-day attendance. |

Additional input features include expected attendance, previous-day attendance, meal type, and special event information.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Google Colab
- GitHub

## Machine Learning Model

**Algorithm:** Random Forest Regressor

The model uses attendance-related factors and meal information to predict meal demand.

**Evaluation Metrics:**
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

## Project Structure

```text
MLOPS-External/
│
├── Automated_Data_Pipeline.ipynb
├── meal_demand_natural_raw_30_rows.csv
├── engineered_features.csv
├── meal_demand_model.pkl
├── feature_columns.pkl
└── README.md
```

## Results

The project successfully demonstrates an automated and reusable data pipeline for meal demand prediction.

- Raw data was cleaned and preprocessed.
- Two meaningful engineered features were generated.
- Engineered features were stored separately and reused during training.
- A Random Forest Regression model was trained and evaluated.
- The trained model was saved and used for predicting meal demand on new input data.
- Reusable preprocessing logic was implemented to maintain consistency during inference.

## Conclusion

This project demonstrates how MLOps concepts can be applied to a meal demand prediction system. It provides a reusable approach to data preprocessing, feature management, model training, and inference, helping maintain consistency throughout the machine learning workflow.

---

**Project:** MLOps Lab External – Experiment 2  
**Domain:** Machine Learning Operations (MLOps)  
**Task:** Automated Data Pipeline and Feature Management
