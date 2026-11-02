# Data Checks

Real sales data has problems: missing prices, zeros typed in for unknown values, a sale price entered in thousands.
pyRealEstate checks the sales before every calculation, so a problem is **never silently turned into a wrong number**:
what can't be used is left out with a clear warning, what is unusual is kept with a warning, and what can't work at
all stops with an error.

## The rules (every ratio-study function)

| Problem | What happens |
|---|---|
| A missing (NaN) or infinite sale price or appraised value | the sale is **left out**, with a warning |
| A sale price of 0 or less | the sale is **left out**, with a warning (it can't form a ratio) |
| An appraised value of 0 or less | the sale is **kept**, with a warning to check it |
| Different lengths, empty inputs, inputs that are not numbers, or no usable sales | a `ValueError` that says what is wrong |

The warnings are `DataQualityWarning`s. Each says how many sales of each kind and **which rows**: the pandas index when
you pass Series (so the parcel IDs of a DataFrame indexed by them), otherwise the position.

```text
DataQualityWarning: pyRealEstate left out 2 of 400 sales that cannot form a sale ratio:
  - missing sale price: 1 (row 17)
  - sale price of 0: 1 (row 203)
The statistics use the remaining 398 sales.
```

Sale prices and appraised values are **paired by position**, so two columns of a filtered DataFrame always line up.

## A few functions add their own checks

- **The VEI** leaves out sales with an appraised value of 0 or less (its interval uses logarithms), and needs 20 sales.
- **Kruskal-Wallis and Mann-Whitney** leave out sales without a group label.
- **The confidence intervals** are NaN, with a warning that says why, when there are too few sales for them.
- **The summaries and the stability check** run many statistics on the same sales, but report each problem once.
- **The sales-chasing checks of sold vs unsold parcels** leave out a parcel whose prior value (B.1) or size (B.2) is
  missing, infinite, or 0 or less, or whose `sold` flag is missing; they keep a current value of 0 or less with a
  warning; and they raise an error if `sold` holds anything but True / False (or 1 / 0).
- **The time models** leave out a sale with a missing or non-positive price level, keep a sale after the target month
  (a negative month) with a warning, and give no factor (NaN) for a month whose fitted trend is 0 or less.

## Handling the warnings

They are ordinary Python warnings, so the usual tools work:

```python
import warnings
from pyRealEstate import RealEstateMetrics as rem
from pyRealEstate.RealEstateMetrics import DataQualityWarning

with warnings.catch_warnings():
    warnings.simplefilter("ignore", DataQualityWarning)     # quiet, for this block only
    cod = rem.COD(sales["Sale_Price"], sales["Appraised_Value"])

with warnings.catch_warnings():
    warnings.simplefilter("error", DataQualityWarning)      # stop at the first data problem instead
    cod = rem.COD(sales["Sale_Price"], sales["Appraised_Value"])
```

`DataQualityWarning` can be imported from `RealEstateMetrics`, `Sales_Chasing` or `Time_Trending`: it is the same
warning everywhere.
