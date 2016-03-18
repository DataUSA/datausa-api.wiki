## ACS PUMS API

Note that Course codes are only available at the two-digit levels in the PUMS DataUSA API.

Every ACS PUMS table** supports querying the following values:

|Name|Description|
|---|---|
|num_records|The number of PUMS records collapsed to generate the estimate|
|num_records_ft|The number of full-time records collapsed to generate the estimate|
|num_records_pt|The number of part-time records collapsed to generate the estimate|
|avg_wage|Average wage estimate|
|avg_wage_ft|Average wage full-time employees estimate|
|avg_wage_pt|Average wage part-time employees estimate|
|avg_wage_moe|Average wage margin of error|
|avg_wage_ft_moe|Average wage full-time margin of error|
|avg_wage_pt_moe|Average wage part-time margin of error|
|num_ppl|Estimated number of people in the workforce**|
|num_ppl_ft|Estimated number of full-time employed people|
|num_ppl_pt|Estimated number of part-time employed people|
|num_ppl_moe|Estimated number of people margin of error|
|num_ppl_ft_moe|Estimated number of people full-time margin of error|
|num_ppl_pt_moe|Estimated number of people part-time margin of error|
|avg_age|Average age estimate|
|avg_age_ft|Average age full-time employees estimate|
|avg_age_pt|Average age part-time employees estimate|
|avg_age_moe|Average age margin of error|
|avg_age_ft_moe|Average age margin of error full-time employees|
|avg_age_pt_moe|Average age margin of error part-time employees|


** num_ppl represents people over the age of 16 in the workforce, see [[PUMS Aggregation Methodology]]. In the ygb table, num_ppl is replaced by num_over5 to represent all people over the age of 5 years old. See example for ygb (Year, Geography, Birthplace) below.

Here are the breakdown tables available and example API calls:

* Year, Age
  * http://api.datausa.io/api/?show=age&sumlevel=all&required=avg_wage
* Year, CIP Course
  * http://api.datausa.io/api/?show=cip&sumlevel=all&required=avg_wage
* Year, CIP Course, Age
  * http://api.datausa.io/api/?show=age,cip&sumlevel=all,all&required=avg_wage 
* Year, Course, Birthplace
  * http://api.datausa.io/api/?show=birthplace&sumlevel=all&required=avg_wage&cip=40 
* Year, Course, Degree
  * http://api.datausa.io/api/?show=degree&sumlevel=all&required=avg_wage,num_ppl&cip=40
* Year, Geography
  * http://api.datausa.io/api/?show=geo&sumlevel=state&required=avg_wage
* Year, Geography, Birthplace
  * http://api.datausa.io/api/?show=geo,birthplace&sumlevel=state,all&required=num_over5
* Year, Geography, Course
  * http://api.datausa.io/api/?show=cip&sumlevel=all&required=num_ppl&geo=04000US25
* Year, Geography, Degree
  * http://api.datausa.io/api/?show=geo&sumlevel=state&required=num_ppl&degree=19
* Year, Geography, Industry
  * http://api.datausa.io/api/?show=geo&sumlevel=state&required=num_ppl&naics=111
* Year, Geography, Industry, Occupation
  * http://api.datausa.io/api/?show=geo&sumlevel=state&required=num_ppl&naics=111&soc=110000
* Year, Geography, Occupation
  * http://api.datausa.io/api/?show=geo&sumlevel=state&required=num_ppl&soc=110000
* Year, Geography, Occupation, Race
  * http://api.datausa.io/api/?show=geo,race&sumlevel=state,all&required=num_ppl&soc=110000
* Year, Geography, Occupation, Sex
  * http://api.datausa.io/api/?show=geo,sex&sumlevel=state,all&required=num_ppl&soc=110000
* Year, Geography, Race
  * http://api.datausa.io/api/?show=geo,race&sumlevel=state,all&required=num_ppl
* Year, Geography, Sex
  * http://api.datausa.io/api/?show=geo,sex&sumlevel=state,all&required=num_ppl
* Year, Geography, Wage Bin
  * http://api.datausa.io/api/?show=geo,wage_bin&sumlevel=state,all&required=num_ppl
* Year, Industry
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl
* Year, Industry, Course
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl&cip=40
* Year, Industry, Degree
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl&degree=19
* Year, Industry, Occupation
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl&soc=110000
* Year, Industry, Occupation, Race
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl&soc=110000&race=1
* Year, Industry, Occupation, Sex
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl&soc=110000&sex=1
* Year, Industry, Race
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl&race=1
* Year, Industry, Sex
  * http://api.datausa.io/api/?show=naics&sumlevel=0&required=num_ppl&sex=1
* Year, Industry, Wage Bin
  * http://api.datausa.io/api/?show=wage_bin,naics&sumlevel=all,0&year=latest
* Year, Occupation
  * http://api.datausa.io/api/?show=soc&sumlevel=0&year=latest
* Year, Occupation, Course
  * http://api.datausa.io/api/?show=soc&sumlevel=0&year=latest&cip=40
* Year, Occupation, Course, Degree
  * http://api.datausa.io/api/?show=soc,degree&sumlevel=0,all&year=latest&cip=40
* Year, Occupation, Degree
  * http://api.datausa.io/api/?show=soc,degree&sumlevel=0,all&year=latest
* Year, Occupation, Race
  * http://api.datausa.io/api/?show=soc,race&sumlevel=0,all&year=latest
* Year, Occupation, Sex
  * http://api.datausa.io/api/?show=soc&sumlevel=0&year=latest&sex=1
* Year, Occupation, Wage Bin
  * http://api.datausa.io/api/?show=soc,wage_bin&sumlevel=0,all&year=latest