🏠 Boston Housing Price Prediction: A Regression Analysis
📋 Project Overview
This project focuses on predicting house prices (MEDV) using the historical Boston Housing dataset. The goal is to implement and compare three different linear regression techniques to understand how regularization (L1 and L2) affects model performance and prevents overfitting.

🛠️ Technologies Used
Python 3.x

Pandas & NumPy: Data manipulation and numerical operations.

Scikit-Learn: Model building, data splitting, and evaluation metrics.

Matplotlib/Seaborn: Data visualization (optional).

🧪 Models Evaluated
Linear Regression: The baseline model using Ordinary Least Squares.

Ridge Regression (L2): Adds a penalty equal to the square of the magnitude of coefficients to reduce model complexity.

Lasso Regression (L1): Adds a penalty equal to the absolute value of coefficients, which can lead to feature selection by shrinking some coefficients to zero.

📈 Evaluation Metrics
To determine the best-performing model, I utilized:

MSE (Mean Squared Error): Measures the average squared difference between estimated and actual values.

RMSE (Root Mean Squared Error): The square root of MSE, providing error units in the same scale as the target variable.

R² Score: Indicates how much of the variance in the dependent variable is predictable from the independent variables.

MAE (Mean Absolute Error): Represents the average of the absolute errors.
