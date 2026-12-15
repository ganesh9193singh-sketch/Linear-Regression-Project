# Practice Set 2 — Exercises

Topic: Simple Linear Regression | Dataset: data/Salary.csv

Try these after completing the guided notebook. Write answers in your own words and keep your code in a separate notebook or Python file.

## Part A — Data understanding
1. What does one row represent?
2. Identify the independent variable (X) and dependent variable (y).
3. What does data.shape return?
4. Why check data types and missing values before training?
5. Why investigate unusual salary values instead of deleting them immediately?

## Part B — Exploratory data analysis
6. Create a scatter plot of Experience vs Salary. What relationship do you observe?
7. Calculate Pearson correlation. Explain its sign and approximate strength.
8. Does correlation prove that experience causes salary to increase? Explain.

## Part C — Model building
9. Split the data using 25% test data and random_state=42. Compare train/test row counts with the guided notebook.
10. Train Simple Linear Regression using Experience to predict Salary.
11. Write the regression equation using the model intercept and coefficient.
12. Explain the coefficient in this dataset.

## Part D — Evaluation
13. Calculate R-squared, MAE, MSE, and RMSE.
14. Which metrics are expressed in salary units? Which is in squared salary units?
15. Why evaluate on test data rather than only training data?
16. What does a negative residual mean?
17. Why can a small dataset make evaluation unstable?

## Part E — Challenge
18. As an experiment, train a second model after excluding the two highest-salary rows. Compare metrics. Do not claim this is the correct model unless you can justify that those rows are erroneous.
19. Try a different train/test split and observe how scores change.
20. Predict salary for 5 years of experience. Is this interpolation or extrapolation based on the observed range?

## Viva / interview questions
- What is regression?
- What is Simple Linear Regression?
- What is the difference between X and y?
- What is the purpose of train_test_split()?
- Why do we use fit() and predict()?
- What do intercept and coefficient mean?
- What is R-squared?
- Explain MAE, MSE, and RMSE.
- What is a residual?
- What is overfitting?
- What are the limitations of this dataset?

## Self-check
Move to Practice Set 2 when you can explain the regression equation, all four evaluation metrics, residuals, and why unusual observations should be checked before removal.