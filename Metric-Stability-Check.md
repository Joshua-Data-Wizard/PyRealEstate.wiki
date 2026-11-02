# Metric Stability Check

In most markets, sale prices are skewed: the median home might sell for \$300,000, with a few sales of \$5,000,000 or
more. A model that misses one or two of those can look bad on dollar-based metrics like RMSE and R², even when it
values the typical home well. `Metric_Stability_Check` makes this visible: it splits the sales into random folds,
calculates every metric on each fold, and rates how far apart the folds' values are. A metric that holds steady
describes the typical sale; one that swings depends on a few sales.

```python
from pyRealEstate import RealEstateMetrics as rem

y, x = sales["Sale_Price"], sales["Appraised_Value"]

stability = rem.Metric_Stability_Check(y, x)
stability                       # in a notebook: the table, with 🟢 🟡 🟠 🔴
print(stability)                # in a terminal: the same table, with the ratings as words
stability.stability["RMSE"], stability.range_percent["COD"]
```

```text
Metric_Stability_Check(y, x, n_folds=5, cutoffs=(5, 15, 35), random_state=0, stratify=None)
```

## What it shows

For 1,000 made-up sales whose model mis-values two \$5–8M sales:

```text
Metric                                All sales    Fold 1    Fold 2   Fold 3   Fold 4   Fold 5     Range  Stability
Median ratio                             0.9972    0.9926    0.9954   1.0145   0.9861   0.9947      2.9%  Stable
PRD                                       1.022     1.045     1.029    1.007    1.010    1.016      3.7%  Stable
RMSE                                   $117,383  $193,059  $150,464  $51,475  $58,683  $53,753    275.1%  Very unstable
R-squared                                0.8693    0.8537    0.8441   0.9207   0.9046   0.9462     12.1%  Moderate
```

The two folds that hold a mansion have an RMSE of \$193K and \$150K; the others, about \$53K. The median ratio doesn't
notice them.

- **The metrics:** the median, mean and weighted mean ratios, the COD, the coefficient of concentration, the MAPE,
  MdAPE, PE10 and PE20, the PRD, PRB and VEI, the RMSE and R², each calculated by its own function on all the sales
  and on each fold.
- **The range:** (highest − lowest) ÷ lowest of the folds' values, in percent.
- **The rating**, by `cutoffs`: 🟢 Stable up to 5%, 🟡 Moderate up to 15%, 🟠 Unstable up to 35%, 🔴 Very unstable
  above (a range exactly on a cutoff takes the steadier band).
- **Not rated:** the PRB and VEI, which cross zero (a relative range means nothing for them: their range is shown in
  absolute terms); and any metric with a fold value at or below 0 (R² can be negative) or not calculated (the VEI needs
  20 sales per fold; a warning names them).

## Reading it carefully

**Folds vary more than the whole study.** Each fold holds only 1/`n_folds` of the sales, so its metrics carry more
sampling noise: the ranges roughly halve each time the sales per fold quadruple. In simulations of a market with a
median price of \$300,000 (8% error in the prices, 10% in the values), the typical range across 5 folds was:

| Metric | No extreme sales: 250 / 1,000 / 5,000 sales | With 0.2% \$4–8M sales valued at 60% |
|---|---|---|
| Median ratio | 5.1 / 2.6 / 1.2% | 5.3 / 2.6 / 1.2% |
| Weighted mean | 5.0 / 2.5 / 1.1% | 13.9 / 5.5 / 2.5% |
| COD | 26.3 / 13.0 / 5.7% | 27.1 / 12.4 / 5.8% |
| MdAPE | 42.3 / 20.2 / 8.9% | 42.2 / 20.2 / 8.9% |
| PRD | 2.3 / 1.2 / 0.6% | 11.8 / 4.3 / 2.2% |
| RMSE | 54 / 24 / 11% | 735 / 339 / 136% |
| R² | 6.1 / 3.1 / 1.5% | 16.3 / 12.9 / 7.7% |

So **a COD or MdAPE rated Unstable on folds of a few hundred sales is often just sampling noise**, true of a small fold
but not of the whole study, while an RMSE that jumps when a few sales are expensive shows how much it depends on them.
Compare the ratings with and without your most expensive sales, or across settings, rather than reading one color
alone. For the reliability of the whole study's statistics, use their confidence intervals (Appendix D; the
[Ratio Study Summary](Ratio-Study-Summary)).

## Options

- **`n_folds`:** 5 by default; fewer folds give each fold more sales (less noise).
- **`random_state`:** 0 by default, so the same data give the same folds every time; `None` gives different folds each
  run.
- **`stratify`:** a group label for each sale (a neighborhood, a value class), so each fold gets an even share of every
  group:

  ```python
  rem.Metric_Stability_Check(y, x, n_folds=10, stratify=sales["Neighborhood"])
  ```

  A missing label is a group of its own, so stratifying never changes which sales are used. The folds are otherwise
  random, not balanced by price: balancing would hide the very effect of a few expensive sales.

## Using the result

| | |
|---|---|
| `stability.values` | a DataFrame: each metric on all the sales and on each fold |
| `stability.range_percent`, `.range_absolute`, `.stability` | the ranges and the ratings, by metric |
| `stability.fold` | the fold of each sale, labeled by its row |
| `stability.to_frame()` | everything in one DataFrame, for Excel |
| `stability.to_markdown()` | the table as markdown |
