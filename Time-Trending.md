In creating Automated Valuation Models (AVM's) for real estate it is key to capture time trends in the market. There are typically two major approaches one is to model the time trend and then to adjust the sales based on the time adjustment rate. The other option is to include time directly in the model. If one wishes to take the first approach this library is to assist in the finding of the time adjustment rates.

***

# SPPSF_Polynomial_Time_Model () _Class_  
SPPSF_Polynomial_Time_Model is not a function but a class that will create an instance to generate Time Adjustments for Sale price per square foot rates over a time variable particularly months. This Class contains methods to fit the model , create plots to view the time trend, return the model as stats model fitted OLS object. One of the key advantages of using this class to create time adjustments is that it will automatically try to find a appropriate polynomial fit to the data and use that to fit a corresponding ordinary Least Squares OLS statsmodeles as well as create a data frame to store the results. Below are the functions inside the class as well as an example at the end to provide a complete end to end walk through of using pyRealEstates time trending. 

## fit(SPPSF , Time_, return_model = False)
The fit function when provided two pandas columns one being sales price per square foot values (SPPSF_) and months(any time interval) since current date( Time_) will automatically begin a process t try and find the best polynomial fit to the time trend of the sales while ensuring there is no overfitting by limiting the order of the polynomial to always be less then the number of rows in the data and more importantly ensuring the model with the highest BIC ( Bayesian Information Criterion) score is retained. The fit function also has an optimal argument to have the OLS object from Statsmodels returned 

<br>

### Arguments

**SPPSF** - the sales price per square foot of parcels 
<br>
**Time_** - the number of months( or any time unit) since the current month
<br>
**return_Model**- an optional argument to return the OLS model that the class has created by fitting the data 
<br>


## trend_summary( )
Once a Time trend model has been created by the fit function this function can be called to give the summary of the best fit polynomial function for time trending sales.
<br>
<br>

## Display_Time_Trend( )
Once a Time trend model has been created by the fit function this function can be called and a plot will be generated to show the time trend created by the model. 
<br>
<br>


## Adjustment_Rate_Return( as_pandas = False)
Once a Time trend model has been created by the fit function this function can be called. This will provide the time adjustment rate for each month that then can be applied to the sales to make a time adjustment before creating an AVM model. The function has an optional argument as_pandas which allows the rates to be returned as a an array or a pandas data frame

<br>
<br>

### Arguments

**as_pandas** - this is an optional argument that is defaulted to false which will return the months and there sale time adjustment as an array. If the argument is switched to True the time trending will be returned as a pandas data frame if prefered  
<br>
<br>


## Example:

```
import numpy as np 
import pandas as pd
from pyRealEstate import Time_Trending as RTT

# Parcel_Data - is a pandas data frame 
Parcel_Data_Trend = Parcel_Data.copy()

# Creating the Sales price per square foot predictor and the number of months since the current month predictor
Parcel_Data_Trend['SPPSF'] = Parcel_Data_Trend['Amount'] / Parcel_Data_Trend['BaseArea']
Parcel_Data_Trend['Months_Since_Current'] = Parcel_Data_Trend['TimeToSale']

# Instantiating the Time Trend Model
Trend_Model = RTT.SPPSF_Polynomial_Time_Model()

# Fitting and finding the optimal polynomial time trend model 
Trend_Model.fit(Parcel_Data_Trend['SPPSF'], Parcel_Data_Trend['Months_Since_Current'])

# Viewing Summary of the model 
Trend_Model.trend_summary()

# Viewing Time Trend Plot
Trend_Model.Display_Time_Trend()

# Getting time adjustment rate for the sales
Trend_Model.Adjustment_Rate_Return()

# getting time adjustments for sales as a pandas data frame 
Trend_Model.Adjustment_Rate_Return(as_pandas = True)

```

***