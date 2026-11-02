# Vertical Equity

Are low-value and high-value properties appraised at the same level? When low-value properties are appraised at a
higher percentage of market value than high-value ones, assessment is **regressive**; the other way around, it is
**progressive**. The Standard asks that valuations be "neither significantly regressive nor progressive" (Section
8.2). pyRealEstate has its three measures: the **VEI**, the Standard's preferred one, the **PRB** and the **PRD**.

```python
from pyRealEstate import RealEstateMetrics as rem

y, x = sales["Sale_Price"], sales["Appraised_Value"]
```

## The Vertical Equity Indicator (VEI, Appendix E)

```python
vei = rem.VEI(y, x)
print(vei)                       # the VEI, its interval, the verdict, and the value groups
vei.vei, vei.ci_lower, vei.ci_upper, vei.conclusion
vei.plot()                       # the summary chart: the interval against ±10%, and the groups' box plots
vei.plot(kind="test")            # just the interval
vei.plot(kind="groups")          # just the box plots
```

```text
VEI(Sale_Amount, Appr_Value, confidence_level=0.90, ranking_method="R7", kruskal_wallis=False, show_plot=False)
```

**How it works** (the 2026 Standard, Appendix E):

1. Each sale gets a **market value proxy**, halfway between its sale price and its appraised value at market level:
   0.5 × sale price + 0.5 × appraised value ÷ median ratio. (Ranking by sale price alone would bias the result toward
   regressivity.)
2. The sales are ranked by the proxy and split into **value groups**: 2 groups up to 50 sales, 4 up to 500, 10 above
   (Table E.3.1), by the R7 rank method (or `ranking_method="R6"`).
3. **VEI = 100 × (median ratio of the highest group − median ratio of the lowest group) ÷ overall median ratio**, with
   a 90% confidence interval from the groups' medians.
4. **The verdict** (Table E.7.1): a VEI within ±10% is acceptable; outside ±10% but with an interval that overlaps the
   range, it is not significant; with the whole interval beyond −10% it is **'Regressive'** (higher values
   under-appraised), and beyond +10% **'Progressive'**.

![The VEI test: the VEI and its confidence interval against the ±10% range](https://raw.githubusercontent.com/Joshua-Data-Wizard/PyRealEstate/main/docs/images/vei_test.png)

![The sale ratios of the four value groups, the first and last highlighted](https://raw.githubusercontent.com/Joshua-Data-Wizard/PyRealEstate/main/docs/images/vei_groups.png)

*Made-up data: a VEI of −12% whose interval overlaps the range, so not significant.*

- The VEI needs **at least 20 sales**; with fewer it is NaN, with a warning.
- Sales with an appraised value of 0 or less are left out of the VEI (its interval uses logarithms), with a warning.
- The report notes when a middle group has a more extreme median ratio than the first or last (the VEI compares only
  those two), which the Standard suggests noting and reviewing (Appendix E.4).
- `kruskal_wallis=True` also tests whether the value groups' ratios differ ([Statistical Tests](Statistical-Tests)).
- Just the numbers: `rem.VEI_Lower(y, x)`, `rem.VEI_Upper(y, x)`, `rem.VEI_Conclusion(y, x)`.

**Changed in 0.3.0:** the VEI was rewritten to the 2026 Standard and returns a result object. 0.2.x followed an earlier
draft method and returned a tuple, and its numbers differ; to reproduce past results, use
`pip install pyRealEstate==0.2.1`.

## The price-related bias (PRB)

```python
rem.PRB(y, x)                                   # the coefficient
rem.PRB_Lower(y, x), rem.PRB_Upper(y, x)        # its 90% confidence interval
rem.PRB_Conclusion(y, x)                        # 'PASS' or 'FAIL'
```

```text
proxy = 0.5 × sale price + 0.5 × appraised value ÷ median ratio
regress (ratio − median) ÷ median on log2(proxy):  the PRB is the slope
```

The PRB is the relative change in the ratios each time value doubles: a PRB of −0.04 means ratios fall about 4% with
each doubling. The Standard's range for good equity is −0.05 to 0.05 (Section 11.2.6). **`PRB_Conclusion` is 'FAIL'
only when the whole confidence interval lies outside ±0.05**, following the Standard's principle of not concluding
non-compliance from a point estimate. The PRB needs 3 or more sales (None otherwise).

## The price-related differential (PRD)

```python
rem.PRD(y, x)                   # mean ratio ÷ weighted mean ratio
```

The Standard's range for good equity is 0.98 to 1.03 (Section 11.2.6); above 1 suggests regressivity, below 1
progressivity. The Standard warns that the PRD "is highly influenced by value and ratio outliers", and says this is the
last edition in which the PRD is an acceptable measure (footnote 2 of Section 11): prefer the VEI.
