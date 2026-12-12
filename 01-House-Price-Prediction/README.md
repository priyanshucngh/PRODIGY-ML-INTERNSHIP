House Price Prediction using Linear Regression

Prodigy InfoTech – Machine Learning Internship

Task 1: House Price Prediction

Project Overview

This project implements a Machine Learning model using Linear Regression to predict house sale prices based on selected property features.

Dataset

The project uses the Kaggle House Prices dataset containing 1,460 records and 81 columns.

Features Used

- "GrLivArea": Above-ground living area (sq. ft.)
- "BedroomAbvGr": Number of bedrooms
- "Bathrooms": Derived from full and half bathrooms

Target Variable: "SalePrice"

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

Model Development

1. Dataset loading and exploration
2. Feature selection and preprocessing
3. Missing value handling using median imputation
4. Train-test split (80:20)
5. Linear Regression model training
6. Model evaluation and visualization

Model Performance

Evaluation Metric| Result
MAE| $36,569.64
RMSE| $53,371.56
R² Score| 0.6286

Sample Prediction

For a house with:

- Living Area: 1,800 sq. ft.
- Bedrooms: 3
- Bathrooms: 2

Predicted Sale Price: $212,238.81

Project Structure

01-House-Price-Prediction/
├── README.md
├── Task_01_House_Price_Prediction.ipynb
├── requirements.txt
├── data/
│   └── train.csv
└── outputs/
    ├── linear_regression_model.joblib
    ├── metrics.json
    ├── model_coefficients.csv
    ├── actual_vs_predicted.png
    ├── residual_plot.png
    └── sample_prediction.txt

Future Improvements

- Experiment with advanced regression algorithms.
- Perform feature engineering.
- Apply cross-validation and hyperparameter tuning.
- Improve prediction accuracy.

---

Internship: Prodigy InfoTech
Domain: Machine Learning
