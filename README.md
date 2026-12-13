# 🏠 House Price Prediction App

A Machine Learning web application that predicts house prices based on property details such as location, size, number of bedrooms, furnishing status, and amenities.

## 🚀 Live Demo

[Click here to try the House Price Prediction App](https://housepriceprediction---app-hqxdhmaurk6qbnpyembxxj.streamlit.app/)

## 📌 Project Overview

The goal of this project is to develop a machine learning model that estimates house prices using property-related features.

The trained model is integrated into an interactive web application built using Streamlit and deployed using Streamlit Community Cloud.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Linear Regression
- Streamlit
- Joblib
- GitHub

## 📊 Machine Learning Workflow

1. Data Collection
2. Exploratory Data Analysis (EDA)
3. Data Visualization
4. Data Preprocessing
5. One-Hot Encoding
6. Train-Test Split
7. Linear Regression Model Training
8. Model Evaluation
9. Model Saving using Joblib
10. Prediction on New Data
11. Streamlit Web Application Development
12. Cloud Deployment

## 📈 Model Evaluation

The Linear Regression model achieved the following results:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 14.87 lakh |
| R² Score | 0.9506 |

The R² score indicates that the model explains approximately 95.06% of the variation in the test dataset.

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── app.py
├── House_price_model.pkl
├── requirements.txt
├── Indian_House_Price_Dataset.csv
└── README.md
```

## ▶️ Run Locally

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd House_Price_Prediction
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the application:

```bash
streamlit run app.py
```

## 🎯 Project Outcome

Successfully developed and deployed an end-to-end Machine Learning application that predicts house prices using Linear Regression and provides an interactive user interface through Streamlit.

## 👩‍💻 Author

Created as my first Machine Learning project while learning Artificial Intelligence and Machine Learning.
