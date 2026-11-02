# Outlier Trimming

Outlier ratios (very low or very high ratios compared with the rest) can come from data errors, non-market sales, or a
mismatch between the property sold and the property valued, and one extreme ratio can control some statistics. The
Standard says outliers should be identified, scrutinized to correct errors, and **trimmed if necessary** (Section 6.3,
Appendix C). pyRealEstate offers the Standard's recommended method and the Florida Department of Revenue's fixed
limits, both as building blocks that work with every other function, and as trimmed versions of the
[Ratio Study Summary](Ratio-Study-Summary).

```python
from pyRealEstate import RealEstateMetrics as rem

y, x = sales["Sale_Price"], sales["Appraised_Value"]

trimmed = rem.Trim_Outliers(y, x)                      # 1.5 × IQR (Appendix C)
print(trimmed)                                         # the method, the trim points, every trimmed sale
trimmed.trimmed_sales                                  # a DataFrame: each trimmed sale, labeled by its row
rem.COD(trimmed.sale_price, trimmed.appraised_value)   # any statistic of the kept sales
```

## The Standard's IQR method (Appendix C)

```text
Trim_Outliers(y, x, iqr_multiplier=1.5, log_ratios=False)
```

The steps of Appendix C.4:

```text
first quartile  = the ratio at position 0.25 n + 0.25, in order (counted from 1, interpolated)
third quartile  = the ratio at position 0.75 n + 0.75
IQR             = third quartile − first quartile
lower trim point = first quartile − iqr_multiplier × IQR
upper trim point = third quartile + iqr_multiplier × IQR
```

Ratios below the lower or above the upper trim point are trimmed; a ratio exactly on a trim point is kept. These are
the Standard's own quartiles, **not numpy's default ones**, and the library reproduces Appendix C.4's worked example
exactly: 14 ratios, quartiles 0.830 and 1.225, trim points 0.238 and 1.818, the two highest ratios trimmed, the COD
falling from 32.271 to 15.649.

- **`iqr_multiplier`:** the Standard's two common choices are 1.5, which "can often be expected to flag approximately
  5% of ratios", and 3.0, which flags "approximately 1% of ratios which are the most extreme outliers" (C.1).
- **`log_ratios=True`** finds the outliers among the logarithms of the ratios. Ratios are often skewed to the right, so
  the Standard says "it is advisable to apply an appropriate transformation", for example logarithms, which "identify
  fewer high and more low ratios as outliers" (C.1). The trim points are still reported as ratios.

## The Florida Department of Revenue's limits

```python
rem.Trim_Outliers_FDOR(y, x)                           # keeps ratios from 0.30 to 1.70
rem.Trim_Outliers_FDOR(y, x, ratio_limits=(0.50, 1.50))
```

```text
Trim_Outliers_FDOR(y, x, ratio_limits=(0.30, 1.70))
```

Keeps the sales whose ratio is from 0.30 to 1.70 (both included), the limits the Florida DOR uses for outliers in its
ratio studies, so Florida property appraisers can reproduce them. **This is Florida's rule, not the IAAO's:** the
Standard cautions that "trimming outliers using arbitrary limits, for example, eliminating all ratios less than 50
percent or greater than 150 percent, tends to distort results and should not be employed" (C.4), and recommends the
IQR method. It also lets an oversight agency set uniform trimming procedures (Section 13.3.3.5), which is what the
DOR's limits are. Fixed limits trim more as values get less uniform: in simulations they trimmed 0–1.4% of samples
with a COD near 13, and about 9% with a COD near 28.

## What you get back

Both return an `OutlierTrimResult`:

| Attribute | |
|---|---|
| `sale_price`, `appraised_value` | the kept sales, as pandas Series labeled by their rows in your data |
| `trimmed_sales` | the trimmed sales: `Sale_Price`, `Appraised_Value`, `Sale_Ratio`, labeled by row |
| `lower`, `upper` | the trim points |
| `n_sales`, `n_trimmed`, `n_kept`, `percent_trimmed` | the counts (before trimming, the data checks' usable sales) |
| `n_left_out` | the sales the [data checks](Data-Checks) left out before trimming |
| `method` | e.g. '1.5 x IQR (Appendix C)' |

## Cautions from the Standard

- **Trimming is "not mandatory"**, and "Outliers should never be removed simply to generate better ratio statistics"
  (Appendix C). Scrutinize outliers and correct errors first (C.2).
- **Trim once.** "Outlier trimming should only occur as the result of a single procedure, not as the cumulative result
  of repetitive rounds" (C.4). The library trims once, after the data checks.
- **No more than 10%.** "For samples of less than 30, no more than 10 percent (20 percent in the most extreme cases)";
  5 to 10 percent for larger samples (C.5). When more than 10% would be trimmed, the library trims anyway and warns, so
  you can review the sales. (The Standard's own worked example trims 2 of 14 ratios, 14.3%, so it gets the warning.)
- ⚠️ **Tightly bunched ratios fool the IQR method.** The Standard warns that in low-dispersion samples "the IQR could
  identify a large proportion of the sample as 'outliers'" (C.5). This is how **sales chasing** can hide behind
  trimming: in simulations where half of 60 sales were appraised at exactly their sale price, 1.5 × IQR trimmed about a
  third of the sample, the *honest* sales, and the trimmed study looked better. The warning names this case. See
  [Sales Chasing](Sales-Chasing).
- **Report it.** "If a trimming method has been used ... this fact must be stated in ratio study reporting, and
  outliers removed should be identified" (C.4); and statistics of trimmed sales "cannot be compared to those from
  untrimmed distributions or interpreted in the same way" (Section 13.3.3.5). The trimmed summaries do both.

## The trimmed summaries

```python
rem.Ratio_Study_Summary_Trimmed(y, x, property_type="residential")
rem.Ratio_Study_Summary_Trimmed(y, x, iqr_multiplier=3.0, log_ratios=True)
rem.Ratio_Study_Summary_Trimmed_FDOR(y, x)
```

Every statistic of the [Ratio Study Summary](Ratio-Study-Summary), on the kept sales (the VEI too: the Standard says to
"remove any valid outliers" before a vertical equity analysis, Appendix E.8), with the trimming stated in the heading,
a "Sales trimmed (outliers)" row with the count and percentage, and the trimmed sales in `summary.trimmed_sales`.
