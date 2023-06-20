# This Page documents the functions that are available in pyRealEstate to evaluate an AVM's ( Automated Valuation Models Performance) 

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
## COD(sale , appr)
COD stands for the coefficient of dispersion and is used to measure horizontal equity in real estate, according to the IAAO in non homogenous areas it is ideal to have this below 15 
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
The PRD stands for Price Related Differential and is used by the IAAO to measure vertical equity. According to IAAO standards it is ideal to have this metric between .97 and 1.03 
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
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. This functions returns the PRB value if it is statistically significant at the 95% Confidence level.  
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
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. This functions returns the lower limit of the confidence interval for the coefficient of the regression model created for the PRB. NOTE if the Confidence interval contains zero then we know that PRB is not statistically significant.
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
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. This functions returns the upper limit of the confidence interval for the coefficient of the regression model created for the PRB. NOTE if the Confidence interval contains zero then we know that PRB is not statistically significant.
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
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. It is accepted Practice to consider a model passing based on the PRB if the regression coefficient is not statistically significant at 95% confidence level or if the coefficient is statistically significant and between -.05 and .05 . Otherwise the model is considered to fail the PRB. One can say that a model fails if the coefficient is greater then .05 or less then -.05 and is found to be statistically significant at the 95% confidence level. This function gives you the direct conclusion.     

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