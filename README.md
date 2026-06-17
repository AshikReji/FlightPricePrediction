## Flight Ticket Price Prediction
Overview

This project focuses on predicting airline ticket prices using Machine Learning. The model analyzes various flight-related factors such as airline, source, destination, journey date, departure time, arrival time, duration, and number of stops to estimate ticket prices accurately.

The objective is to help travelers and businesses make informed decisions by forecasting flight fares based on historical booking data.

Problem Statement

Airline ticket prices fluctuate based on several factors, making it difficult for customers to determine the best time to book flights. This project aims to develop a machine learning model capable of predicting flight prices using historical flight information.

Dataset

The dataset contains flight booking information with features such as:

Airline
Source
Destination
Date of Journey
Departure Time
Arrival Time
Duration
Total Stops
Additional Information
Ticket Price (Target Variable)
Project Workflow
1. Data Collection
Imported airline booking dataset using Pandas.
Examined dataset structure, data types, and missing values.
2. Exploratory Data Analysis (EDA)
Analyzed price distribution.
Identified relationships between ticket price and airlines.
Compared ticket prices across routes.
Visualized price trends using Seaborn and Matplotlib.
3. Data Preprocessing
Handled missing values.
Converted date and time columns into numerical features.
Extracted:
Journey Day
Journey Month
Departure Hour
Departure Minute
Arrival Hour
Arrival Minute
Converted flight duration into total minutes.
Encoded categorical variables using suitable encoding techniques.
4. Feature Engineering

Created new features from raw flight data:

Journey Day
Journey Month
Total Duration (Minutes)
Departure Hour
Arrival Hour
Number of Stops
5. Model Development

Built an end-to-end Scikit-learn pipeline incorporating:

Data preprocessing
Feature transformation
Model training

Algorithms evaluated:

Linear Regression
Random Forest Regressor
XGBoost Regressor
6. Hyperparameter Tuning

Applied:

GridSearchCV
Cross Validation

to identify optimal model parameters and improve generalization performance.

7. Model Evaluation

Evaluation Metrics:

R² Score
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
Results
Test R² Score: 0.80
MAE: ~1187
RMSE: ~2009

The model successfully captured important pricing patterns and achieved strong predictive performance on unseen data.

Deployment

The trained model was serialized using Joblib and deployed through a Flask REST API for real-time fare prediction.

Users can provide flight details and receive instant ticket price estimates.

Tech Stack
Programming Language
Python
Libraries
Pandas
NumPy
Scikit-learn
XGBoost
Joblib
Visualization
Matplotlib
Seaborn
Deployment
Flask API
Key Skills Demonstrated
Data Cleaning
Exploratory Data Analysis (EDA)
Feature Engineering
Machine Learning Pipelines
Hyperparameter Tuning
Model Evaluation
Regression Modeling
API Development
Model Deployment
Future Improvements
Incorporate real-time airline pricing data.
Experiment with advanced boosting techniques.
Deploy using Docker and Cloud Platforms.
Develop a web interface for user interaction.
Integrate automated model retraining pipelines.
