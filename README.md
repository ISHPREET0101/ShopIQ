# ShopIQ
🛍️ ShopIQ — E-Commerce Purchase Intention Predictor

A machine learning project that predicts whether an online shopper will complete a purchase, built using a Decision Tree classifier on the ShopSmart e-commerce dataset.


📌 Overview

Online retailers lose revenue when visitors browse without buying. ShopSmart tackles this by analyzing user session data to predict purchase intent — helping businesses identify high-intent visitors and optimize conversion strategies.


🚀 Features


Exploratory data analysis (EDA) on e-commerce session data
Label encoding and one-hot encoding for categorical features
Decision Tree classification with configurable depth
Model evaluation using Accuracy, F1 Score, and Confusion Matrix



🗂️ Project Structure

ShopSmart/
├── shop_smart.ipynb          # Main Jupyter Notebook
├── shop_smart_ecommerce.csv  # Dataset (required)
└── README.md


📊 Dataset

The project uses shop_smart_ecommerce.csv, which contains user session features such as:

FeatureDescriptionVisitorTypeReturning visitor, new visitor, or otherWeekendWhether the session occurred on a weekendMonthMonth of the sessionRevenueTarget variable — whether a purchase was made (True/False)


Place the CSV file in the same directory as the notebook before running.




🛠️ Tech Stack


Python 3
pandas — data loading and manipulation
scikit-learn — preprocessing, model training, and evaluation
seaborn / matplotlib — visualization



🧠 Model Pipeline

Raw Data
   │
   ▼
Label Encode (VisitorType, Weekend, Revenue)
   │
   ▼
One-Hot Encode (Month)
   │
   ▼
Train/Test Split (80/20, random_state=42)
   │
   ▼
Decision Tree Classifier (max_depth=6)
   │
   ▼
Evaluation: Accuracy · F1 Score · Confusion Matrix


📈 Results

MetricValueAccuracy(run notebook to see)F1 Score(run notebook to see)

The confusion matrix is visualized as a heatmap using seaborn.
