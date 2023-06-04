# This Page documents the functions that are available in pyRealEstate to evaluate an AVM's ( Automated Valuation Models Performance) 

***

## weighted_Mean_Sale_Ratio(sale, appr) 
This function returns the weighted mean sales ratio where 
<br>
<br>
### Arguments
sale - the parcel sales 
<br>
appr - the appraised parcel values 
<br>
<br>
example:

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
sale - the parcel sales 
<br>
appr - the appraised parcel values 
<br>
<br>
Example:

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
sale - the parcel sales 
<br>
appr - the appraised parcel values 
<br>
<br>
Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.PRD(sale, appr)
```

***
## PRB(sale, appr)
The PRB stands for Price Related Bias and is used by the IAAO to measure vertical equity. 
<br>
<br>
### Arguments
sale - the parcel sales 
<br>
appr - the appraised parcel values 
<br>
<br>
Example:

 ```
import numpy as np 
from pyRealEstate import RealEstateMetrics

appr = np.array([25500,57000,39000,90000,51000,93000,49500])
sale = np.array([75000,150000,90000,180000,90000,150000,75000])

RealEstateMetrics.PRB(sale, appr)
```