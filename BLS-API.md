DataUSA contains growth projections for industries and occupations as well as [CES](http://www.bls.gov/ces/) data on employment from the Bureau of Labor and Statistics.

## Industry Growth
|Name|Description|
|---|---|
|naics|NAICS (industry) code|
|emp_2002_thousands|Number of employees in 2002 (in thousands)|
|emp_2012_thousands|Number of employees in 2012 (in thousands)|
|emp_2022_thousands|Number of employees in 2022 (in thousands)|

## Occupation Growth
|Name|Description|
|---|---|
|soc|NAICS occupation code|
|emp_2012_thousands|Number of employees in 2012 (in thousands)|
|emp_2022_thousands|Number of employees in 2022 (in thousands)|

## CES Data
|Name|Description|
|---|---|
|year|Year|
|naics|NAICS (industry) code|
|employees_thousands|Employees (in thousands)|
|avg_hrly_earnings|Average hourly earnings|
|avg_wkly_hrs|Average weekly hours|



## Examples

* http://api.datausa.io/api/?show=naics&sumlevel=all&naics=111&required=emp_2012_thousands
* http://api.datausa.io/api/?show=soc&sumlevel=all&soc=110000&required=emp_2012_thousands