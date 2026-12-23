# CV-Lab11
# Lab 11: Regression Algorithms for House Price Prediction

**Name:** Amna Ali

This lab solves one house price prediction problem with six algorithms and compares them.

- Linear Regression
- Decision Tree
- Random Forest
- Neural Network
- XGBoost
- K-Nearest Neighbors

## Dataset

California Housing (20,640 rows, 8 features), loaded through scikit-learn. The target is the median house value in units of $100,000.

## Method

- Same 80:20 train/test split for every model (random seed 42)
- Features standardised for Linear Regression, Neural Network and KNN
- Metrics: MAE, MSE, RMSE and R²

## Results

The comparison table and best model are in [results/results.md](results/results.md).

![Actual vs predicted](results/actual_vs_predicted.png)

## How to run

```bash
pip install numpy pandas matplotlib scikit-learn xgboost jupyter
jupyter notebook Lab_11_Regression.ipynb
```

Run all cells.
