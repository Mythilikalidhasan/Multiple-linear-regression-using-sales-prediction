# Multiple-linear-regression-using-sales-prediction

## Project Overview

This project implements a Multiple Linear Regression model using Python and Machine Learning to predict sales based on three independent variables: Quantity, Discount, and Profit.

The project uses the Sample Superstore dataset to analyze sales-related data, train a regression model, predict sales values, and evaluate the model's performance using standard regression metrics.

## Objectives

- Analyze and understand the Superstore sales dataset.
- Perform data exploration and inspect dataset information.
- Identify independent and dependent variables.
- Split the dataset into training and testing sets.
- Build and train a Multiple Linear Regression model.
- Predict sales using the trained model.
- Compare actual sales with predicted sales.
- Evaluate model performance using MAE and R² Score.
- Visualize actual and predicted sales.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Dataset

**Dataset Name:** Sample Superstore Dataset

The dataset contains retail sales information used for building and evaluating the regression model.

### Selected Variables

| Variable | Description |
|---|---|
| Quantity | Number of products purchased |
| Discount | Discount applied to the products |
| Profit | Profit earned from sales |
| Sales | Target variable to be predicted |

## Project Workflow

### 1. Data Loading
Imported the Sample Superstore CSV dataset using Pandas.

### 2. Data Exploration
Examined the dataset using:
- `head()` to display the first few records.
- `info()` to inspect column information and data types.
- `shape` to identify the number of rows and columns.
- `columns` to display column names.
- `dtypes` to inspect data types.
- `isnull().sum()` to check missing values.

### 3. Feature Selection
Selected three independent variables:
- Quantity
- Discount
- Profit

Selected Sales as the dependent variable (target).

### 4. Train-Test Splitting
Divided the dataset into:
- 80% Training Data
- 20% Testing Data

Used `random_state=42` to maintain reproducibility.

### 5. Model Building
Imported and initialized the `LinearRegression()` algorithm from Scikit-learn.

### 6. Model Training
Trained the Multiple Linear Regression model using the training dataset with `model.fit()`.

### 7. Sales Prediction
Used the trained model to predict sales values for the testing dataset.

### 8. Actual vs Predicted Comparison
Created a comparison between actual sales values and predicted sales values using a Pandas DataFrame.

### 9. Model Evaluation
Evaluated the regression model using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales values.
- **R² Score:** Measures how well the model explains the variation in sales.

### 10. Data Visualization
Used Matplotlib to visualize actual sales and predicted sales.

The graph displays actual sales values as a scatter plot and predicted sales values as a line plot against Quantity.

## Machine Learning Algorithm

**Multiple Linear Regression**

The model uses the following mathematical equation:

Sales = β₀ + β₁(Quantity) + β₂(Discount) + β₃(Profit)

Where:
- β₀ represents the intercept.
- β₁ represents the coefficient of Quantity.
- β₂ represents the coefficient of Discount.
- β₃ represents the coefficient of Profit.

## How to Run the Project

1. Clone this repository:

   `git clone <repository-url>`

2. Navigate to the project directory.

3. Install the required libraries:

   `pip install pandas scikit-learn matplotlib jupyter`

4. Make sure the `Sample - Superstore.csv` dataset is available in the project directory.

5. Open the Jupyter Notebook:

   `jupyter notebook`

6. Open `MLR.ipynb`.

7. Run all cells sequentially to execute the project.

## Project Outcome

The project successfully demonstrates the implementation of Multiple Linear Regression for sales prediction.

It performs dataset exploration, feature selection, model training, sales prediction, actual-versus-predicted comparison, performance evaluation, and graphical visualization.

The project provides a basic understanding of how machine learning regression techniques can be applied to retail sales data.

## Conclusion

This project demonstrates the use of Multiple Linear Regression in predicting retail sales based on Quantity, Discount, and Profit. By training and evaluating the model, it provides practical experience in data preprocessing, machine learning model development, prediction, and visualization using Python.

## Author

Mythili K
