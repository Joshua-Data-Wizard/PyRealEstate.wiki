# AVM Evaluation Metrics

The statistics that say how well a set of values (an assessment roll, or a model's predictions) matches the market:
the **level** of valuation, its **uniformity**, and the **accuracy** of each value, with the confidence intervals the
Standard asks for and a test of the COD against the Standard's range for your property type. Each statistic has its
own function, and all of them appear together in the [Ratio Study Summary](Ratio-Study-Summary).

```python
from pyRealEstate import RealEstateMetrics as rem

y, x = sales["Sale_Price"], sales["Appraised_Value"]   # sale prices first, then appraised values
```

The sale ratio is appraised value ÷ sale price, calculated unrounded, as the Standard does.

## Level: how close are the values to market value?

| Function | What it is | Standard |
|---|---|---|
| `rem.Median_Ratio(y, x)` | the middle ratio; with an even count, the average of the two middle ratios | Section 7.1 |
| `rem.Mean_Ratio(y, x)` | the average ratio | Section 7.2 |
| `rem.Weighted_Mean_Ratio(y, x)` | total appraised value ÷ total sale price | Section 7.3 |

```python
rem.Median_Ratio([100_000] * 5, [82_000, 92_000, 99_000, 105_000, 115_000])   # 0.99, the Standard's example
```

The **median** is the Standard's preferred measure of level: "the generally preferred measure of central tendency for
evaluating overall valuation level" (Section 7.1). The mean is pulled by extreme ratios (Section 7.4), and the
weighted mean gives each dollar, not each sale, equal weight. For the Standard's 54 example sales: median 0.8678, mean
0.8938, weighted mean 0.9003 (Table 10.2). (`weighted_Mean_Sale_Ratio` is the weighted mean's old name: it still works,
warns, and will be removed in 0.4.0.)

## Uniformity: how consistent are the values?

```python
rem.COD(y, x)                              # coefficient of dispersion, in percent (Section 8.1.1)
rem.Coefficient_of_Concentration(y, x)     # % of ratios within ±15% of the median (Section 8.1.3)
rem.Coefficient_of_Concentration(y, x, within=10)
```

```text
COD = 100 × average( |ratio − median ratio| ) ÷ median ratio
coefficient of concentration = % of ratios from median × (1 − within/100) to median × (1 + within/100)
```

A lower COD means more uniform values. The coefficient of concentration counts how many ratios are close to the median
(the window is relative to the median, so the count doesn't depend on the overall level).

## Confidence intervals (Appendix D)

A statistic from a sample is a point estimate; the Standard asks for a confidence interval before concluding that a
level or a COD is out of compliance.

```python
rem.Median_Ratio_Lower(y, x), rem.Median_Ratio_Upper(y, x)     # 90% by default
rem.Mean_Ratio_Lower(y, x), rem.Mean_Ratio_Upper(y, x)
rem.Weighted_Mean_Lower(y, x), rem.Weighted_Mean_Upper(y, x)
rem.COD_Lower(y, x, confidence_level=0.95), rem.COD_Upper(y, x, confidence_level=0.95)
```

| Interval | Method | Needs |
|---|---|---|
| Median | D.2 (ranks counted out from the median) above 30 sales; D.4 (binomial, calculated, not copied from the tables) up to 30 | 5 sales at 90% (6 at 95%) |
| Mean | D.1: Student's t | 2 sales |
| Weighted mean | D.3 | 2 sales |
| COD | D.6 (Bonett and Seier), z, or t below 30 sales | 5 sales |

When an interval can't be calculated, it is NaN with a warning that says why. Two cautions, in the docstrings in full:
two steps of the Standard's printed D.6 formula contain misprints, which the library corrects; and the weighted mean's
interval is a large-sample formula, too narrow for small samples (in simulations it held the true value only 85–88% of
the time with 16 or fewer sales).

## Does the COD meet the Standard? (Section 11.2, Appendix D.8)

```python
rem.COD_Conclusion(y, x, "residential")                 # 'PASS' or 'FAIL' (Table 11.1: 5.0 to 15.0)
rem.COD_Conclusion(y, x, (5.0, 12.0))                   # against your own local standard
rem.COD_Conclusion(y, x, "vacant land", method="tolerance")
rem.COD_Cutoff(y, x, "residential")                     # D.8's tolerance-adjusted maximum
```

- **The interval test (the default):** 'FAIL' when the COD's whole confidence interval lies above the range's maximum
  (one-sided at `confidence_level=0.95`, which is the lower limit of the 90% interval).
- **The tolerance test** (`method="tolerance"`, Appendix D.8): 'FAIL' when the COD is above the maximum times a
  tolerance factor, TF = √(χ²(level, n−1) / (n−1)). It is the Standard's simple spreadsheet method; in simulations it
  rejected 12–15% of samples whose true COD was exactly the maximum when 5% of the ratios were untrimmed outliers, while
  the interval test stayed near 5%.
- A COD **below** the range is not a failure, but the Standard calls it "a diagnostic warning" (Section 11.2.5), for
  example of sales chasing, so the function warns.

The property types and their ranges are listed on the [Ratio Study Summary](Ratio-Study-Summary#property-types) page.

## Accuracy: how close is each value to its sale price?

```python
rem.MAPE(y, x)                 # mean absolute percentage error
rem.MdAPE(y, x)                # median absolute percentage error
rem.PE(y, x)                   # PE10: % of sales appraised within ±10% of their sale price
rem.PE(y, x, within=20)        # PE20
rem.RMSE(y, x)                 # root mean squared error, in dollars
rem.R_Squared(y, x)            # 1 − SSE / SST of the values as predictions of the prices
```

```text
error of a sale = 100 × |appraised value − sale price| ÷ sale price
MAPE = average error          MdAPE = median error
PE10 = % of sales whose error is 10 or less
```

- The **MAPE** and **MdAPE** are named in Section 8.1.3 as "measures of accuracy of predictive models", without a
  formula; these are their usual definitions. The MdAPE is "less susceptible to outliers", and Section 8.1.1 notes that
  "the typical percentage error is not the COD but is expressed by the median absolute percentage error statistic".
- **PE10 and PE20** come from testing AVMs, not from the Standard: they are the coefficient of concentration taken
  around 100% (the sale price) instead of the median.
- These four measure the **level and the uniformity together**: at a median ratio of 0.87, even perfectly uniform
  values have a MAPE of 13%. Where values are set at a legal level other than market value, use the COD for uniformity.
- **RMSE and R²** are not in the Standard. They work in squared dollars, so the most expensive sales dominate them: one
  mis-valued \$5,000,000 sale among 500 \$300,000 homes about doubles the RMSE. The
  [Metric Stability Check](Metric-Stability-Check) shows how much they depend on a few sales.

A value exactly on an edge (an appraisal exactly 10% above its sale price) counts as within: the library compares to
10 decimals, because in floating point |1.1 − 1| is 0.10000000000000009.
