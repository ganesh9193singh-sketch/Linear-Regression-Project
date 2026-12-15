# Machine Learning Practice Repository

A collection of beginner-friendly machine-learning practice sets. Each practice set has its own folder, notebook, dataset, and learning notes where applicable.

## Practice sets

### 1. [Practice Set — Advertising Sales Prediction](Practice_Set/README.md)
The earlier project in this repository. It explores the relationship between advertising expenditure (TV, radio, and newspaper) and product sales using Linear Regression.

**Inside `Practice_Set/`:**
- `README.md` — purpose, learning topics, and run instructions.
- `data/Advertising.csv` — 200-row advertising dataset.
- `notebooks/Ganesh_Singh_Linear_Regression.ipynb` — original notebook, with its data path updated for the folder structure.

### 2. [Practice Set 1 — Simple Linear Regression (Salary Prediction)](Practice_Set_1/README.md)
A separate beginner exercise using Experience to estimate Salary with Simple Linear Regression.

**Inside `Practice_Set_1/`:**
- `README.md` — learning objectives and run instructions.
- `data/Salary.csv` — 24 observations with Experience and Salary columns.
- `notebooks/01_Simple_Linear_Regression_Salary.ipynb` — step-by-step commented notebook.
- `Exercises.md` — independent practice tasks and viva questions.
- `requirements.txt` — libraries required for this practice set.

## What does “Practice Set” mean?

A **Practice Set** is a self-contained learning exercise: it gives you a dataset, a notebook to work through, and a clear topic to practise. The two folders are separate exercises, not two parts of one dataset. Complete the notebook, understand each step, and then try the questions independently.

## Setup

Install the shared dependencies from the repository root:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open the notebook inside the practice folder you want to study. Each notebook uses a relative path to its own `data/` folder.

## Suggested learning order

1. Complete **Practice Set** to explore a regression project with multiple advertising inputs.
2. Complete **Practice Set 1** to focus on one input variable, the regression equation, residuals, and evaluation metrics.
3. Move to a new practice set only after you can explain the code and results in your own words.

**Author:** Ganesh Singh
