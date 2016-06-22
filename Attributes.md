# Introduction

The majority of the data sets contains numeric data, but for visualization purposes, rich attribute data is helpful for explaining the nature of the data. For example, when looking at the courses (CIP codes) offered it is helpful to know the name of the course, or retrieve the icon image for the course. These types of data we refer to as attributes. Below are the list of highlighted attributes.

* Geography (geo)
* Course (cip)
* Industry naics
* Occupation (soc)

## Geography (geo)

To access all geographic attributes:

* http://api.datausa.io/attrs/geo/

or to access attribute data on a particular geo code

* http://api.datausa.io/attrs/geo/04000US25/

to find a geography's parents use:
* http://api.datausa.io/attrs/geo/04000US25/parents

to find a geography's neighbors use:
* http://api.datausa.io/attrs/geo/04000US25/neighbors/

To view only states you may use:
* http://api.datausa.io/attrs/geo/?sumlevel=state

Supported sumlevels:
- Nation (010)
- State (040)
- County (050)
- Public Use Microdata Area (795)
- Metropolitan Statistical Area (310)
- Census Designated Place (160)

To see the full list of tables that include geographic attribute data and their supported sumlevels, visit:
* http://api.datausa.io/api/logic/?show=geo&sumlevel=all

More more detail on the [[Geography]] attribute, visit the [[Geography]] page


## Course (cip)

Course data is based upon the 2010 CIP standard. 

Courses represent instructional programs and can be found in both IPEDS and ACS PUMS data. 

To access all course attributes:

* http://api.datausa.io/attrs/cip/

or to access attribute data on a particular CIP code

* http://api.datausa.io/attrs/cip/40/

Supported sumlevels:
- 2-digit (_In ACS PUMS data only 2-digit data is available._)
- 4-digit
- 6-digit


To see the full list of tables that include course attribute data and their supported sumlevels, visit:
* http://api.datausa.io/api/logic/?show=cip&sumlevel=all



# Industry (naics)

Industry data in DataUSA is based around the 2012 NAICS-based codes from ACS PUMS. 

To access all industry attributes:

* http://api.datausa.io/attrs/naics/

or to access attribute data on a particular naics code

* http://api.datausa.io/attrs/naics/111/

Supported sumlevels:
- Sector (0)
- Sub Sector (1)
- Group (2)

To see the full list of tables that include industry attribute data and their supported sumlevels, visit:
* http://api.datausa.io/api/logic/?show=naics&sumlevel=all

# Occupation (soc)

Occupation data in DataUSA is based around the 2012 SOC-based codes from ACS PUMS. 


To access all occupation attributes:

* http://api.datausa.io/attrs/soc/

or to access attribute data on a particular naics code

* http://api.datausa.io/attrs/soc/110000/

Supported sumlevels:
- Major Group (0)
- Minor Group (1)
- Broad Occupation (2)
- Detailed Occupation (3)

To see the full list of tables that include occupation attribute data and their supported sumlevels, visit:
* http://api.datausa.io/api/logic/?show=soc&sumlevel=all

# University
To access data on a university:
* http://api.datausa.io/attrs/university/142115/

# Sector
To list all available education sectors:
* http://api.datausa.io/attrs/sector

# ACS Occupation Codes
The ACS occupation codes are identifiers created by Data USA to impose a structure on the textual identifiers used in ACS tables. You can see a listing of ACS occupation codes and their descriptions using the attributes API:

* http://api.datausa.io/attrs/acs_occ

# ACS Industry Codes
The ACS industry codes are identifiers created by Data USA to impose a structure on the textual identifiers used in ACS tables. You can see a listing of ACS industry codes and their descriptions using the attributes API:

* http://api.datausa.io/attrs/acs_ind

## List all Available Attributes
* http://api.datausa.io/attrs/list/