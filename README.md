# SDG 8 — Decent Work and Economic Growth (DSV Project)

This project applies 11 Data Science and Visualization experiments to two SDG 8 datasets.

## Dataset files

- `sdg08_employment_and_decent_work.csv` — employment indicators.
- `sdg08_economic_growth_and_productivity.csv` — economic indicators.
- `sdg08_merged_dataset.csv` — merged dataset (20 rows, 13 columns).

## Notebook

Open **[SDG08_DSV_Experiments_1_to_11_With_Outputs.ipynb](SDG08_DSV_Experiments_1_to_11_With_Outputs.ipynb)** in Jupyter Notebook or Google Colab.

The notebook covers:
1. Descriptive statistics
2. Data cleaning and preprocessing
3. Filtering, grouping, and aggregation
4. Line chart and trend comparison
5. GridSpec dashboard
6. Scatter plot, bubble plot, and correlation
7. Boxplot and violin plot
8. Heatmap, pairplot, and KDE
9. Barplot and country comparison
10. Folium interactive map
11. Final project summary and CSV export

## Setup

Install the required packages:

```bash
pip install -r requirements.txt
```

Keep the two source CSV files in the same folder as the notebook before running it. The notebook creates `SDG08_Interactive_Map.html` and `sdg08_merged_cleaned.csv`.

## Important data-quality note

The repository's SDG 8 records are **illustrative sample data created for learning and visualization practice**. They are not verified official ILO or World Bank observations. Do not use the values as empirical evidence or cite them as official country statistics. For research or policy conclusions, replace them with documented official data and record source URLs, indicator codes, retrieval dates, and licensing.
