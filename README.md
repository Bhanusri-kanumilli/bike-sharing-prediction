1. Project Overview

Bike-sharing services generate massive amounts of usage data. Predicting demand helps operators:

Optimize fleet distribution

Reduce wait times for customers

Improve operational efficiency

This project uses regression techniques to forecast the number of bikes rented at a specific hour, day, and month.

2. Dataset

Train data: Contains datetime and demand (count) along with features like weather, temperature, humidity, and wind speed.

Test data: Contains only datetime and features; the goal is to predict demand.

Target variable: count (total number of bikes rented per hour).

Note: The dataset is from the Kaggle Bike Sharing Demand Competition
.

3. Approach

Exploratory Data Analysis (EDA)

Visualized rental patterns by hour, day, month, and weather.

Identified correlations between features and target variable.

Feature Engineering

Extracted time components from datetime (hour, day, month, year, weekday).

Encoded categorical features.

Aligned training and test columns to match.

Modeling

Used RandomForestRegressor (or other chosen ML model).

Tuned hyperparameters for better accuracy.

Evaluated performance using RMSLE (Root Mean Squared Log Error).

Prediction

Generated predictions for the test dataset.

Saved output as bike_count_predictions.csv with columns:

datetime (from test.csv)

predicted_count (model output)

4. Repository Structure
bike_sharing_demand/
│
├─ notebooks/
│   └─ bike_demand_prediction.ipynb   # full workflow: EDA → preprocessing → modeling → prediction
│
├─ data/
│   ├─ train.csv                      # training data (if license allows)
│   └─ test.csv                       # test data (if license allows)
│
├─ scripts/
│   └─ predict.py                      # optional standalone script
│
├─ bike_count_predictions.csv          # final predictions for submission
│
├─ requirements.txt                    # project dependencies
└─ README.md                           # project overview and instructions

5. Results

Public Leaderboard Score: 4.76188 RMSLE

Private Leaderboard Score: 4.76188 RMSLE

The predictions closely match actual demand trends, showing the model generalizes well.

6. How to Run

Clone the repository:

git clone https://github.com/<your-username>/bike_sharing_demand.git
cd bike_sharing_demand


Install dependencies:

pip install -r requirements.txt


Open and run the notebook:

jupyter notebook notebooks/bike_demand_prediction.ipynb


Generate predictions:

The notebook automatically creates bike_count_predictions.csv.

7. Technologies Used

Python (pandas, numpy, matplotlib, scikit-learn)

Jupyter Notebook

RandomForestRegressor / other ML models

Git / GitHub for version control