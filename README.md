# VortexTech AI & ML Internship — Week 1

## Data Cleaning and Exploratory Analysis

This project loads the Titanic passenger dataset, cleans it, and performs exploratory data analysis using Python and Pandas.

## What This Project Does

- Loads the Titanic dataset (891 rows, 12 columns) using Pandas
- Identifies missing values, duplicate rows, and incorrect data types
- Cleans the dataset:
  - Fills missing `Age` values with the median
  - Drops the `Cabin` column (77% missing — too sparse to reliably fill)
  - Fills missing `Embarked` values with the mode
  - Converts `Survived` and `Pclass` to categorical data types
- Produces summary statistics (mean, median, value counts, etc.)
- Creates two visualizations:
  - A histogram of passenger age distribution
  - A bar chart of survival rate by passenger class

## Key Findings

- Passengers were mostly aged 20–40
- Survival rate dropped sharply by class: 1st class passengers survived at roughly double the rate of 3rd class passengers

## How to Run

1. Install the required libraries:


2. Launch Jupyter Notebook:

3. Open `titanic_analysis.ipynb` and run all cells (**Kernel → Restart & Run All**)

## Files

- `titanic_analysis.ipynb` — the main analysis notebook
- `titanic.csv` — the dataset used
- `README.md` — this file