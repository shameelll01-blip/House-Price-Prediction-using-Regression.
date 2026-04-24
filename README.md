# House Price Prediction using Regression 

This project focuses on predicting house prices using machine learning regression techniques. The model is trained on a real-world housing dataset and evaluates multiple algorithms to identify the most accurate approach.

#### Objective

The goal of this project is to:

Apply regression algorithms to predict continuous values
Analyze relationships between housing features and price
Compare model performance using evaluation metrics
#### Dataset
Source: Kaggle House Sales Dataset
Link: https://www.kaggle.com/datasets/harlfoxem/housesalesprediction
#### Features Include:
Bedrooms
Bathrooms
Square footage (living area)
Floors
Location-related features
#### Target Variable:
price (House Price)
#### Methodology
🔹 1. Data Preprocessing
Loaded dataset using Pandas
Checked for missing values (none found)
Removed unnecessary columns (id, date)
Applied feature scaling using StandardScaler
Detected outliers using boxplots
🔹 2. Exploratory Data Analysis (EDA)
Histogram: Analyzed distribution of house prices
Scatter Plot: Studied relationships (e.g., area vs price)
Boxplot: Identified outliers
Correlation Analysis: Determined key influencing features
🔹 3. Model Building

The following regression models were implemented:

#### Linear Regression
Establishes a linear relationship between features and target
Serves as a baseline model
#### Decision Tree Regressor
Splits data based on decision rules
Captures non-linear patterns
####Random Forest Regressor
Ensemble of multiple decision trees
Improves accuracy and reduces overfitting
 Model Evaluation
#### Metrics Used:
Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score
#### Results Summary:
Model	Performance
Linear Regression	Moderate
Decision Tree	Good
Random Forest	Best

#### Best Performing Model: Random Forest Regressor

#### Prediction on Unseen Data
Used test dataset as unseen data
Applied same preprocessing pipeline
Model successfully predicted house prices
Compared predicted values with actual values
#### Key Insights
House price is strongly influenced by living area (sqft_living)
Number of bathrooms and bedrooms also affect price
Ensemble methods like Random Forest provide superior performance
#### Tech Stack
Python
Pandas & NumPy
Matplotlib & Seaborn
Scikit-learn

## Conclusion

This project demonstrates that machine learning regression models can effectively predict house prices. Among all models tested, Random Forest Regressor achieved the best performance, making it the most suitable model for this dataset.
