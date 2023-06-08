## Description: 
When beginning to create a model of any type pre processing is crucial. This module aims at helping in this process by offering several functions to help in the process 

***
##  Pandas_Missing_Data(df , Percent_Missing = -1)
This function accepts a pandas data frame and will return a pandas data frame with all the columns and the percent of missing data that can be found in that column 
<br>
<br>
df - pandas data frame
<br>
<br>
Percent_Missing - is an optional argument that will set a lower bound of what percentage of data needs to be missing in order for it to be returned. For example  is Percent_Missing =25 would return only the columns with 25% or more of missing data. 
<br>
<br>
example:
```
from pyRealEstate import Pre_Processing as RPP

# Parcel_Data - is a pandas data frame 

RPP.Pandas_Missing_Data(Parcel_Data )

RPP.Pandas_Missing_Data(Parcel_Data , Percent_Missing= 25)

```
***
## Constant_In_Data(df , n_unique = 1)
If a predictor has all the same value in the data set it will not provide any predictive power. This function accepts a data frame and will return all the columns where the value does not change.