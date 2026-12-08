# California Housing – Price Prediction with Conformal Prediction

Predicting house prices in California with **Linear Regression** and **Random Forest**, then building **prediction intervals with a guaranteed coverage** using conformal prediction.

> Group project – Aix-Marseille School of Economics (AMSE), Master in Econometrics and Data Science (2026–2027)

## 📄 Report

**[Read the full report (PDF)](ML_project.pdf)**

**Research question:** *How does the choice of regression model and of conformal method affect the coverage and width of prediction intervals for California housing values?*

We compare **2 models** (Linear Regression, Random Forest) × **3 conformal methods** (Split Conformal, CV+, Jackknife+-after-Bootstrap) at a nominal coverage of 90%.

**Key findings**

- **The model matters more than the conformal method.** Random Forest gives intervals about **34% narrower** than Linear Regression, while the three methods differ by at most 0.012 in mean width within a model.
- **All six combinations reach the 90% target**, with empirical coverage between **90.09% and 91.54%**.
- **Coverage is not uniform across prices:** it is above 90% for mid-range districts but lower (≈ 80–87%) for the cheapest and most expensive ones.
- With ~15,000 training observations, **Split Conformal** (1 model fit) is the most sensible choice; CV+ (10 fits) and J+aB (50 fits) bring almost no gain.

Report contents: data & cleaning · models · conformal prediction theory (gamma non-conformity score) · results · discussion · limitations (spatial dependence, $500k cap, outlier filtering).

## Objective

A point prediction alone does not say how reliable it is. With conformal prediction (α = 0.10), the true price should fall inside the predicted interval for about **90% of houses**.

## What the notebook does

All the work is in **`Code.ipynb`**:

1. **Exploration** of the California Housing dataset (scikit-learn): distributions, correlations, map of prices.
2. **Cleaning**: outlier removal with an IQR rule, k = 3 (`src/project_ml/Cleaning.py`) – 20,640 → 19,263 rows.
3. **Models**: Linear Regression and Random Forest (100 trees, tuned with GridSearchCV).
4. **Conformal prediction**: **CV+** (K = 10) and **Jackknife+-after-Bootstrap** (B = 50), with the **gamma score** |y − ŷ| / ŷ as non-conformity score, so interval width grows with the predicted price.

## Results

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Linear Regression | 0.636 | 0.471 | 0.688 |
| Random Forest | 0.475 | 0.324 | 0.826 |

| Model / Method | Coverage | Mean interval width |
|---|---|---|
| Linear Regression / CV+ | 90.1% | 2.24 |
| Linear Regression / J+aB | 90.1% | 2.23 |
| Random Forest / CV+ | 91.5% | 1.48 |
| Random Forest / J+aB | 91.1% | 1.47 |

Split Conformal results are in the [report](ML_project.pdf) (Random Forest / Split: narrowest intervals, width 1.468).

![Coverage by model and method](cp_comparison.png)

![Coverage by price bracket](cp_coverage_by_price.png)

## Run it

```bash
git clone https://github.com/AubinEspinas/california-housing-conformal-prediction.git
cd california-housing-conformal-prediction
uv sync
```

Then open `Code.ipynb` and select the `.venv` kernel.

## Team

Aubin Espinas ([@AubinEspinas](https://github.com/AubinEspinas)) · Elijah Osato-Efionayi · Damien Levacher ([@Damien124456](https://github.com/Damien124456)) · Simrat Kaur Khalsa ([@simrat28701](https://github.com/simrat28701))

**Tech stack:** Python · scikit-learn · pandas · NumPy · Matplotlib · Seaborn · uv
