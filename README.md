# Credit Card Fraud Detection

This project aims to detect fraudulent credit card transactions using machine learning techniques. The dataset used is highly imbalanced, requiring special handling for sampling and evaluation to ensure accurate fraud detection.

## Project Overview

The main objective of this project is to build a reliable classification model that can identify fraudulent transactions among credit card data. Fraudulent activities represent a small fraction of total transactions, making this an imbalanced classification problem.

**Key Steps Included:**
- Exploratory Data Analysis (EDA)
- Balancing the dataset using random undersampling
- Model building with Logistic Regression
- Performance evaluation through accuracy metrics

## Dataset

**Source:** [Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)  

**Total Samples:** 284,807  

**Features:** 30 numerical features (V1–V28, Time, Amount)  

**Class Labels:**
- `0`: Legitimate transactions (majority class)  
- `1`: Fraudulent transactions (minority class, 0.17%)  

## Data Preprocessing

- Checked for missing values — none found.  
- Analyzed class distribution:
  - Class 0: 284,315
  - Class 1: 492  
- Applied **undersampling** to create a balanced dataset:
  - 492 legitimate samples randomly selected to match the 492 fraud cases  
- **Final dataset size:** 984 transactions

## Model Training

**Model Chosen:** Logistic Regression  

**Train-Test Split:** 80-20 with stratified sampling  

**Evaluation Metrics:**

| Metric             | Score   |
|-------------------|---------|
| Training Accuracy  | 0.9498  |
| Testing Accuracy   | 0.9146  |

The logistic regression model showed promising results, with high accuracy on both training and test sets. Because of the balanced dataset, the model effectively distinguishes between legitimate and fraudulent transactions.

## Technologies Used

- Python
- pandas  
- numpy  
- scikit-learn
