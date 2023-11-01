In creating Automated Valuation Models (AVM's) for real estate it is key to capture time trends in the market. There are typically two major approaches. One is to model the time trend and then to adjust the sales based on the time adjustment rate. The other option is to include time directly in the model. If one wishes to take the first approach this library is to assist in the finding of the time adjustment rates.

***

# SPPSF_Polynomial_Time_Model () _Class_  
SPPSF_Polynomial_Time_Model is not a function but a class that will create an instance to generate Time Adjustments for Sale price per square foot rates over a time variable; particularly months. This class contains methods to fit the model, create plots to view the time trend, and return the model as stats model fitted OLS object. One of the key advantages of using this class to create time adjustments is that it will automatically try to find an appropriate polynomial fit to the data and use that to fit a corresponding Ordinary Least Squares OLS statsmodels as well as create a data frame to store the results. Below are the functions inside the class as well as an example at the end to provide a complete end to end walk through of using pyRealEstates time trending. 

## fit(SPPSF , Time_, return_model = False)
The fit function when provided two pandas series one being sales price per square foot values (SPPSF_) and months(any time interval) since current date( Time_) will automatically begin a process trying to find the best polynomial fit to the time trend of the sales while ensuring there is no overfitting by limiting the order of the polynomial to always be less then the number of rows in the data and more importantly ensuring the model with the highest BIC (Bayesian Information Criterion) score is retained. The fit function also has an optimal argument to have the OLS object from Statsmodels returned. 

<br>

### Arguments

**SPPSF** - (pandas series) the sales price per square foot of parcels 
<br>
**Time_** - (pandas series) the number of months (or any time unit) since the current month
<br>
**return_Model**- (bool) an optional argument to return the OLS model that the class has created by fitting the data 
<br>


## trend_summary( )
Once a Time trend model has been created by the fit function this function can be called to give the summary of the best fit polynomial function for time trending sales.
<br>
<br>

## Display_Time_Trend( )
Once a time trend model has been created by the fit function this function can be called and a plot will be generated to show the time trend created by the model. 
<br>
<br>


## Adjustment_Rate_Return( as_pandas = False)
Once a Time trend model has been created by the fit function this function can be called. This will provide the time adjustment rate for each month that then can be applied to the sales to make a time adjustment before creating an AVM model. The function has an optional argument as_pandas which allows the rates to be returned as an array or a pandas data frame.

<br>
<br>

### Arguments

**as_pandas** - (bool) this is an optional argument that is defaulted to false which will return the months and their sale time adjustment as an array. If the argument is switched to True, the time trending will be returned as a pandas data frame if preferred.  
<br>
<br>


## to_dict( precision = system , factor_type = decimal.Decmial )
when setting the price of a comparable property the month the property was sold needs to be adjusted to a specific point in time. This point in time is determined by the assessors office. The method converts the data into a dictionary and thus a comparable is able to have it sales price adjusted easier.
This method returns a dictionary.

<br>
<br>

### Arguments

**precision** - (int) this is an optional argument controls how many decimal places the factor generated from time trending is rounded to   
<br>
**factor_type** - (type) this is an optional argument controls the type in which the factor is returned 

<br>
<br>



## Example:

```
import datetime
from dateutil import relativedelta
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

# Getting a Time Adjusted Sale Price for a specific property 

end_date = datetime.datetime(month=6, day=30, year=2022)
sale_date = datetime.datetime(month=7, day=6, year=2021)

Sale_Price = 100000

delta = relativedelta.relativedelta(end_date, sale_date)
months = delta.months + (delta.years * 12)

time_trend_factors = Trend_Model.to_dict( 8, float )
factor = time_trend_factors[months]

time_adjusted_sale_price = Sale_Price * factor

time_adjusted_sale_price


```

***

# SPPSF_Machine_Learning_Time_Model ( model_Type = 'Random Forest', Return_Gaussian_Smoothing = False , Smoothing_Sigma= 2 , model_params = {'random_state' : 42 , 'min_child_samples': 20 }  ) _Class_  
Similar to SPPSF_Polynomial_Time_Model the SPPSF_Machine_Learning_Time_Model is a class that will create an instance to generate Time Adjustments for Sale price per square foot rates over a time variable; particularly months. However, unlike SPPSF_Polynomial_Time_Model this class uses machine learning to create the time trend. Upon instantiating the class the user has the ability to select the machine learning regressor algorithim (currently Random Forest and LGBM are supported) apply Gaussian Smoothing to the model, control the smoothing, and set the hyperparameters for the model. This class contains methods to fit the model, create plots to view the time trend, return the trend model itself, as well as create a data frame to store the results. Below are the functions inside the class as well as an example at the end to provide a complete end to end walk through of using pyRealEstates time trending. 

<br>

### Arguments
**model_Type** - (string) Allows for the selection of which machine learning regressor to use (Random Forest, LGBM) the default is Random Forest
<br>
<br>
**Return_Gaussian_Smoothing** - (bool)  The machine learning model predictions might capture more detailed nuisances then the regression models, this allows for gaussian smoothing to be applied to the machine learning models predictions. Default is False. 
<br>
<br>
**Smoothing_Sigma** - (float) The sigma for the gaussian smoothing can be set with this argument. The default value is 2.
<br>
<br>
**model_params** - (dict) this allows for manually setting the hyperparameters of the machine learning model for time trending. The default value is _{'random_state' : 42 , 'min_child_samples': 20 }_

## fit(SPPSF , Time_, return_model = False)
The fit function when provided a pandas series for sales price per square foot values (SPPSF_) and months(any time interval) as a pandas dataframe will automatically begin to fit the machine learning regressor to the time trend of the sales. The fit function also has an optimal argument to have the model object returned

<br>

### Arguments

**SPPSF** - (panda series) the sales price per square foot of parcels 
<br>
**Time_** - (pandas dataframe) the number of months (or any time unit) since the current month
<br>
**return_Model**-(bool) an optional argument to return the OLS model that the class has created by fitting the data 
<br>


## trend_summary( )
Once a time trend model has been created by the fit function, this function can be called to give the hyperparameters used while fitting the model.
<br>
<br>

## Display_Time_Trend( )
Once a time trend model has been created by the fit function, this function can be called and a plot will be generated to show the time trend created by the model as well as the smoothed gaussian curve if chosen upon instantiation. 
<br>
<br>


## Adjustment_Rate_Return( as_pandas = False)
Once a time trend model has been created by the fit function this function can be called. This will provide the time adjustment rate for each month (any time interval) that then can be applied to the sales to make a time adjustment before creating an AVM model. The function has an optional argument as_pandas which allows the rates to be returned as an array or a pandas data frame.

<br>
<br>

### Arguments

**as_pandas** - (bool) this is an optional argument that is defaulted to false which will return the months (any time interval) and their sale time adjustment as an array. If the argument is switched to true, the time trending will be returned as a pandas data frame if preferred.  
<br>
<br>


## to_dict( precision = system , factor_type = decimal.Decmial )
when setting the price of a comparable property the month the property was sold needs to be adjusted to a specific point in time. This point in time is determined by the assessors office. The method converts the data into a dictionary and thus a comparable is able to have it sales price adjusted easier. This method returns a dictionary.

<br>
<br>

### Arguments

**precision** - (int) this is an optional argument controls how many decimal places the factor generated from time trending is rounded to   
<br>
**factor_type** - (type) this is an optional argument controls the type in which the factor is returned 

<br>
<br>

```
import datetime
from dateutil import relativedelta
import decimal
import numpy as np 
import pandas as pd
from pyRealEstate import Time_Trending as RTT

# Parcel_Data - is a pandas data frame 
Parcel_Data_Trend = Parcel_Data.copy()

# Creating the Sales price per square foot predictor and the number of months since the current month predictor
Parcel_Data_Trend['SPPSF'] = Parcel_Data_Trend['Amount'] / Parcel_Data_Trend['BaseArea']
Parcel_Data_Trend['Months_Since_Current'] = Parcel_Data_Trend['TimeToSale']

# Random Forest Time Trending Model 
ML_Time_Model = RTT.SPPSF_Machine_Learning_Time_Model()

ML_Time_Model.fit(Parcel_Data_Trend['SPPSF'] , Parcel_Data_Trend[['Months_Since_Current']])

ML_Time_Model.trend_summary()

ML_Time_Model.Display_Time_Trend()

ML_Time_Model.Adjustment_Rate_Return()

ML_Time_Model.Adjustment_Rate_Return(as_pandas = True)

# Random Forest with Gaussian Smoothing
ML_Time_Model_Smoothing= RTT.SPPSF_Machine_Learning_Time_Model(Return_Gaussian_Smoothing= True 
                                                                , Smoothing_Sigma = 3 
                                                                , model_params ={'random_state' : 42 
                                                                                 , 'min_child_samples': 30 }
                                                               )

 
ML_Time_Model_Smoothing.fit(Parcel_Data_Trend['SPPSF'] 
                            , Parcel_Data_Trend[['Months_Since_Current']] 
                             )

ML_Time_Model_Smoothing.trend_summary()

ML_Time_Model_Smoothing.Display_Time_Trend()

ML_Time_Model_Smoothing.Adjustment_Rate_Return()

ML_Time_Model_Smoothing.Adjustment_Rate_Return(as_pandas = True)

# Light GBM Time Trending Model 
ML_Time_Model_lgbm = RTT.SPPSF_Machine_Learning_Time_Model(model_Type = 'LGBM')

ML_Time_Model_lgbm.fit(Parcel_Data_Trend['SPPSF'] , Parcel_Data_Trend[['Months_Since_Current']] )

ML_Time_Model_lgbm.trend_summary()

ML_Time_Model_lgbm.Display_Time_Trend()

ML_Time_Model_lgbm.Adjustment_Rate_Return(as_pandas = True)

# Light GBM Time Trending Model with Gaussian Smoothing 
ML_Time_Model_lgbm_Smoothing = RTT.SPPSF_Machine_Learning_Time_Model(model_Type = 'LGBM' 
                                                                    , model_params ={'random_state' : 42 
                                                                                     , 'min_child_samples': 20 } 
                                                                    , Return_Gaussian_Smoothing= True 
                                                                    , Smoothing_Sigma = 3)

ML_Time_Model_lgbm_Smoothing.fit(Parcel_Data_Trend['SPPSF'] 
                                 , Parcel_Data_Trend[['Months_Since_Current']]
                                 )

ML_Time_Model_lgbm_Smoothing.trend_summary()

ML_Time_Model_lgbm_Smoothing.Display_Time_Trend()

ML_Time_Model_lgbm_Smoothing.Adjustment_Rate_Return()

ML_Time_Model_lgbm_Smoothing.Adjustment_Rate_Return(as_pandas = True)


# Getting a Time Adjusted Sale Price for a specific property 

end_date = datetime.datetime(month=6, day=30, year=2022)
sale_date = datetime.datetime(month=7, day=6, year=2021)

Sale_Price = 100000

delta = relativedelta.relativedelta(end_date, sale_date)
months = delta.months + (delta.years * 12)

time_trend_factors = ML_Time_Model_lgbm_Smoothing.to_dict( 8, float )
factor = time_trend_factors[months]

time_adjusted_sale_price = Sale_Price * factor

time_adjusted_sale_price

```