# Welcome to the pyRealEstate wiki 🏠

**pyRealEstate** is an open-source Python library for everyone in mass appraisal: assessors and appraisers checking
their values, modelers building and testing automated valuation models (AVMs), and oversight agencies reviewing ratio
studies. Pass in sale prices and appraised values, and get the statistics of a ratio study with confidence intervals,
plain-English verdicts, and tables and charts ready for a report.

pyRealEstate tries to follow the IAAO's *Standard on Ratio Studies* (2026) to the best of its ability, and each
ratio-study function's documentation names the section it follows. It is an independent project, not affiliated with
or endorsed by the IAAO.

## Start here

```bash
pip install pyRealEstate
```

```python
import pandas as pd
from pyRealEstate import RealEstateMetrics as rem

sales = pd.read_csv("sales.csv")      # one row per sale
summary = rem.Ratio_Study_Summary(sales["Sale_Price"], sales["Appraised_Value"], property_type="residential")
summary                               # in a notebook: a formatted table
print(summary)                        # anywhere else: the same table as text
```

That one call gives the level, uniformity, accuracy and vertical-equity statistics of a ratio study, each with its
confidence interval and verdict. See [Ratio Study Summary](Ratio-Study-Summary) for what every line means.

## The pages

| Page | What it answers |
|---|---|
| [Ratio Study Summary](Ratio-Study-Summary) | Every statistic of a ratio study in one table, untrimmed or trimmed |
| [AVM Evaluation Metrics](AVM-Evaluation-Metrics) | Level, uniformity and accuracy, with confidence intervals; does the COD meet the Standard? |
| [Vertical Equity](Vertical-Equity) | Are low- and high-value properties appraised alike? The VEI, PRB and PRD |
| [Statistical Tests](Statistical-Tests) | Are the ratios normal? Are groups appraised at the same level? |
| [Outlier Trimming](Outlier-Trimming) | The Standard's IQR method (Appendix C) and Florida's ratio limits |
| [Metric Stability Check](Metric-Stability-Check) | Which metrics are a few unusual sales pushing around? |
| [Sales Chasing](Sales-Chasing) | Were sold properties revalued from their sale prices? (Appendix B) |
| [Time Trending](Time-Trending) | Adjusting sale prices to a target month |
| [Pre Processing](Pre-Processing) | Quick data-quality checks of a DataFrame |
| [Data Checks](Data-Checks) | How the library handles missing, zero and unusual values |
| [What's New in 0.3.0](Whats-New-in-0.3.0) | Everything that changed, and upgrading from 0.2 |

## Conventions used everywhere

- **The sale price comes first, then the appraised value:** `rem.COD(sale_prices, appraised_values)`. The sale ratio
  is appraised value ÷ sale price. Swapping them silently inverts every ratio, so the order matters.
- **Inputs** can be pandas Series, numpy arrays or lists. Sale prices and values are paired by position.
- **The modules:**

  ```python
  from pyRealEstate import RealEstateMetrics as rem   # ratio-study statistics, tests, trimming, summaries
  from pyRealEstate import Sales_Chasing as sc        # Appendix B
  from pyRealEstate import Time_Trending as tt        # time-adjustment models
  from pyRealEstate import Pre_Processing as pp       # data-quality helpers
  ```

- **Results** of the bigger functions are objects: `print()` them for a plain-English report, read their attributes
  (`result.conclusion`), and in a notebook the summaries and the stability check show themselves as tables.
- **Every function is documented in detail** (what it answers, the formula, the Standard's section, the edge cases, an
  example): `help(rem.COD)`, or hover over it in your editor.

## Found a problem, or have an idea?

Please [open an issue](https://github.com/Joshua-Data-Wizard/PyRealEstate/issues). If something doesn't match the
Standard, or your jurisdiction does it differently, we would love to hear about it.
