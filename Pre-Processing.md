## Description: 
When beginning to create a model of any type pre processing is crucial. This module aims at helping in this process by offering several functions to help. 

***
##  Pandas_Missing_Data(df , Percent_Missing = -1)
This function accepts a pandas data frame and will return a pandas data frame with all the columns and the percent of missing data that can be found in that column. 
<br>
<br>

### Arguments

**df** - pandas data frame

<br>
<br>

**Percent_Missing** - is an optional argument that will set a lower bound of what percentage of data needs to be missing in order for it to be returned. For example  if Percent_Missing =25 this would return only the columns with 25% or more of missing data. 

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
If a predictor always has the same value in the data set it will not provide any predictive power. This function accepts a data frame and will return all the columns where the value does not change. The function also takes an optional second argument that will allow the method to return all predictors that do not have more unique values then what is set in the optional argument.

<br>
<br>

### Arguments

**df** - pandas data frame

<br>
<br>

**n_unique** - is an optional argument that will set the maximum number of unique values for a column to be returned. This argument is defaulted to 1 meaning the column always has the same value (constant). If the value is changed to 3 it would return all the columns where there are only 1, 2, or 3 unique values in the given column.  
<br>

example:
```
from pyRealEstate import Pre_Processing as RPP

# Parcel_Data - is a pandas data frame 

RPP.Pandas_Missing_Data(Parcel_Data )

RPP.Constant_In_Data(Parcel_Data)

RPP.Constant_In_Data(Parcel_Data , n_unique = 3)

```
***
## ID_in_Data( dataf )
If a predictor has a unique value for every observation there is a chance the model would use this as a unique identifier and would lead to a model not really learning patterns in the data. This function given a data frame will return all the columns where they have all unique values potentially causing the column to be a unique identifier.    

<br>
<br>

### Arguments

**df** - pandas data frame

<br>
<br>


example:
```
from pyRealEstate import Pre_Processing as RPP

# Parcel_Data - is a pandas data frame 

RPP.ID_in_Data(Parcel_Data)

```