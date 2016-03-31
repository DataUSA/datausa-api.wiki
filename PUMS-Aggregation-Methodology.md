## How DataUSA Aggregates PUMS Data 

The default universe for DataUSA aggregations is the "workforce" universe, which includes rows meeting the following criteria:

#### Workforce Universe (e.g. num_ppl)
* WAGP > 0
* AGEP >= 16
* ESR is one of: 1, 2, 4, 5

Other universes used in aggregation include, "full time", "part time" and "5+".

#### Full-time Universe (e.g. num_ppl_ft)
* WAGP > 0
* AGEP >= 16
* WKHP >= 35
* ESR is one of: 1, 2, 4, 5

#### Part-time Universe (e.g. num_ppl_pt)
* WAGP > 0
* AGEP >= 16
* WKHP < 35
* ESR is one of: 1, 2, 4, 5

#### 5+ Universe (only for num_over5)
* AGEP >= 5

All wage estimate values are adjusted using the ADJINC variable.

### How 5-year estimates are processed
Geographies, industries and occupation classifications can change in the middle of a single 5-year PUMS estimate. Since data are recorded in the classification in which they are collected, these changes add additional uncertainty to the PUMS 5-year estimate. In order to compensate in many cases for the lack of 1:1 mappings between old and new classifications, we will, apply a randomized redistribution from the old classification system to the new one. For occupations and industries the probability is based upon the Census Bureau's Industry and Occupation Conversion Rates tables. For geography (the issue only arises with PUMA-level data) it is based upon [IPUMS' crosswalk methodology](https://usa.ipums.org/usa/volii/pumas10.shtml).

### DataUSA columns and corresponding PUMS columns
|DataUSA Name|Base PUMS Column|
|---|---|
|birthplace|POBP|
|cip|FOD1P|
|degree|SCHL|
|naics|NAICSP|
|soc|SOCP|
|race|RAC1P|
|age|AGEP|
|sex|SEX|
