# Pre Processing

Three quick checks of a pandas DataFrame before modeling or a ratio study: which columns have missing values, which
hold only one value, and which look like IDs.

```python
from pyRealEstate import Pre_Processing as pp

pp.Pandas_Missing_Data(sales)                       # every column's missing values
pp.Pandas_Missing_Data(sales, Percent_Missing=0)    # only the columns with at least one missing value
pp.Constant_In_Data(sales)                          # columns with a single value
pp.ID_in_Data(sales)                                # columns with a different value in every row
```

## `Pandas_Missing_Data(dataf, Percent_Missing=-1)`

A table with one row per column of `dataf`: `column_name`, `missing_count` and `percent_missing` (0 to 100). Only the
columns whose percentage of missing values is greater than `Percent_Missing` are included: the default, -1, includes
every column; 0 only those with at least one missing value; 20 those missing more than 20%.

## `Constant_In_Data(dataf, n_unique=1)`

The names of the columns with at most `n_unique` distinct (non-missing) values, in their order in `dataf`. A column
with a single value can't explain anything in a model. Completely empty columns are always included.

## `ID_in_Data(dataf)`

The names of the columns whose values are all different, such as parcel or sale numbers. They identify rows rather
than describe them, so they are usually left out of a model. A column with any missing value is not included.

All three raise a `TypeError` if `dataf` is not a pandas DataFrame.
