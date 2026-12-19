# Used-Car-Price-Prediction-Multilinear-Regression
Used Car Price Prediction Using Multiple Linear Regression

Project Overview

This project focuses on predicting the selling price of used cars using Multiple Linear Regression, a supervised machine learning algorithm.

The model uses different car features such as manufacturing year, kilometres driven, fuel type, seller type, transmission, owner, and car name to predict the estimated selling price.

Problem Statement

Build a Machine Learning model using Multiple Linear Regression to predict the selling price of a used car based on its available features.

Objectives

Understand and analyze the used car dataset.

Perform Exploratory Data Analysis (EDA).

Identify and handle duplicate and missing values.

Perform data preprocessing.

Convert categorical variables into numerical values using One-Hot Encoding.

Train a Multiple Linear Regression model.

Evaluate the model using regression evaluation metrics.

Predict the selling price of a new car.

Dataset Information

Dataset: Car Details from Car Dekho

The dataset contains information about used cars.

Features:

Column

Description

name

Name of the car

year

Manufacturing year

selling_price

Selling price of the car (Target Variable)

km_driven

Kilometres driven

fuel

Fuel type

seller_type

Type of seller

transmission

Transmission type

owner

Number/type of previous owners

Technologies Used

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Machine Learning Algorithm

Multiple Linear Regression

Multiple Linear Regression is used to predict a continuous numerical value based on multiple independent variables.

In this project, the target variable is selling_price.

Project Workflow

Import required Python libraries.

Load the Car Dekho dataset.

Understand the dataset structure.

Perform data cleaning and preprocessing.

Check missing and duplicate values.

Perform Exploratory Data Analysis (EDA).

Visualize relationships between car features and selling price.

Encode categorical variables using One-Hot Encoding.

Split the dataset into training and testing sets.

Train the Multiple Linear Regression model.

Predict selling prices.

Evaluate model performance.

Predict the price of a new car.

Model Evaluation

The model performance is evaluated using the following metrics:

MAE (Mean Absolute Error): Measures the average absolute difference between actual and predicted prices.

MSE (Mean Squared Error): Measures the average squared prediction error.

RMSE (Root Mean Squared Error): Measures the square root of the mean squared error.

R² Score: Measures how well the model explains variations in selling prices.

How to Run the Project

Clone this repository:

git clone YOUR_GITHUB_REPOSITORY_LINK

Open the project folder:

cd Used-Car-Price-Prediction-Multilinear-Regression

Install the required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Open Jupyter Notebook:

jupyter notebook

Open the notebook and run all cells.

Project Outcome

A Multiple Linear Regression model was developed to predict used car selling prices based on different car features. The model was trained and evaluated using appropriate regression metrics. It was also used to predict the selling price of a new car.

Conclusion

This project demonstrates how Multiple Linear Regression can be applied to a real-world problem like used car price prediction. It covers data preprocessing, exploratory data analysis, categorical encoding, model training, evaluation, and prediction.
