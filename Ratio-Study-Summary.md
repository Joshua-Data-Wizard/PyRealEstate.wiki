# Ratio Study Summary

`Ratio_Study_Summary` calculates every statistic of a ratio study in one call and shows them as one table: the
statistics of the Standard's demonstration ratio study report (Table 10.2), in its order and at its precision, each
with its confidence interval and a verdict, plus the accuracy measures of Section 8.1.3. Two trimmed versions give the
same table after outlier trimming, so the two can be set side by side.

```python
from pyRealEstate import RealEstateMetrics as rem

summary = rem.Ratio_Study_Summary(sales["Sale_Price"], sales["Appraised_Value"], property_type="residential")
summary                     # in a notebook: the table
print(summary)              # in a script or terminal: the same table as aligned text
summary.cod, summary.cod_conclusion, summary.pe10     # every value, at full precision
```

```text
Ratio_Study_Summary(y, x, property_type="none", confidence_level=0.90)
```

- `y`, `x`: sale prices and appraised (or model) values, paired by position.
- `property_type`: the COD standard to test the COD against (see [below](#property-types)). The default, `"none"`,
  gives no COD verdict, so no property type is assumed.
- `confidence_level`: the two-tailed level of every interval; the Standard uses 90%.

It returns a `RatioStudySummary` and prints nothing by itself.

## The table, line by line

For the Standard's 54 example sales (its Table 10.1) as residential property:

| Statistic | Value | 90% CI | Result |
|:--|--:|--:|:--|
| **Sales** | | | |
| Number of sales | 54 | | |
| Total appraised value | \$26,127,200 | | |
| Total sale price | \$29,020,600 | | |
| Average appraised value | \$483,837 | | |
| Average sale price | \$537,419 | | |
| **Level** | | | |
| Median ratio | 0.8678 | 0.7867 to 0.9840 | |
| Mean ratio | 0.8938 | 0.8350 to 0.9526 | |
| Weighted mean ratio | 0.9003 | 0.8359 to 0.9647 | |
| **Uniformity** | | | |
| COD | 24.65% | 21.878% to 28.618% | FAIL: CI entirely above 15.0 |
| Within ±15% of the median ratio (coefficient of concentration) | 31.5% | | |
| **Accuracy** | | | |
| MAPE | 23.63% | | |
| MdAPE | 23.96% | | |
| PE10 (within ±10% of the sale price) | 18.5% | | |
| PE20 (within ±20% of the sale price) | 44.4% | | |
| **Vertical equity** | | | |
| VEI | 48.53% | 29.52% to 67.54% | Progressive |
| PRB (t-value) | 0.1871 (3.113) | 0.0865 to 0.2878 | FAIL: CI entirely above 0.05 |
| PRD | 0.993 | | Within 0.98 to 1.03 |
| **Distribution** | | | |
| Normal distribution of ratios (Shapiro-Wilk, 0.05) | p = 0.1962 | | No significant departure from normality |

- **Sales:** the number of usable sales (a "Sales left out (unusable data)" row appears when the
  [data checks](Data-Checks) left any out), and their totals and averages.
- **Level:** the median (the Standard's preferred measure, Section 7.1), mean and weighted mean ratios, with their
  confidence intervals (Appendix D). **There is no verdict on the level:** the Standard's range, 0.90 to 1.10, is
  measured against your legally required level, which the summary cannot know; compare the intervals with it.
- **Uniformity:** the COD with its interval and, with a `property_type`, its verdict: 'FAIL' only when the whole
  interval lies above the range's maximum, otherwise 'PASS', with where the COD lies (within the range, above it but
  not significantly, or below it: a "diagnostic warning", Section 11.2.5). And the share of ratios within ±15% of the
  median.
- **Accuracy:** the MAPE, MdAPE, PE10 and PE20, each measured against the sale price, so they reflect the level and the
  uniformity together (see [AVM Evaluation Metrics](AVM-Evaluation-Metrics)).
- **Vertical equity:** the VEI (the Standard's preferred measure) and its verdict, the PRB with its t-value and verdict
  ('FAIL' only when its whole interval lies outside ±0.05), and the PRD with the Standard's range 0.98 to 1.03 (see
  [Vertical Equity](Vertical-Equity)).
- **Distribution:** whether the ratios are normally distributed (Shapiro-Wilk at 0.05).

The table rounds as Table 10.2 does. Two numbers differ from the Standard's printed Table 10.2 by one unit in the last
digit because the Standard rounded differently: the average sale price (\$537,418.52, printed \$537,418) and the PRB's
lower limit (0.086457, printed 0.0864 from a t-value rounded to 3 decimals). A statistic that can't be calculated
(too few sales) shows "not calculated", and its attribute is NaN.

## Using the result

| | |
|---|---|
| In a notebook (Jupyter, VS Code, Colab) | just evaluate it: a formatted markdown table |
| `print(summary)` | the same table as aligned text, in any terminal |
| `summary.to_markdown()` | the markdown, for a document or GitHub (dollar signs escaped) |
| `summary.to_frame()` | a DataFrame with the unrounded values, for Excel or CSV |
| `summary.to_dict()` | every attribute as a dictionary |
| `summary.median_ratio`, `summary.cod_lower`, ... | every value, named like the function that calculates it, in lower case |

```python
summary.to_frame().to_csv("ratio_study.csv", index=False)
```

(For an Excel file, `to_excel("ratio_study.xlsx")` works too, but pandas needs the openpyxl package for it:
`pip install openpyxl`.)

Every value equals what its own function returns (`rem.COD`, `rem.COD_Lower`, ...), so each statistic can also be
calculated on its own.

## Property types

`property_type` names a row of the Standard's Tables 11.1 and 11.2 (any capitalization; spaces, hyphens or
underscores), or gives your own `(low, high)` range:

| Name | COD range | Row |
|---|---|---|
| `"residential"` | 5.0 to 15.0 | Residential improved (Table 11.1) |
| `"residential_homogeneous"` | 4.0 to 10.0 | Newer or more homogeneous areas, such as condominiums |
| `"residential_rural"` | 10.0 to 20.0 | Rural, seasonally occupied, manufactured homes |
| `"multi_unit"` / `"multi_unit_rural"` | 7.0 to 20.0 / 10.0 to 25.0 | Multi-unit apartments |
| `"commercial"` / `"commercial_condominium"` / `"commercial_less_active"` | 10.0 to 25.0 / 5.0 to 15.0 / 10.0 to 30.0 | Commercial, industrial, retail, warehouse |
| `"vacant_land"` / `"vacant_land_less_active"` / `"vacant_land_rural"` | 10.0 to 20.0 / 10.0 to 25.0 / 10.0 to 30.0 | Vacant land |
| `"agricultural"` | 10.0 to 25.0 | Agricultural land |
| `"residential_distressed"` / `"residential_emerging"` | 10.0 to 25.0 / 10.0 to 35.0 | Table 11.2 |
| `"multi_unit_distressed"` / `"multi_unit_emerging"` | 10.0 to 30.0 / 10.0 to 35.0 | Table 11.2 |
| `"commercial_distressed"` / `"commercial_emerging"` | 10.0 to 35.0 / 10.0 to 40.0 | Table 11.2 |
| `"vacant_land_distressed"` / `"vacant_land_emerging"` | 10.0 to 30.0 / 10.0 to 45.0 | Table 11.2 |
| `"agricultural_distressed"` / `"agricultural_emerging"` | 10.0 to 45.0 | Table 11.2 |
| `(low, high)` | your own | a local standard, e.g. `(5.0, 12.0)` |

The Standard says its ranges "are provided for guidance only and may not represent jurisdictional requirements"
(Section 11.2).

## The trimmed summaries

```python
rem.Ratio_Study_Summary_Trimmed(sales["Sale_Price"], sales["Appraised_Value"], property_type="residential")
rem.Ratio_Study_Summary_Trimmed_FDOR(sales["Sale_Price"], sales["Appraised_Value"])
```

```text
Ratio_Study_Summary_Trimmed(y, x, property_type="none", confidence_level=0.90, iqr_multiplier=1.5, log_ratios=False)
Ratio_Study_Summary_Trimmed_FDOR(y, x, property_type="none", confidence_level=0.90, ratio_limits=(0.30, 1.70))
```

The same summary, of the sales that [Outlier Trimming](Outlier-Trimming) keeps. The arguments come in
`Ratio_Study_Summary`'s order, then the trimming options, so a call switches between the three by its name alone.
The trimmed table states how the sales were trimmed in its heading (for example "Outliers trimmed by 1.5 x IQR
(Appendix C): ratios below 0.238 or above 1.818"), adds a "Sales trimmed (outliers)" row with the count and
percentage, and lists the trimmed sales in `summary.trimmed_sales`, as Appendix C.4 asks. Under the table it repeats
Appendix C.6's caution: trimmed and untrimmed statistics are not directly comparable.

## Replacing `DOR_SUMMARY_Statistics`

`Ratio_Study_Summary` replaces `DOR_SUMMARY_Statistics`, which still works in 0.3.0 but warns that it is deprecated; it
will be removed in 0.4.0. Every key of its dictionary is an attribute of the summary, in lower case: `'COD_Lower'` is
`summary.cod_lower`, and `'Weighted_Mean'` is `summary.weighted_mean_ratio`.
