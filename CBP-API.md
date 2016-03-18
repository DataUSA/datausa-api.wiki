# County Business Patterns API

|Name|Description|
|---|---|
|year|Year|
|geo|Geography (Nation, State, County)|
|naics|NAICS code|
|est|Number of establishments|
|ap|Annual payroll
|ap_nf|Annual payroll noise flag (see [CBP methodology](http://www.census.gov/econ/cbp/methodology.htm))|
|emp|Number of employees|
|emp_nf|Number of employees noise flag (see [CBP methodology](http://www.census.gov/econ/cbp/methodology.htm))|

# Example:
Number of employees by top-level industry, by state:
* http://api.datausa.io/api/?show=geo,naics&sumlevel=state,0&required=emp