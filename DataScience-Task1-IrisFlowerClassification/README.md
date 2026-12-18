# Iris Flower Classification

This project uses measurements of iris flowers to compare several classifiers for predicting species.

## Dataset

The notebook loads the Iris dataset included with scikit-learn, so no separate dataset download is needed. It has 150 observations, four measurement features, and three species: Setosa, Versicolor, and Virginica. Each species has 50 observations. The notebook keeps the one duplicate row present in the dataset.

The features are sepal length, sepal width, petal length, and petal width. The target is the flower species.

## Analysis

The notebook:

- Checks the dataset shape, data types, missing values, duplicate rows, and class balance
- Uses pair plots, box plots, and a correlation heatmap to explore the measurements
- Compares feature separation across species using an ANOVA F-statistic
- Trains Logistic Regression, K-Nearest Neighbours, Decision Tree, and Random Forest classifiers
- Evaluates the models on a stratified 80/20 train/test split and with five-fold cross-validation
- Compares Logistic Regression using all four measurements, petal measurements only, and sepal measurements only

### Results

Three models tied for the highest five-fold cross-validation accuracy at 0.973. K-Nearest Neighbours scored 1.000 on the 30-item test set, while Logistic Regression and Decision Tree scored 0.967. The notebook selects Logistic Regression as the best model because it ties for the top cross-validation score and is straightforward to interpret.

In the feature comparison, Logistic Regression averaged 0.973 with all four measurements, 0.960 with petal measurements alone, and 0.813 with sepal measurements alone. Petal length and width provide most of the separation between species.

These scores are specific to this small dataset and split. A single test set of 30 flowers is sensitive to individual predictions, so cross-validation is also reported.

## Run the notebook

From this project directory, create a virtual environment and install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start Jupyter and open `notebook/Task1_Iris_Flower_Classification.ipynb`:

```powershell
jupyter notebook
```

## Visualizations

The notebook saves each chart in `images/` and also displays it inline.

### Pair plot

![Iris measurements by species](images/iris_pairplot.png)

The diagonal shows each measurement's distribution; the other panels show relationships between measurements. Petal features distinguish Setosa most clearly.

### Feature ranges

![Boxplots of iris measurements by species](images/iris_boxplots_by_species.png)

Petal length and width have the clearest separation between species. Sepal measurements overlap more.

### Feature correlation

![Correlation heatmap for iris measurements](images/iris_feature_correlation.png)

Petal length and width have a strong positive correlation, about 0.96.

### Classifier errors

![Confusion matrices for the four classifiers](images/iris_confusion_matrices.png)

The diagonal cells are correct test predictions; off-diagonal cells show which species were confused.

### Model accuracy

![Test and cross-validation accuracy by model](images/iris_model_accuracy_comparison.png)

This compares test-set accuracy with the mean five-fold cross-validation accuracy. The cross-validation scores help put the single test split in context.

## Project structure

```text
DataScience-Task1-IrisFlowerClassification/
├── images/
│   ├── iris_boxplots_by_species.png
│   ├── iris_confusion_matrices.png
│   ├── iris_feature_correlation.png
│   ├── iris_model_accuracy_comparison.png
│   └── iris_pairplot.png
├── notebook/
│   └── Task1_Iris_Flower_Classification.ipynb
├── requirements.txt
└── README.md
```

## Libraries

- NumPy
- pandas
- Matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook
