# Student Final Grade Calculator
 
A small, single-page web app that estimates a student's final math grade (**G3**, scored 0–20) from their details. It uses the Linear Regression model trained in `student_grade_linear_regression_corrected.ipynb`.
 
The model's coefficients are embedded directly in the page, so it runs entirely in the browser. No Python, server or install is needed.
 
## Quick start
 
1. Open `grade_calculator.html` in any modern browser.
2. Move the **G1** and **G2** sliders to the student's first and second period grades.
3. Optionally expand **More details** and adjust the other fields.
4. The predicted final grade updates live on the right.
## What you see
 
| Element | Meaning |
| --- | --- |
| Predicted final grade | Model output, clipped to the 0–20 range and shown to 1 decimal place |
| Pass note | "Likely a pass" if the prediction is 10 or higher, otherwise "Below the usual pass mark of 10" |
| Scale with shaded range | The prediction plus or minus the model's mean absolute error (about 1.4 points) |
 
## Inputs
 
The page uses the 14 features that survived feature selection in the notebook.
 
| Feature | Input | Notes |
| --- | --- | --- |
| `G1`, `G2` | Sliders | First and second period grades (0–20) |
| `failures` | Dropdown | Past class failures (0, 1, 2, 3 or more) |
| `studytime` | Dropdown | Weekly study time, 4 bands |
| `higher` | Dropdown | Wants to pursue higher education |
| `paid` | Dropdown | Extra paid math classes |
| `Medu`, `Fedu` | Dropdown | Mother's and father's education level |
| `Mjob` | Dropdown | Mother's job |
| `traveltime` | Dropdown | Travel time to school, 4 bands |
| `goout` | Dropdown | Going out with friends (1 very low to 5 very high) |
| `internet` | Dropdown | Internet access at home |
| `romantic` | Dropdown | In a romantic relationship |
| `age` | Dropdown | 15–22 |
 
## How the model was built
 
The pipeline follows the notebook exactly:
 
1. **Data:** UCI Student Performance dataset (Mathematics), `student-mat.csv`, 395 students, 33 columns, `;` separated.
2. **Split:** 80% train / 20% test, `random_state=42`, done before feature selection.
3. **Feature selection (training data only):** Pearson correlation test for numeric columns and one-way ANOVA for categorical columns. Features with p < 0.10 are kept.
4. **Encoding:** `pd.get_dummies(drop_first=True)`, with the test set reindexed to the training columns.
5. **Model:** scikit-learn `LinearRegression`.
### Test-set performance
 
| Metric | Value |
| --- | --- |
| R² | 0.763 |
| MAE | 1.36 grade points |
| RMSE | 2.21 grade points |
 
### Coefficients
 
Intercept: `0.083`
 
| Term | Coef. | Term | Coef. |
| --- | --- | --- | --- |
| `G2` | 0.962 | `Mjob_health` | -0.513 |
| `G1` | 0.177 | `Mjob_other` | -0.185 |
| `failures` | -0.405 | `Mjob_services` | -0.036 |
| `Medu` | 0.212 | `Mjob_teacher` | -0.240 |
| `Fedu` | -0.218 | `paid_yes` | 0.040 |
| `goout` | 0.164 | `higher_yes` | 0.085 |
| `traveltime` | 0.151 | `internet_yes` | -0.105 |
| `age` | -0.127 | `romantic_yes` | -0.440 |
| `studytime` | -0.074 | | |
 
The reference category for `Mjob` is `at_home`. For yes/no features the reference is `no`.


## Data source
 
Cortez, P. and Silva, A. (2008). *Student Performance* dataset, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/320/student+performance
 
