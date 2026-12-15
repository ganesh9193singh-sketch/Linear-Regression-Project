# Practice Set — Advertising Sales Prediction

**Level:** Beginner  
**Topic:** Linear Regression with multiple input features  
**Dataset:** Advertising.csv (200 observations)

## Purpose
This is the first existing machine-learning exercise in this repository. It uses advertising expenditure on TV, radio, and newspaper to study how those inputs are associated with product sales.

## What is inside
- `notebooks/Ganesh_Singh_Linear_Regression.ipynb` — the original guided Jupyter notebook.
- `data/Advertising.csv` — the dataset used by the notebook.
- `README.md` — this guide.

## Learning topics
1. Load and inspect a CSV dataset.
2. Understand rows, columns, data types, and summary statistics.
3. Check missing values and inspect unusual observations.
4. Visualize relationships between advertising channels and sales.
5. Prepare independent variables (X) and target (y).
6. Train and evaluate Linear Regression models.
7. Interpret coefficients and compare prediction errors.

## Run this practice
From the repository root, install the project libraries:

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter or VS Code. The notebook and CSV are stored together under this practice folder, so its data-loading path is adjusted to `../data/Advertising.csv`.

## Important learning note
The dataset is observational. A relationship between advertising spend and sales does not, by itself, prove that advertising caused a change in sales. Treat the model as a learning exercise, not a business guarantee.

---
**Practice Set** is the earlier Advertising Sales Prediction exercise. Continue with **Practice Set 1** for the separate Simple Linear Regression salary exercise.
