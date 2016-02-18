DataUSA provides a view onto several American Community survey data tables. These tables include information on: population, income, veteran status, nativity, poverty, race, property, transportation, language and more. 

In general ACS tables support the following geographies:

* Nation
* State
* County
* MSA
* Place
* PUMA

Below are a list of the support data tables and variables for ACS:

### yg
##### Sources: B01002, B01003, B19013, B08136, B08006, B05001, B25003, B25077, B16001
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Median Age|age|
|Median Age, margin of error|age_moe|
|Population|pop|
|Population, margin of error|pop_moe|
|Percentage of population that are Non-US Citizens|non_us_citizens|
|Mean Commute Time in Minutes|mean_commute_minutes|
|Median Household?? Income|income|
|Median Household?? Income, Margin of Error|income_moe|
|Percentage of housing units that are Owner occupied|owner_occupied_housing_units|
|Median property value| median_property_value|
|Median property value, margin of error| median_property_value_moe|
|Rank of population (for its sumlevel)|pop_rank|
|Rank of income (for its sumlevel)|income_rank|
|Percentage of population that are US citizen|us_citizens|
|Percentage of population that speak a language other than English|non_eng_speakers_pct|

### yg_conflict
##### Source: B21002
##### Universe: Civilian Veterans 18 Years and Over
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Total number of Veterans|conflict_total|
|Total number of World War II Veterans| conflict_wwii|
|Total number of Korean War Veterans| conflict_korea|
|Total number of Vietnam Veterans| conflict_vietnam|
|Total number of Gulf War (90s) Veterans| conflict_gulf90s|
|Total number of Gulf War (01-present) Veterans| conflict_gulf01|

### yg_income
##### Source: B19013
##### Universe: Households
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Median income for Black people|income_black|
|Median income for Native American people|income_native|
|Median income for Asian people|income_asian|
|Median income for Hawaiian people|income_hawaiian|
|Median income for White people|income_white|
|Median income for Hispanic people| income_hispanic |
|Median income for people of two or more|income_2ormore|

## yg_income_distribution
##### Source: B19001
##### Universe: Households
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Number of households whose income is $10K or less|income_under10|
|Number of households whose income is between $10-15K|income_10to15|
|Number of households whose income is between $15-20K|income_15to20|
|Number of households whose income is between $20-25K|income_20to25|
|Number of households whose income is between $25-30K|income_25to30|
|Number of households whose income is between $30-35K|income_30to35|
|Number of households whose income is between $35-40K|income_35to40|
|Number of households whose income is between $40-45K|income_40to45|
|Number of households whose income is between $45-50K|income_45to50|
|Number of households whose income is between $50-60K|income_50to60|
|Number of households whose income is between $50-60K|income_50to60|
|Number of households whose income is between $60-75K|income_60to75|
|Number of households whose income is between $75-100K|income_75to100|
|Number of households whose income is between $100-125K|income_100to125|
|Number of households whose income is between $125-150K|income_125to150|
|Number of households whose income is between $150-200K|income_150to200|
|Number of households whose income is $200K+|income_200over|
|Total number of households|totalhouseholds|


## yg_nativity_age 
##### Source: B06001
##### Universe: Total Population in the United States
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Number of foreign born (non-Native citizens)| nativity_foreign |
|Population of Foreign born people under the age of 5| nativity_foreign_under5 |
|Foreign born people 5-17 years old| nativity_foreign_5to17 |
|Foreign born people 18-24 years old| nativity_foreign_18to24 |
|Foreign born people 25-34 years old| nativity_foreign_25to34 |
|Foreign born people 35-44 years old| nativity_foreign_35to44 |
|Foreign born people 45-54 years old| nativity_foreign_45to54 |
|Foreign born people 54-59 years old| nativity_foreign_55to59 |
|Foreign born people 60-61 years old| nativity_foreign_60to61 |
|Foreign born people 62-64 years old| nativity_foreign_62to64 |
|Foreign born people 65-74 years old| nativity_foreign_65to74 |
|Foreign born people 75+ years old| nativity_foreign_75over |
|Number of US Natives (includes those born in the US as well as those born as natives outside the US)| nativity_us |
|Number of US Natives under 5 years old| nativity_us_under5 |
|US Natives 5-17 years old|nativity_us_5to17 |
|US Natives 18-24 years old|  nativity_us_18to24 |
|US Natives 25-34 years old| nativity_us_25to34 |
|US Natives 35-44 years old| nativity_us_35to44 |
|US Natives 45-54 years old|  nativity_us_45to54 |
|US Natives 54-59 years old| nativity_us_55to59 |
|US Natives 60-61 years old| nativity_us_60to61 |
|US Natives 62-64 years old|  nativity_us_62to64 |
|US Natives 65-74 years old| nativity_us_65to74 |
|US Natives 75+ years old| nativity_us_75over |

## yg_poverty
##### Source: B17001 
##### Universe: Population for Whom Poverty Status Is Determined
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|??| income_below_poverty |
|??| pop_poverty_status |
|Females with income below poverty level| poverty_female |
|Males with income below poverty level| poverty_male |
|Females under 5 years old with income below poverty level| poverty_female_5 |
|Females 6-11 years old with income below poverty level| poverty_female_6to11 |
|Females 12-14 years old with income below poverty level| poverty_female_12to14 |
|Females 15 years old with income below poverty level| poverty_female_15 |
|Females 16-17 years old with income below poverty level| poverty_female_16to17 |
|Females 18-24 years old with income below poverty level| poverty_female_18to24 |
|Females 25-34 years old with income below poverty level| poverty_female_25to34 |
|Females 35-44 years old with income below poverty level| poverty_female_35to44 |
|Females 45-54 years old with income below poverty level| poverty_female_45to54 |
|Females 55-64 years old with income below poverty level| poverty_female_55to64 |
|Females 65-74 years old with income below poverty level| poverty_female_65to74 |
|Females 75+ years old with income below poverty level| poverty_female_75over |
|Males under 5 years old with income below poverty level| poverty_male_5 |
|Males 6-11 years old with income below poverty level| poverty_male_6to11 |
|Males 12-14 years old with income below poverty level| poverty_male_12to14 |
|Males 15 years old with income below poverty level| poverty_male_15 |
|Males 16-17 years old with income below poverty level| poverty_male_16to17 |
|Males 18-24 years old with income below poverty level| poverty_male_18to24 |
|Males 25-34 years old with income below poverty level| poverty_male_25to34 |
|Males 35-44 years old with income below poverty level| poverty_male_35to44 |
|Males 45-54 years old with income below poverty level| poverty_male_45to54 |
|Males 55-64 years old with income below poverty level| poverty_male_55to64 |
|Males 65-74 years old with income below poverty level| poverty_male_65to74 |
|Males 75+ years old with income below poverty level| poverty_male_75over |


## yg_poverty_race
##### Source: B17001A,B17001B,B17001C,B17001D,B17001E,B17001F
##### Universe: Population for Whom Poverty Status Is Determined
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Asian population below poverty level| poverty_asian |
|White population below poverty level| poverty_white |
|Black population below poverty level| poverty_black |
|American Indian and Alaska Native Alone population below poverty level| poverty_native |
|Other Race population below poverty level| poverty_other |
|Native Hawaiian and Other Pacific Islander population below poverty level| poverty_hawaiian |
|2 or more races population below poverty level| poverty_2ormore |
|White non-Hispanic population below poverty level| poverty_white_non_hispanic |
|Hispanic population below poverty level| poverty_hispanic |

## yg_property_tax
##### Source: B25102
##### Universe: Total population Owner-occupied Housing Units (_Only looking at units with a mortgage_)
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Owner-occupied Housing Units with a mortgage and property taxes less than $800| propertytax_less800 |
|Owner-occupied Housing Units with a mortgage and property taxes $800-$1,499| propertytax_800to1500 |
|Owner-occupied Housing Units with a mortgage and property taxes $1,500-$1,999| propertytax_1500to2000 |
|Owner-occupied Housing Units with a mortgage and property taxes $2,000-$2,999| propertytax_2000to3000 |
|Owner-occupied Housing Units with a mortgage and property taxes $3000+| propertytax_3000over |
|Owner-occupied Housing Units with a mortgage and  no property taxes| propertytax_none |

## yg_property_value
##### Source: B25075
##### Universe: Total population Owner-occupied Housing Units
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Number of units with property value less than $10,000| propertyval_less10k |
|$10,000 to $14,999| propertyval_10kto15k |
|$15,000 to $19,999| propertyval_15kto20k |
|$20,000 to $24,999| propertyval_20kto25k |
|$25,000 to $29,999|propertyval_25kto30k|
|$30,000 to $34,999| propertyval_30kto35k |
|$35,000 to $39,999| propertyval_35kto40k |
|$40,000 to $49,999| propertyval_40kto50k |
|$50,000 to $59,999| propertyval_50kto60k |
|$60,000 to $69,999| propertyval_60kto70k |
|$70,000 to $79,999| propertyval_70kto80k |
|$80,000 to $89,999| propertyval_80kto90k |
|$90,000 to $99,999| propertyval_90kto100k |
|$100,000 to $124,999| propertyval_100kto125k |
|$125,000 to $149,999| propertyval_125kto150k |
|$150,000 to $174,999| propertyval_150kto175k |
|$175,000 to $199,999| propertyval_175kto200k |
|$200,000 to $249,999| propertyval_200kto250k |
|$250,000 to $299,999| propertyval_250kto300k |
|$300,000 to $399,999| propertyval_300kto400k |
|$400,000 to $499,999| propertyval_400kto500k |
|$500,000 to $749,999| propertyval_500kto750k |
|$750,000 to $999,999| propertyval_750kto1M |
|$1,000,000 or more| propertyval_1Mormore |

## yg_race 
##### Source: B03002
##### Universe: Total population
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Population that is American Indian and Alaska Native| pop_native |
|Population that is Black or African American| pop_black |
|Population that is White|pop_white|
|Population that is Asian |pop_asian|
|Population that is Native Hawaiian and Other Pacific Islander|pop_hawaiian |
|Population that is some other race|pop_other |
|Population that is 2 or more races|pop_2ormore |
|Population that is Hispanic or Latino|pop_latino |

## yg_tenure
##### Source: B25003
##### Universe: Occupied Housing Units
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Number of renter-occupied households| households_renter_occupied |
|Number of owner-occupied households| households_owner_occupied |
|Number of households| households |

## yg_transport
##### Source: B08301
##### Universe: Workers 16 Years and Over
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Number of workers who commute by bicycle|transport_bicycle|
|Number of workers who commute by carpool|transport_carpooled|
|Number of workers who commute by driving alone?|transport_drove|
|Number of workers who commute by carpool|transport_motorcycle|
|Number of workers who commute by other methods|transport_other|
|Number of workers who commute by public transit (excluding taxi)|transport_publictrans|
|Number of workers who commute by taxi|transport_taxi|
|Number of workers who commute by walking|transport_walked|
|Number of workers who work at home|transport_home|
|Total number of workers|workers|

## yg_travel_time
##### Source: B08303
##### Universe: Workers 16 Years and Over Who Did Not Work at Home
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Number of households whose commute time is less than 5 minutes| travel_less5 |
|Number of households whose commute time is 5-9 minutes| travel_5to9 |
|Number of households whose commute time is 10-14 minutes|travel_10to14|
|Number of households whose commute time is 15-19 minutes|travel_15to19|
|Number of households whose commute time is 20-24 minutes| travel_20to24 |
|Number of households whose commute time is 25-29 minutes| travel_25to29 |
|Number of households whose commute time is 30-34 minutes| travel_30to34 |
|Number of households whose commute time is 35-39 minutes| travel_35to39 |
|Number of households whose commute time is 40-44 minutes| travel_40to44 |
|Number of households whose commute time is 45-59 minutes| travel_45to59 |
|Number of households whose commute time is 60-89 minutes| travel_60to89 |
|Number of households whose commute time is 90+ minutes| travel_90over |



## yg_vehicles
##### Source: B08014
##### Universe: Workers 16 Years and Over in Households
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Households with no vehicles| vehicles_none |
|Households with 1 vehicle| vehicles_1 |
|Households with 2 vehicles| vehicles_2 |
|Households with 3 vehicles| vehicles_3 |
|Households with 4 vehicles| vehicles_4 |
|Households with 5+ vehicles| vehicles_5over |


## ygi_num_emp
##### Source: C24030
##### Universe: Civilian Employed Population 16 Years and Over
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|Number of employees| num_emp |
|[RCA](https://en.wikipedia.org/wiki/Revealed_comparative_advantage) metric based on the number of employees in a given year and geography for a particular industry|num_emp_rca|

## ygl_speakers
##### Source: B16001
##### Universe: Population 5 Years and Over
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|[[Language]]|language|
|Number of speakers of the language| num_speakers |

## ygo_med_earnings
##### Source: B24012
##### Universe: Civilian Employed Population 16 Years and Over With Earnings
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|[[ACS Occupation]]|acs_occ|
|Median earnings| med_earnings |

## ygo_num_emp
##### Source: C24010
##### Universe: Civilian Employed Population 16 Years and Over
| Description  | Variable Name |
| ------------- | ------------- |
|Year|year|
|[[Geography]]|geo|
|[[ACS Occupation]]|acs_occ|
|Number of employees| num_emp |
|Number of male employees| num_emp_male |
|Number of female employees| num_emp_female |
|Number of employees [RCA](https://en.wikipedia.org/wiki/Revealed_comparative_advantage)| num_emp_rca |
|[RCA](https://en.wikipedia.org/wiki/Revealed_comparative_advantage) metric based on the number of employees in a given year and geography for a particular industry|num_emp_rca|