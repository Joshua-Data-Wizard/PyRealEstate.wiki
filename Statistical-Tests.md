# Statistical Tests

Three questions the Standard's Table 6.3 lists tests for: are the sale ratios **normally distributed**, and are
**groups** of properties (neighborhoods, property classes, value ranges) appraised at the same level?

```python
from pyRealEstate import RealEstateMetrics as rem

y, x = sales["Sale_Price"], sales["Appraised_Value"]
```

Each returns a result object: `print()` it for a plain-English report, or read its attributes.

## Are the ratios normally distributed?

```python
result = rem.Normality_Test(y, x)                            # Shapiro-Wilk at 0.05
print(result)
result.conclusion, result.p_value, result.skewness, result.excess_kurtosis
rem.Normality_Test(y, x, method="anderson-darling")
rem.Normality_Test(y, x, method="dagostino-pearson", significance_level=0.10)
```

| `method` | Test | Needs |
|---|---|---|
| `"shapiro-wilk"` (default) | Shapiro-Wilk W, calculated by the library (Royston's method) | 3 sales |
| `"dagostino-pearson"` | D'Agostino-Pearson K² (scipy) | 8 sales |
| `"anderson-darling"` | Anderson-Darling A², calculated by the library | 8 sales |

The conclusion is "Not normally distributed" or "No significant departure from normality". Why it matters: when the
ratios are not normal, the mean-based statistics (the mean and weighted mean and their intervals) are less reliable
than the median and the COD (Section 6.2). Shapiro-Wilk's p-value is approximate above 5,000 sales (a warning says
so). The Standard's Table 10.2 says "Reject" for its 54 example sales without naming its test; none of these three
tests gives that result for them.

## Are several groups appraised at the same level? (Kruskal-Wallis)

```python
result = rem.Kruskal_Wallis(y, x, sales["Neighborhood"])
print(result)                    # H, the p-value, the conclusion, and each group's sales, median ratio and COD
result.groups                    # the table: Group, Sales, Median_Ratio, Mean_Rank, COD
```

A rank test, so it doesn't assume normal ratios (Table 6.3, Appendix F). The groups are paired with the sales by
position; a sale without a group label is left out, with a warning, and groups with fewer than 5 sales get a warning.

## Are two groups appraised at the same level? (Mann-Whitney)

```python
result = rem.Mann_Whitney(y, x, sales["Is_Condo"])
print(result)
result.p_value, result.p_value_method, result.share_higher
```

- With **50 sales or fewer**, the p-value is **exact**, ties included; above 50, the normal approximation with the tie
  and continuity corrections. (For small samples with tied ratios this differs from scipy's and R's defaults, on
  purpose: their exact methods ignore ties.)
- `share_higher` is the share of pairs (one sale from each group) in which the first group has the higher ratio.
- With three or more groups it raises an error that points to `Kruskal_Wallis`.
- The Standard names the test (Table 6.3, Appendix F) but gives no formula or worked example.

Mann-Whitney also powers the sales-chasing checks of [Sales Chasing](Sales-Chasing) (B.1, B.2, B.3, B.6).
