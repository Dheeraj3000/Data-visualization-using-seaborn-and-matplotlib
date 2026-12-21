# Titanic Data Visualization with Seaborn & Matplotlib

Exploratory data visualization notebook built on top of the cleaned Kaggle Titanic dataset (`titanic_cleaned.csv`), using Seaborn and Matplotlib to examine survival patterns, feature distributions, and correlations.

## Upstream Data Source
This repository intentionally does not duplicate the CSV. Generate or grab `titanic_cleaned.csv` from the upstream cleaning repo:
- `Data-cleaning-using-python-and-pandas`

## Repository Contents
- `titanic_eda_visualizations.ipynb` — Multi-cell Seaborn & Matplotlib EDA notebook
- `figures/` *(optional)* — Exported PNG charts for quick preview
- `README.md`

## Visualizations Included
- **Overall Survival Count:** Class balance across the 891 rows
- **Survival Rate by Sex & Passenger Class:** Demographic and socioeconomic gaps
- **Age Distribution by Survival:** Density and KDE comparison on imputed ages
- **Raw vs. Log-Transformed Fare:** Before/after view of right-tail compression (`fare_raw` vs. `fare_log1p`)
- **Survival Rate by Title & Deck:** Extracted signal breakdowns (noting small-sample noise)
- **Family Size vs. Survival Rate:** Point-plot trend across `family_size`
- **Numeric Correlation Heatmap:** Pairwise relationships excluding `passengerid`

## How to Run (Colab)
1. Download `titanic_cleaned.csv` from `Data-cleaning-using-python-and-pandas`.
2. Open `titanic_eda_visualizations.ipynb` in Google Colab and upload `titanic_cleaned.csv` to the **Files** sidebar.
3. Run all cells in order.
