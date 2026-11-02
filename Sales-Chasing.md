# Sales Chasing

**Sales chasing** is revaluing the properties that sold from their sale prices (or listing prices), so that sold
properties are valued differently from unsold ones. A ratio study of those sales then looks more uniform, and closer
to market value, than the assessment roll really is: the study measures the sold properties, but the roll is mostly
unsold ones. The Standard asks valuation officers and oversight agencies to "consider implementing at least one of the
detection procedures outlined in this Appendix" (Appendix B).

pyRealEstate has every technique of Appendix B in its own module:

```python
from pyRealEstate import Sales_Chasing as sc
```

| Technique | Function | What it compares | Needs |
|---|---|---|---|
| B.1 | `Value_Change_Comparison` | year-to-year value changes of sold vs unsold parcels | every parcel's prior and current value |
| B.2 | `Unit_Value_Comparison` | value per square foot (or per unit) of sold vs unsold parcels | every parcel's value and size |
| B.3 | `Split_Sample_Comparison` | a ratio study of sales before the values were set vs after | time-adjusted sales with dates |
| B.4 | `Ratio_Concentration` | how tightly the ratios bunch, against what honest appraisal allows | a ratio study's sales |
| B.5 | the ratio-study functions | unsold parcels against an independent model's values | an independent model |
| B.6 | `RealEstateMetrics.Mann_Whitney` | sold vs independently valued properties | independent values |

Every check is **a screening tool, not proof**: a positive result calls for investigation, as the Standard says.

## B.1: did the sold parcels' values change more?

```python
changes = sc.Value_Change_Comparison(parcels["Prior_Value"], parcels["Current_Value"], parcels["Sold"])
print(changes)
changes.conclusion, changes.difference, changes.p_value
changes.plot()
```

```text
Value_Change_Comparison(prior_value, current_value, sold, center="median", significance_level=0.05)
```

One entry per parcel of the stratum, sold and unsold, paired by position; `sold` is True for each parcel that sold.
Each parcel's change is 100 × (current − prior) ÷ prior. The check compares the sold and unsold groups' median change
(or mean, with `center="mean"`) with the Standard's tolerance: **5 percentage points**, or **3 when the sold parcels'
change is 5% or less** (the Standard's example), and tests the difference with a Mann-Whitney test (exact up to 50
parcels).

![Box plots of the value changes of sold and unsold parcels, with the tolerance around the unsold parcels' median](https://raw.githubusercontent.com/Joshua-Data-Wizard/PyRealEstate/main/docs/images/sales_chasing_value_change.png)

*Made-up data: sold parcels revalued about 11%, unsold ones about 4%.*

- The conclusion: "Significant difference above the tolerance: sales chasing likely", "...within the tolerance", "No
  significant difference", or "Not enough parcels" (a group is empty).
- **Before acting, leave out parcels with physical changes, changes in use, or values changed on appeal** (B.1): they
  change for reasons other than chasing.
- The report notes a group in which half or more of the parcels didn't change at all, which an average can hide.

## B.2: are the sold parcels valued higher per square foot?

```python
units = sc.Unit_Value_Comparison(parcels["Current_Value"], parcels["Living_Area"], parcels["Sold"])
print(units)
units.plot()
```

```text
Unit_Value_Comparison(value, units, sold, center="median", significance_level=0.05)
```

Each parcel's value per unit (per square foot, per acre, per apartment) is compared between sold and unsold parcels;
the difference is 100 × (sold ÷ unsold − 1)%, against a **5% tolerance**, with a Mann-Whitney test.

![Box plots of the value per square foot of sold and unsold parcels](https://raw.githubusercontent.com/Joshua-Data-Wizard/PyRealEstate/main/docs/images/sales_chasing_unit_value.png)

A significant difference above the tolerance says "investigate for sales chasing", because the sold and unsold
properties may simply differ (newer, larger, better located): check that the property mix is comparable.

## B.3: is the study of sales the assessor could see better than the one of later sales?

```python
split = sc.Split_Sample_Comparison(sales["Adjusted_Price"], sales["Appraised_Value"], sales["Sale_Date"],
                                   cutoff_date="2026-01-01")
print(split)
split.plot()
```

```text
Split_Sample_Comparison(y, x, sale_date, cutoff_date, level_tolerance=5.0, cod_tolerance=20.0, significance_level=0.05)
```

Two ratio studies: one of the sales up to the date values could be changed (`cutoff_date`), one of the sales after it.
**The sale prices must be time-adjusted** (see [Time Trending](Time-Trending)). The Standard says chasing "is indicated
if a given statistic in the first study is statistically significantly better than in the second study and that the
difference is practically meaningful", but names no test, statistic or tolerance, so **the design here is the
library's own**, measured on simulations:

- **The level:** the median ratio, better when closer to 1.00; a Mann-Whitney test of the two studies' ratios; chasing
  indicated when significant and more than `level_tolerance` points better before the cutoff (B.1's 5).
- **The uniformity:** the COD, better when lower; a one-sided z-test on the logarithm of the COD built from Appendix
  D.6's own pieces; chasing indicated when significant and at least `cod_tolerance`% lower before the cutoff.

![Box plots of the sale ratios before and after the cutoff: the earlier study bunched at 1.00](https://raw.githubusercontent.com/Joshua-Data-Wizard/PyRealEstate/main/docs/images/sales_chasing_split_sample.png)

*Made-up data: 40% of the earlier sales appraised at their sale price. Both the level and the COD flag it.* If chasing
is indicated, the Standard says the second study's statistic "is still valid but the statistic in the first study
should be rejected": the conclusion names which to use.

## B.4: are the ratios bunched more tightly than honest appraisal allows?

```python
concentration = sc.Ratio_Concentration(sales["Sale_Price"], sales["Appraised_Value"])
print(concentration)
sc.Ratio_Concentration(sales["Sale_Price"], sales["Appraised_Value"], minimum_cod=8.0)
```

```text
Ratio_Concentration(y, x, minimum_cod=4.0)
```

Counts the share of ratios within ±2% of **the median ratio** and of **1.00** (chasing piles ratios up at exactly
1.00, which isn't the median when the level isn't 100%), and compares each with Table B.4.1's **critical proportion**:
the most that could be expected even from a very uniform assessment whose COD is `minimum_cod`, the lowest COD
achievable for the property type.

```text
standard deviation = 1.25 × minimum_cod          expected = chance a normal value is within ±2% / standard deviation
critical proportion = the whole percent just above the expected share (4% → 32%, 8% → 16%)
```

The library reproduces all 10 critical proportions of Table B.4.1. A share at or above it says "investigate for sales
chasing", never "detected": "further investigation should be conducted before concluding that sales chasing has
occurred". The Standard calls the default (32% for a 4% COD) "very conservative"; a higher `minimum_cod`, when you know
it, catches more. It needs **30 sales or more** ("the method should not be employed for sample sizes less than 30"):
with fewer, the shares are reported without a conclusion.

## B.5 and B.6: comparisons with independent values

- **B.5, mass appraisal techniques:** value the *unsold* parcels with an independent model, and run the ratio-study
  functions on them, with the independent values as the "sale prices":

  ```python
  from pyRealEstate import RealEstateMetrics as rem
  rem.Ratio_Study_Summary(unsold["Independent_Value"], unsold["Appraised_Value"])
  ```

- **B.6, independent value chasing:** compare the ratios of independently valued properties with those of sold ones,
  with `rem.Mann_Whitney` and a group label for each (see [Statistical Tests](Statistical-Tests)).

## Cautions

- **Detection, not proof.** Each check finds a pattern sales chasing would leave; physical changes, appeals, a changing
  market or a different property mix can leave the same pattern. Investigate before concluding.
- **Trimming can hide chasing.** Chased ratios bunch at 1.00, and the IQR method can then flag the honest sales as
  outliers (see [Outlier Trimming](Outlier-Trimming)). Run these checks on untrimmed sales.
- **An unusually low COD is itself a warning:** the Standard says CODs below its ranges "should be treated as a
  diagnostic warning", for example of sales chasing (Section 11.2.5); `COD_Conclusion` warns about it.
