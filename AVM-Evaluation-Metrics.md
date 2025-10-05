# This page documents the functions that are available in pyRealEstate to evaluate an AVM's (Automated Valuation Models) Performance 

***

## weighted_Mean_Sale_Ratio(sale, appr) 
This function returns the weighted mean sales ratio where 
<br>
<br>
### Arguments
**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>

### Example:

```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.weighted_Mean_Sale_Ratio(sale, appr)
```

***
## COD(sale, appr)
COD stands for the coefficient of dispersion and is used to measure horizontal equity in real estate. According to the IAAO in non homogenous areas it is ideal to have this below 15. 
<br>
<br>
### Arguments
**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>

### Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.COD(sale, appr)
```
***
## PRD(sale, appr)
The PRD stands for Price Related Differential and is used by the IAAO to measure vertical equity. According to IAAO standards, it is ideal to have this metric between .97 and 1.03. 
<br>
<br>
### Arguments
**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>

### Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.PRD(sale, appr)
```

***
## PRB(sale, appr)
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. This function returns the PRB value if it is statistically significant at the 95% confidence level.  
<br>
<br>
### Arguments
**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>

### Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.PRB(sale, appr)
```


***
## PRB_Lower (sale, appr)
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. This functions returns the lower limit of the confidence interval for the coefficient of the regression model created for the PRB. NOTE if the confidence interval contains zero then we know that PRB is not statistically significant.
<br>
<br>
### Arguments
**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>

### Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.PRB_Lower(sale, appr)
```

***
## PRB_Upper (sale, appr)
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. This function returns the upper limit of the confidence interval for the coefficient of the regression model created for the PRB. NOTE if the confidence interval contains zero then we know that PRB is not statistically significant.
<br>
<br>
### Arguments
**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>

### Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.PRB_Upper(sale, appr)
```

***
## PRB_Conclusion (sale, appr)
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. It is accepted practice to consider a model passing based on the PRB if the regression coefficient is not statistically significant at 95% confidence level or if the coefficient is statistically significant and between -.05 and .05. Otherwise the model is considered to fail the PRB. One can say that a model fails if the coefficient is greater then .05 or less then -.05 and is found to be statistically significant at the 95% confidence level. This function gives you the direct conclusion.     

<br>
<br>

### Arguments

**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>
Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.PRB_Conclusion (sale, appr)
```


***
## DOR_SUMMARY_Statistics(sale, appr)
When approving values the DOR considers weighted Mean, COD, PRD and PRB. This function will quickly generate all of these metrics as well as provide warnings to values of these metrics that the DOR might be concerned about.      

<br>
<br>

### Arguments

**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
<br>

### Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.DOR_SUMMARY_Statistics(sale, appr)
```

***
## VEI(sale, appr, confidence_level = 0.90, Sales_Ratio_Accuracy = 3 , show_plot = False )
This function creates four outputs 
- a pandas data frame in which the raw sale ratio , rounded sale ratio, market proxy value and the market group for the VEI calculation are attached to the sales themself
- a pandas data frame of the median information and confidence intervals for the groups created to calculate the VEI 
- a Numpy float of the VEI score 
- a Numpy float of the vertical equity significance, if the Confidence interval for the first and last group overlap this score will return 0

If you would like to visually see the boxplots from the VEI score you can set show_plot to True    

<br>
<br>

### Arguments

**sale** - the parcel sales 
<br>
**appr** - the appraised parcel values 
<br>
**confidence_level** - the confidence level used in creating the upper and lower bounds for the groups created in the VEI 
<br>
**Sales_Ratio_Accuracy** - When calculating the Sales Ratio how many decimal places to use 
<br>
**show_plot** - Generate a boxplot of the market value groups.
<br>
<br>

### Example:

 ```
import numpy as np 
import pandas as pd
from pyRealEstate import RealEstateMetrics

Appr_Value = [240000
,144000
,392000
,199200
,340800
,472000
,336000
,284800
,436000
,191200
,225000
,194000
,481600
,338400
,164800
,252800
,945000
,280000
,407000
,423000
,306800
,236800
,361000
,290400
,235200
,415000
,381000
,380000
,875000
,680000
,329000
,457000
,516000
,295200
,580000
,840000
,640000
,660000
,354000
,800000
,390000
,800000
,469000
,1000000
,920000
,527000
,800000
,786000
,496000
,1000000
,320000
,960000
,952000
,327200]
Sale_Amount = [690000
,296250
,787500
,372000
,574500
,795000
,559500
,465000
,693600
,298500
,350000
,295000
,732000
,495000
,237000
,352500
,1289000
,379000
,540000
,560000
,390000
,300000
,450000
,345000
,277500
,485000
,442000
,435000
,998000
,772500
,365000
,487000
,547500
,300000
,580000
,840000
,622500
,637500
,340000
,750000
,352500
,705000
,410000
,859500
,787500
,440000
,648000
,630000
,388500
,765000
,243750
,720000
,705000
,240000]

Appraisal_data = pd.DataFrame({'Appr_Value':Appr_Value,'Sale_Amount':Sale_Amount})
Sale_Ratio_Data, Group_Data , VEI_Score , VEI_Sig =  RealEstateMetrics.VEI(Appraisal_data['Appr_Value'],Appraisal_data['Sale_Amount'], show_plot = True)
```