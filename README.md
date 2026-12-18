# Bidisha-Hore-
# Linear Regression: Predicting Used Car Resale Price

## Project Overview
This project focuses on predicting the resale price of used cars using **Multiple Linear Regression**. The objective is to identify the key factors influencing the resale value of a vehicle and develop a predictive model using Python and Machine Learning techniques.

The model uses various features, including car age, kilometres driven, engine capacity, mileage, fuel type, and showroom price, to estimate the resale price of a used car.

## Objectives
- Predict the resale price of used cars using Linear Regression.
- Identify the major factors affecting car resale value.
- Understand the relationship between vehicle characteristics and resale prices.
- Evaluate the performance and accuracy of the regression model.
- Generate resale price predictions for new car data.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## Dataset Features
The project uses the following independent variables:

- Car Age (Years)
- Kilometres Driven
- Engine Capacity (CC)
- Mileage (KM/L)
- Fuel Type
- Showroom Price (Lakhs)

**Target Variable:** Resale Price (Lakhs)

## Project Workflow
1. **Data Loading:** Imported the Excel dataset using Pandas.
2. **Data Exploration:** Examined data structure, missing values, duplicates, and descriptive statistics.
3. **Data Cleaning:** Removed duplicates, standardised fuel types, handled impossible values, and filled missing values.
4. **Data Visualisation:** Used correlation heatmaps and scatter plots to understand relationships between variables.
5. **Feature Engineering:** Converted categorical fuel-type data into numerical variables using One-Hot Encoding.
6. **Train-Test Split:** Divided the dataset into 80% training data and 20% testing data.
7. **Model Building:** Developed a Multiple Linear Regression model using Scikit-learn.
8. **Model Evaluation:** Evaluated performance using R-squared (R²), Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).
9. **Statistical Analysis:** Used Statsmodels OLS regression to examine coefficients and statistical significance.
10. **Prediction:** Predicted the resale price of a new car using the trained model.

## Key Findings
- The model achieved approximately **97% R-squared on the test dataset**, indicating that it explains around 97% of the variation in used car resale prices.
- Showroom price was identified as the strongest predictor of resale value.
- Car age showed a negative relationship with resale price.
- Mileage was found to be statistically insignificant in the regression analysis.

## Conclusion
This project demonstrates how Multiple Linear Regression can be applied to real-world business problems, particularly in the used car market. By analysing important vehicle characteristics, the model helps estimate resale prices and understand the factors influencing vehicle valuation.

## Skills Demonstrated
Python Programming | Data Cleaning | Exploratory Data Analysis (EDA) | Data Visualisation | Statistical Analysis | Multiple Linear Regression | Machine Learning | Predictive Modelling

---
**Project Type:** Machine Learning / Predictive Analytics  
**Developed by:** Bidisha Hore
