# Oasis Infobyte – Data Science Internship Projects

This repository contains three projects selected from the **Oasis Infobyte Data Science track**:

1. [Task 1 - Iris Flower Classification](DataScience-Task1-IrisFlowerClassification/README.md)
2. [Task 2 - Unemployment Analysis with Python](DataScience-Task2-UnemploymentAnalysis/README.md)
3. [Task 5 - Sales Prediction Using Python](DataScience-Task5-SalesPrediction/README.md)

Each project is developed in Python using Jupyter Notebook and focuses on data exploration, visualization, and applying appropriate machine learning or analytical techniques.

---

## Repository Structure

```text
OIBSIP/
|-- DataScience-Task1-IrisFlowerClassification/
|   |-- images/
|   |-- notebook/Task1_Iris_Flower_Classification.ipynb
|   |-- README.md
|   `-- requirements.txt
|-- DataScience-Task2-UnemploymentAnalysis/
|   |-- data/Unemployment_in_India.csv
|   |-- images/
|   |-- notebook/Unemployment_Analysis.ipynb
|   |-- README.md
|   `-- requirements.txt
`-- DataScience-Task5-SalesPrediction/
    |-- data/Advertising.csv
    |-- images/
    |-- notebook/sales_prediction.ipynb
    |-- README.md
    `-- requirements.txt
```

---

# Task 1 – Iris Flower Classification

## Objective

Build a machine learning classification model that predicts the species of an Iris flower—Setosa, Versicolor, or Virginica—based on its physical measurements.

## Tech Stack

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Project Workflow

1. Load the Iris dataset using `sklearn.datasets.load_iris()`.
2. Inspect the dataset structure, dimensions, data types, missing values, and descriptive statistics.
3. Perform exploratory data analysis (EDA).
4. Visualize feature distributions and relationships using pairplots or scatter plots, and boxplots.
5. Discuss which features are most useful for distinguishing the three species.
6. Split the dataset into training and testing sets, typically using an 80/20 split.
7. Train at least two classification algorithms, such as Logistic Regression, K-Nearest Neighbors, Decision Tree, or Random Forest.
8. Evaluate the models using accuracy, confusion matrices, and classification reports containing precision, recall, and F1-score.
9. Identify the best-performing model and justify the choice based on evaluation results.

## Expected Outcome

A documented Jupyter Notebook containing the data exploration, visualizations, trained classifiers, evaluation results, and a conclusion identifying the best-performing model.

---

# Task 2 – Unemployment Analysis with Python

## Objective

Analyze unemployment data to identify regional and temporal trends, with particular attention to the impact of the COVID-19 pandemic on unemployment rates in India.

## Tech Stack

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset is included at `DataScience-Task2-UnemploymentAnalysis/data/Unemployment_in_India.csv`. See that project README for details.

## Project Workflow

1. Load the dataset and inspect its dimensions, column types, and missing values.
2. Convert date columns to an appropriate datetime format and correct data types where necessary.
3. Calculate and visualize average unemployment rates by region.
4. Analyze month-wise unemployment trends.
5. Create a time-series line chart showing unemployment rates over time for at least three major states or regions.
6. Create a bar chart showing the ten states with the highest average unemployment rates.
7. Create a heatmap to examine correlations between unemployment rate, employment rate, and labour participation rate.
8. Compare pre-COVID and post-COVID unemployment rates by splitting the data by date and calculating the average rate for each period.
9. Add written observations after each visualization.
10. Summarize the main findings in a conclusion.

## Expected Outcome

A clean, commented Jupyter Notebook with regional and temporal analysis, the required visualizations, a pre-COVID/post-COVID comparison, and written observations explaining the findings.

---

# Task 5 – Sales Prediction Using Python

## Objective

Build regression models to predict product sales based on advertising expenditure across three media channels: TV, Radio, and Newspaper.

## Tech Stack

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Dataset

The project uses the advertising dataset containing the following variables:

| Feature | Description |
|---|---|
| TV Ad Budget ($) | Advertising expenditure on TV |
| Radio Ad Budget ($) | Advertising expenditure on Radio |
| Newspaper Ad Budget ($) | Advertising expenditure on Newspaper |
| Sales ($) | Product sales (target variable) |

The dataset is included at `DataScience-Task5-SalesPrediction/data/Advertising.csv`. See that project README for details.

## Project Workflow

1. Load the dataset and inspect its structure.
2. Check for missing values and duplicated rows.
3. Generate descriptive statistics.
4. Explore feature distributions and relationships using a pairplot.
5. Create individual scatter plots for Sales versus TV, Radio, and Newspaper advertising expenditure.
6. Generate a correlation matrix heatmap.
7. Perform outlier analysis using boxplots.
8. Separate the independent variables (TV, Radio, Newspaper) from the target variable (Sales).
9. Split the data into training and testing sets.
10. Train a Linear Regression model as the baseline.
11. Train at least one additional regression model, such as Random Forest Regressor or Polynomial Regression.
12. Evaluate the models using:
    - Mean Absolute Error (MAE)
    - Root Mean Squared Error (RMSE)
    - R² score
13. Create a residual plot for the best-performing model and examine whether errors show patterns.
14. Interpret which advertising channel has the greatest impact on sales using regression coefficients or feature importance.
15. Summarize the results and identify the best-performing model.

## Dataset Inspection

The current dataset inspection shows:

- 200 observations.
- 4 numerical columns.
- All columns use the `float64` data type.
- No missing values were detected.
- No duplicated rows were detected.

The descriptive statistics and visualizations should be used to support the final interpretation. Do not assume that a visual relationship proves causation.

## Expected Outcome

A clean, well-commented Jupyter Notebook that explores the advertising dataset, compares regression models, evaluates prediction performance, and interprets the relationship between advertising channels and sales.

---

## Installation and Setup

Each project has its own `requirements.txt`. From the project folder you want to run, install its dependencies and start Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open that project's notebook and run the cells in order. The Iris dataset comes with scikit-learn; the datasets for Tasks 2 and 5 are included in their project folders.

## Running the Projects

1. Clone or download this repository.
2. Choose a project folder and install its dependencies from that folder's `requirements.txt`.
3. Open the notebook listed in that project's README in Jupyter Notebook or JupyterLab.
4. Run the notebook cells in order. The required datasets are included in the repository or provided by scikit-learn.

## Submission Checklist

- [ ] Complete the selected task notebook.
- [ ] Include data sources and attribution where applicable.
- [ ] Include relevant visualizations and saved outputs in the `images/` folder.
- [ ] Add Markdown explanations and observations throughout each notebook.
- [ ] Ensure the notebook runs without errors.
- [ ] Push the projects to the required public GitHub repository, `OIBSIP`.
- [ ] Follow the required folder naming convention: `OIBSIP/DataScience-Task[number]-[ProjectName]/`.
- [ ] Record a demo video beginning with a 2-second title card showing full name, assigned track, and task title.
- [ ] Publish the demo video on LinkedIn, tag Oasis Infobyte, and include `#oasisinfobyte` and relevant hashtags.
- [ ] Leave substantive comments on at least two other interns' LinkedIn demo videos.
- [ ] Submit the GitHub repository link through the official task submission form.

---

## Acknowledgement

These projects are completed as part of the **Oasis Infobyte Data Science Internship Program**. The project objectives, required features, and submission workflow are based on the provided Oasis Infobyte SIP Task List.
