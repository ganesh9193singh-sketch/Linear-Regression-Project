# Advertising Sales Prediction — Linear Regression

A beginner-friendly end-to-end machine learning project that uses **Linear Regression** to study how advertising expenditure across TV, radio, and newspaper channels is associated with product sales.

## Project objective

Build and evaluate a regression model that predicts sales from advertising spend, understand the model coefficients, and compare whether using all three advertising channels performs better than using TV and radio only.

> This is an educational analysis of an observational dataset. Correlation and model predictions do not prove that advertising spend causes sales to change.

## Repository contents

| File | Description |
|---|---|
| `Ganesh_Singh_Linear_Regression.ipynb` | Main Jupyter Notebook with data exploration, visualisation, model training, prediction, evaluation, and residual analysis |
| `Advertising.csv` | Dataset used by the notebook |
| `requirements.txt` | Python libraries required to run the project |
| `.gitignore` | Excludes temporary files and local environments |

## Dataset

- **Rows:** 200 observations
- **Input features:** `TV`, `radio`, `newspaper`
- **Target:** `sales`
- The notebook reads the first CSV column as the row index.

## Tools and libraries

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook

## What the notebook covers

1. Import the dataset and inspect its structure.
2. Check data types, summary statistics, missing values, and possible outliers.
3. Explore relationships using boxplots, pairplots, histograms, and a correlation heatmap.
4. Split the data into training and testing sets (70% / 30%).
5. Train a Linear Regression model and interpret its intercept and coefficients.
6. Generate predictions and evaluate them using MAE, MSE, RMSE, and R².
7. Review actual-vs-predicted and residual plots.
8. Compare a model using all three features with a model using TV and radio only.

## Run the project

### 1. Clone the repository

```bash
git clone https://github.com/ganesh9193singh-sketch/Linear-Regression-Project.git
cd Linear-Regression-Project
```

### 2. Install dependencies

It is recommended to use a virtual environment.

```bash
python -m venv .venv
```

Activate it:

- Windows: `.venv\\Scripts\\activate`
- macOS / Linux: `source .venv/bin/activate`

Then install the required libraries:

```bash
pip install -r requirements.txt
```

### 3. Launch the notebook

```bash
jupyter notebook
```

Open `Ganesh_Singh_Linear_Regression.ipynb` and run the cells from top to bottom. Keep `Advertising.csv` in the same folder as the notebook.

## Author

**Ganesh Singh**

---
*Created as a learning and portfolio project.*


## Machine Learning Practice Sets

- [Practice Set 1 — Simple Linear Regression](Practice_Set_1/README.md): salary prediction, data checks, visualization, train/test split, model fitting, prediction, R-squared, MAE, MSE, RMSE, and residual diagnostics.
