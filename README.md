# Sales Prediction Analysis

## Abstract

This project investigates how TV, Radio, and Newspaper advertising budgets influence sales. It compares Linear Regression, degree-2 Polynomial Regression, and Random Forest Regression to identify the strongest predictors and the most accurate forecasting model.

## Dataset

The dataset is stored at `data/Advertising.csv`. It contains 200 observations and the following features:

- `TV`: TV advertising budget
- `Radio`: Radio advertising budget
- `Newspaper`: Newspaper advertising budget
- `Sales`: Sales outcome

The data has no missing values or duplicate rows.

## Models

The notebook compares three approaches:

- Linear Regression
- Polynomial Regression with degree 2
- Random Forest Regression

The test set contains 20% of the observations. Models are evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared ($R^2$).

## Results

| Model | MAE | RMSE | R2 |
|---|---:|---:|---:|
| Polynomial (degree 2) | 0.526 | 0.643 | 0.987 |
| Random Forest | 0.629 | 0.758 | 0.982 |
| Linear Regression | 1.461 | 1.782 | 0.899 |

The degree-2 polynomial model is the best-performing model on the held-out test set. TV is the strongest predictor, Radio is the second most influential channel, and Newspaper contributes little predictive information. These findings should be validated on additional data before supporting major marketing decisions.

## Project Structure

```text
DataScience-Task5-SalesPrediction/
├── data/
│   └── Advertising.csv
├── images/
├── notebook/
│   └── sales_prediction.ipynb
├── requirements.txt
└── README.md
```

## Setup

Create and activate a virtual environment, then install the dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Start Jupyter Notebook:

```powershell
jupyter notebook
```

Open `notebook/sales_prediction.ipynb` and run the cells from top to bottom.

## Main Libraries

- NumPy
- pandas
- Matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook
