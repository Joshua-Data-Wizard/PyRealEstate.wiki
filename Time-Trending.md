# Time Trending

Sales happen over months or years while the market moves, so a ratio study, or a model, compares prices from different
market levels. Time trending finds how the market moved and gives an **adjustment factor for each month**, which turns
a sale price into the price it would have had in the **target month** (for example, the assessment date).

```python
from pyRealEstate import Time_Trending as tt

model = tt.SPPSF_Polynomial_Time_Model()                    # the shape is chosen by BIC
model.fit(sales["Price_Per_SqFt"], sales["Months_Ago"])     # month 0 is the target month
model.Display_Time_Trend()                                  # the fitted trend
model.Display_Time_Trend(kind="factors", target_date="2026-01-01")   # the factors, by calendar month
factors = model.Adjustment_Rate_Return(as_pandas=True)      # Months and AdjustMent_Rate, one row per month
```

## The convention

- Each sale gets a **price-level measure**, usually the sale price per square foot (SPPSF), and the **number of months
  between its sale and the target month**: 0 for the target month, 12 for a year earlier.
- **The factor for month t is the trend at month 0 ÷ the trend at month t.** Multiply a month-t sale price by it to bring
  the price to the target month's market level.

![A polynomial time trend over 60 months, with the monthly average price per square foot](https://raw.githubusercontent.com/Joshua-Data-Wizard/PyRealEstate/main/docs/images/time_trend.png)

![The adjustment factors by sale month, from 1.20 five years back to 1.00 at the target month](https://raw.githubusercontent.com/Joshua-Data-Wizard/PyRealEstate/main/docs/images/time_factors.png)

*Made-up data: prices rose about 20% over five years.*

## The three models

| Model | The trend | When to use it |
|---|---|---|
| `tt.SPPSF_Polynomial_Time_Model(max_degree=10)` | a polynomial in months, its degree chosen by BIC (statsmodels OLS) | the usual choice: smooth, and it picks its own shape |
| `tt.SPPSF_Machine_Learning_Time_Model(model_Type="Random Forest")` | a random forest or LightGBM (`model_Type="LGBM"`), with optional Gaussian smoothing | irregular markets, without assuming a shape |
| `tt.MLR_Time_Trend()` | a straight line (scikit-learn linear regression) | a steady market, or as a simple check |

```python
lgbm = tt.SPPSF_Machine_Learning_Time_Model(model_Type="LGBM", Return_Gaussian_Smoothing=True, Smoothing_Sigma=2)
lgbm.fit(sales["Price_Per_SqFt"], sales["Months_Ago"])
lgbm.Adjustment_Rate_Return(as_pandas=True)      # with the smoothed factors as a column too
```

The machine-learning model accepts forgiving names (`"RF"`, `"RandomForest"`, `"LightGBM"`) and passes `model_params`
to scikit-learn or LightGBM (by default `{'random_state': 42, 'min_child_samples': 20}`).

## Every model has the same methods

| Method | Returns |
|---|---|
| `fit(SPPSF_, Time_, return_model=False)` | fits the trend (with `return_model=True`, also returns the fitted statsmodels / scikit-learn / LightGBM model) |
| `Adjustment_Rate_Return(as_pandas=False)` | the factor for each month: a Series indexed by month, or with `as_pandas=True` a DataFrame with `Months` and `AdjustMent_Rate` |
| `to_dict(precision=15, factor_type=decimal.Decimal)` | `{month: factor}`, rounded to `precision` decimals, as Decimals (or `float`) |
| `trend_summary()` | a summary of the fitted model (the polynomial's statsmodels regression table) |
| `Display_Time_Trend(kind="trend", target_date=None, show_data=True, value_label="Price per sq ft", title=None, ax=None, show=True)` | the chart: `kind="trend"` or `"factors"`; `target_date` labels the axis with real months; `show=False` to save it first |

`fit` accepts numpy arrays, lists, pandas Series or a one-column DataFrame.

## Adjusting one sale

```python
import datetime
from dateutil import relativedelta

target = datetime.date(2026, 1, 1)
sale_date = datetime.date(2024, 7, 15)
sale_price = 300_000

delta = relativedelta.relativedelta(target, sale_date)
months = delta.years * 12 + delta.months                  # 17 months before the target month

factors = model.to_dict(8, float)
adjusted_price = sale_price * factors[months]
```

## Data checks

`fit` checks the sales first (see [Data Checks](Data-Checks)): a sale with a missing or infinite value, or a price
level of 0 or less, is left out with a warning; a negative month (a sale after the target month) is kept and used for
the trend, with a warning (the factors cover months 0 and up); and a month whose fitted trend is 0 or less gets no
factor (NaN), with a warning.
