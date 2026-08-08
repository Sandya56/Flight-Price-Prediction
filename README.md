# Flight Price Prediction

This project uses machine learning to predict flight ticket prices based on factors such as airline, route, travel class, stops, flight duration,
and days left before departure.
Multiple regression models were built and compared to identify the best-performing model for flight price prediction.
Key Steps:
Data preprocessing
Exploratory data analysis
Feature engineering
Model building
Model evaluation

## Dataset:
Records: 300,153
Columns: 12
Target variable: price

## Data Preprocessing:
The following preprocessing steps were performed:
Removed the unnecessary index column: Unnamed: 0	
Checked for missing values: no null values
Separated independent variables and target variable.
Encoded categorical variables.
Split the dataset into training and testing sets.
Trained multiple regression models.
Evaluated models using multiple regression metrics.

## Machine Learning Models:
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

## Model Performance:
R² Score
MAE — Mean Absolute Error
MAPE — Mean Absolute Percentage Error
MSE — Mean Squared Error
RMSE — Root Mean Squared Error


| Model                |   R² Score |          MAE |      MAPE |         RMSE |
| -------------------- | ---------: | -----------: | --------: | -----------: |
| Linear Regression    |     0.9046 |     4,624.14 |    43.51% |     7,013.53 |
| Decision Tree        |     0.9767 |     1,130.54 |     7.19% |     3,462.13 |
| **Random Forest**    | **0.9845** | **1,090.32** | **7.13%** | **2,830.19** |


## Best Model: Random Forest
The Random Forest Regressor achieved the best overall performance.

Random Forest Results
R²: 0.9845
MAE: 1,090.32
MAPE: 7.13%
MSE: 8,009,966.40
RMSE: 2,830.19

An R² score of 0.9845 means that the model explains approximately 98.45% of the variation in flight prices in the test data.
Random Forest performed significantly better than Linear Regression and Decision Tree, indicating that flight pricing involves 
complex non-linear relationships and feature interactions.

## Technology Used:
Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | Jupyter Notebook

## Conclusion:
The Random Forest Regressor was the best-performing model, achieving an R² of 98.45% and MAPE of 7.13%.
The project demonstrates how machine learning can be used to predict flight prices and support data-driven airline pricing and revenue management.
