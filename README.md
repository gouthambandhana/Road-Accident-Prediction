# PROJECT TITLE
Road Accident Analysis & Severity Prediction Using Machine Learning

# OBJECTIVE:

The objective of this project is to analyze road accident data to identify key patterns and risk factors, and to build machine learning models that can predict accident severity and alcohol involvement. The project aims to support road safety awareness and data-driven traffic planning.

# DATASET DESCRIPTION

The dataset consists of 3000 accident records with 22 features, including:
1.State Name
2.City Name
3.Year, Month, Day of Week, Time of Day
4.Accident Severity
5.Number of Vehicles Involved
6.Vehicle Type Involved
7.Number of Casualties & Fatalities
8.Weather Conditions
9.Road Type & Road Condition
10.Speed Limit
11.Driver Age, Gender & License Status
12.Alcohol Involvement
13.Accident Location Details

# PROJECT STEPS

# 1.Data Cleaning

-Handled missing values
-Removed duplicate records
-Standardized categorical columns
-Fixed incorrect data types
-Removed outliers using IQR method

# 2. Exploratory Data Analysis (EDA)

-Accidents by year, month, state, and city
-Severity distribution
-Weather and road condition impact
-Time-based accident frequency (peak hours)
-Vehicle type analysis
-Alcohol involvement patterns
-Correlation heatmaps

# 3. Feature Engineering

-Converted time into hour format
-Encoded categorical variables
-Scaled numerical features

# 4. Machine Learning

-Data split into training and testing sets
-Models trained and evaluated using performance metrics

# Models Used

-Logistic Regression – Baseline classification model
-Random Forest Classifier – Advanced model for better accuracy

# Results

-Random Forest outperformed Logistic Regression in all evaluation metrics
-Key factors affecting accidents include Time of Day, Alcohol Involvement,     Weather Conditions, Speed Limit, and Vehicle Type
-The model successfully predicts accident severity with good accuracy
-The analysis provides valuable insights for improving road safety measures

# Technologies Used

-Python
-Google Colab
-Pandas, NumPy
-Matplotlib, Seaborn
-Scikit-learn
-GitHub

# How to Use

1.Open the notebook file (.ipynb)
2.Upload the dataset (.csv)
3.Run all the cells step by step

View graphs, model results, and predictions
