# What's New in 0.3.0

0.3.0 is the biggest release of pyRealEstate yet: the library was reviewed against the IAAO's 2026 *Standard on Ratio
Studies* from top to bottom, gained a whole new module for sales chasing, and every function was documented in detail.
This page lists everything that changed, then how to upgrade from 0.2.

## New

**The ratio study summary** ([Ratio Study Summary](Ratio-Study-Summary))
- `Ratio_Study_Summary`: every statistic of the Standard's demonstration report (Table 10.2), each with its confidence
  interval and verdict, plus the accuracy measures, as a table in notebooks, text in terminals, markdown, a DataFrame
  or a dictionary.
- `Ratio_Study_Summary_Trimmed` and `Ratio_Study_Summary_Trimmed_FDOR`: the same summary after outlier trimming.

**Statistics** ([AVM Evaluation Metrics](AVM-Evaluation-Metrics))
- `Median_Ratio` and `Mean_Ratio` (Sections 7.1, 7.2), and `Weighted_Mean_Ratio`.
- Confidence intervals (Appendix D): `Median_Ratio_Lower` / `_Upper`, `Mean_Ratio_…`, `Weighted_Mean_…`, `COD_…`, 90%
  by default, including corrections of two misprinted steps of the Standard's D.6.
- `COD_Conclusion` and `COD_Cutoff`: does the COD meet the Standard's range for a property type (Tables 11.1, 11.2;
  Appendix D.8)?
- Accuracy: `MAPE`, `MdAPE`, `Coefficient_of_Concentration` (Section 8.1.3), `PE` (PE10, PE20), `RMSE`, `R_Squared`.

**Vertical equity** ([Vertical Equity](Vertical-Equity))
- The VEI rewritten to the 2026 Standard (Appendix E), with its confidence-interval test, verdict, a plain-English
  report and three charts; `VEI_Lower`, `VEI_Upper`, `VEI_Conclusion`.

**Tests** ([Statistical Tests](Statistical-Tests))
- `Normality_Test` (Shapiro-Wilk, D'Agostino-Pearson, Anderson-Darling), `Kruskal_Wallis`, and `Mann_Whitney` (an exact
  p-value with ties up to 50 sales).

**Sales chasing** ([Sales Chasing](Sales-Chasing)): the new module `Sales_Chasing`
- `Value_Change_Comparison` (B.1) and `Unit_Value_Comparison` (B.2), with box plots; `Split_Sample_Comparison` (B.3),
  with its chart; `Ratio_Concentration` (B.4).

**Outlier trimming** ([Outlier Trimming](Outlier-Trimming))
- `Trim_Outliers` (the IQR method of Appendix C, reproducing its worked example) and `Trim_Outliers_FDOR` (the Florida
  DOR's ratio limits).

**Metric stability** ([Metric Stability Check](Metric-Stability-Check))
- `Metric_Stability_Check`: every metric on random folds, rated Stable to Very unstable, to see which ones a few sales
  are driving.

**Throughout**
- Data checks with clear `DataQualityWarning`s naming the rows ([Data Checks](Data-Checks)).
- New time-trend charts (`Display_Time_Trend(kind="trend" | "factors", target_date=...)`).
- Faster imports: the heavy libraries load only when a function needs them.
- Detailed documentation in every function: the formula, the Standard's section, the edge cases, an example.

## Changed

- **The VEI (breaking):** see the upgrade table below.
- **The PRB:** `PRB` always returns the coefficient (it used to return 0.0 when the bias was not significant);
  `PRB_Lower` / `PRB_Upper` take a `confidence_level`, 90% by default (it was a fixed 95%); `PRB_Conclusion` is 'FAIL'
  only when the whole interval lies outside ±0.05.
- **The summary's COD note:** no note unless you name a `property_type`, which uses the Standard's own ranges; the old
  notes at 10 and 15 are gone.
- **Inputs:** plain Python lists work everywhere, and pandas Series are paired by position.
- **Fixed:** `MLR_Time_Trend` works; several functions that turned bad data into wrong numbers now check it.
- **Requirements:** Python 3.10 or newer, with tested minimum versions of numpy, pandas, scipy, statsmodels,
  scikit-learn, LightGBM and matplotlib. seaborn is no longer needed.

## Upgrading from 0.2

| In 0.2 | In 0.3.0 | What to do |
|---|---|---|
| `VEI` followed the draft method and returned a tuple | It follows the 2026 Standard and returns a result object (`vei.vei`, `vei.ci_lower`, `vei.conclusion`, `vei.plot()`); its numbers differ | Use the result's attributes. To reproduce past results, `pip install pyRealEstate==0.2.1` |
| `DOR_SUMMARY_Statistics` | Deprecated: still works, prints more, and warns | Use `Ratio_Study_Summary`. Removed in **0.4.0** |
| `weighted_Mean_Sale_Ratio` | Deprecated: still works and warns | Use `Weighted_Mean_Ratio` (the same result). Removed in **0.4.0** |
| `PRB` returned 0.0 when not significant | Always the coefficient | Use `PRB_Conclusion` for the verdict |
| `PRB_Lower` / `PRB_Upper` at 95% | 90% by default | Pass `confidence_level=0.95` for the old interval |
| The summary noted every COD above 10 or 15 | No note without a `property_type` | Pass `property_type="residential"` (or your own range) |

The deprecated names warn with a `FutureWarning` that names the replacement, so you'll see each place to update.
