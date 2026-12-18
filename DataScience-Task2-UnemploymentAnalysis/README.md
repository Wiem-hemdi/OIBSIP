# Unemployment Analysis in India

This project explores regional and monthly unemployment trends in India, with a focus on the period around the COVID-19 lockdown.

## Dataset

The analysis uses the bundled `data/Unemployment_in_India.csv` dataset. After removing incomplete and duplicate records, it contains 740 observations for 28 regions, covering May 2019 through June 2020. Records include rural and urban areas.

The dataset includes:

- `Region`: state or union territory
- `Date` and `Frequency`: observation date and reporting frequency
- `Estimated Unemployment Rate (%)`
- `Estimated Employed`: estimated number of people employed
- `Estimated Labour Participation Rate (%)`
- `Area`: rural or urban

The CSV provides an employed headcount, not an employment rate. For the correlation heatmap, the notebook derives an employment-to-population rate:

```text
Employment rate (%) = Labour participation rate (%) * (1 - Unemployment rate (%) / 100)
```

## Analysis

The notebook cleans column names and text values, checks missing and duplicate records, converts dates, and then explores:

- Average unemployment by region and calendar month
- Unemployment trends over time for selected states
- The 10 states with the highest average unemployment
- Correlations between unemployment, employment, and labour participation rates
- Mean rates before and after the 25 March 2020 lockdown date
- A focused comparison of the pre-lockdown period with April-June 2020, plus a monthly trend chart

### Findings

In the focused comparison, the row-level mean unemployment rate was 9.51% through February 2020 and 20.19% in April-June 2020, an increase of 10.68 percentage points. The monthly average peaked at 24.88% in May 2020.

These are descriptive results, not proof that the lockdown alone caused the increase. The dataset ends in June 2020, and monthly observations cannot separate the days before and after the lockdown within March.

## Run the notebook

From this project directory, create a virtual environment and install the required packages:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start Jupyter:

```powershell
jupyter notebook
```

Open `notebook/Unemployment_Analysis.ipynb` and run the cells from top to bottom. The charts are saved in `images/`.

## Charts

![Average unemployment by calendar month](images/average_unemployment_by_month.png)

![Unemployment over time in selected states](images/unemployment_by_state.png)

![Top 10 states by average unemployment](images/top_10_unemployment_states.png)

![Correlation between unemployment, employment, and labour participation](images/unemployment_correlation_heatmap.png)

![Pre- and post-COVID unemployment comparison](images/pre_post_covid_comparison.png)

![Monthly unemployment trend around the lockdown](images/monthly_unemployment_covid_timeline.png)

## Project structure

```text
DataScience-Task2-UnemploymentAnalysis/
├── data/
│   └── Unemployment_in_India.csv
├── images/
├── notebook/
│   └── Unemployment_Analysis.ipynb
├── requirements.txt
└── README.md
```

## Libraries

- Python
- pandas and NumPy
- Matplotlib and seaborn
- Jupyter Notebook
