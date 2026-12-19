# Used Car Price Prediction Using Multiple Linear Regression

## 1. Project Overview

This project aims to predict the selling price of used cars using **Multiple Linear Regression**, a supervised machine learning algorithm.

The model uses various car features such as manufacturing year, kilometres driven, fuel type, seller type, transmission, owner, and car name to estimate the selling price of a used car.

## 2. Problem Statement

Build a Machine Learning model using Multiple Linear Regression to predict the selling price of a used car based on its available features.

## 3. Objectives

- Understand and analyze the used car dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify missing and duplicate values.
- Perform data cleaning and preprocessing.
- Convert categorical variables into numerical values.
- Train a Multiple Linear Regression model.
- Evaluate model performance using regression metrics.
- Predict the selling price of a new car.

## 4. Dataset Description

**Dataset Name:** Car Details from Car Dekho

The dataset contains information about used cars.

| Feature | Description |
|---|---|
| name | Name of the car |
| year | Manufacturing year |
| selling_price | Selling price of the car |
| km_driven | Kilometres driven |
| fuel | Fuel type |
| seller_type | Type of seller |
| transmission | Transmission type |
| owner | Previous owner details |

**Target Variable:** `selling_price`

## 5. Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 6. Machine Learning Algorithm

**Multiple Linear Regression**

Multiple Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value based on multiple independent variables.

In this project, it is used to predict the selling price of used cars.

## 7. Project Workflow

1. Import required Python libraries.
2. Load the dataset.
3. Understand the dataset structure.
4. Check missing and duplicate values.
5. Perform data cleaning and preprocessing.
6. Perform Exploratory Data Analysis (EDA).
7. Visualize relationships between car features and selling price.
8. Encode categorical variables using One-Hot Encoding.
9. Split the dataset into training and testing sets.
10. Train the Multiple Linear Regression model.
11. Predict car selling prices.
12. Evaluate model performance.
13. Predict the selling price of a new car.

## 8. Model Evaluation Metrics

The model is evaluated using the following regression metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **MSE (Mean Squared Error):** Measures the average squared difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Measures the square root of the mean squared error.
- **R² Score:** Measures how well the model explains the variation in the target variable.

## 9. How to Run the Project

**Step 1: Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**Step 2: Navigate to the project folder**

```bash
cd Used-Car-Price-Prediction-Multilinear-Regression
```

**Step 3: Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 4: Start Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open the project notebook and run all cells.

## 10. Project Outcome

A Multiple Linear Regression model was developed to predict the selling price of used cars based on different car features. The model was trained and tested using separate datasets, and its performance was evaluated using MAE, MSE, RMSE, and R² Score.

The trained model was also used to predict the selling price of a new car.

## 11. Conclusion

This project demonstrates the application of Multiple Linear Regression to used car price prediction. It includes data cleaning, preprocessing, exploratory data analysis, categorical encoding, model training, evaluation, and prediction.

