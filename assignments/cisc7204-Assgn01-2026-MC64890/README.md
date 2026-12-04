# Assignment 01 — Data Science Portfolio

**CISC7204 · Class C · ZHU QINYI (MC64890)** · individual assignment

The introductory data-science workflow, from loading and cleaning raw data through
exploratory analysis to building, evaluating and refining regression models. Each module
folder holds the lab notebooks, the datasets they read, and a `screenshot/` folder with the
code and output capture for every question.

| Module | Topic | Notebooks |
|---|---|---|
| 01 | Importing data — automobile and laptop pricing | Lab 01, Lab 02 |
| 02 | Data wrangling — missing values, binning, indicator variables | Lab 01, Lab 02 |
| 03 | Exploratory data analysis — correlation and visualisation | Lab 01, Lab 02 |
| 04 | Model development — simple, multiple and polynomial regression | Lab 01, Lab 02 |
| 05 | Model evaluation and refinement — cross-validation, Ridge, GridSearchCV | Lab 01, Lab 02 |
| 06 | Practice project (insurance costs) and final project (King County house sales) | 2 notebooks |

## How to read

Open any `.ipynb` inside its own module folder — the notebooks read the CSV or SQLite files
that sit next to them, so no path configuration is needed.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Datasets used: `automobile.csv`, `auto.csv`, `laptops.csv`, `laptops_database.csv`,
`laptop_prices.db`, `usedcars.csv`, `module_5_auto.csv`, `housing.csv`,
`medical_insurance_dataset.csv`.

> Screenshot filenames deliberately omit the `CISC7204 Assgn01 Module NN` prefix: including
> it pushed several paths past the Windows 260-character limit.
