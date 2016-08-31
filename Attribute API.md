## Contents
* [Basics](#basics)
* [Finding Datasets](#data)
* Attribute Types
  * [Locations](#geo)
  * [Courses](#cip)
  * [Industries](#naics)
  * [Occupations](#soc)

## <a name="basics" href="#basics">Basics</a>

The majority of the data sets contains numeric data, but for visualization purposes, rich attribute data is helpful for explaining the nature of the data. For example, when looking at the courses (CIP codes) offered it is helpful to know the name of the course, or retrieve the icon image for the course. These types of data we refer to as attributes. For starters, there is an endpoint to view a list of all of the available attribute types:

```
http://api.datausa.io/attrs/list/
```

To view the entire list for a specific attribute type, simply replace "list" in that previous query with the specific attribute type you need. For example, to view all location attributes:

```
http://api.datausa.io/attrs/geo/
```

Additionally, each attribute call can be filtered by a specific geography. Here, we request the attribute for the state of Massachusetts:

```
http://api.datausa.io/attrs/geo/04000US25/
```

And finally, all attribute calls can be filtered by a specific sumlevel. This fetches the attributes for all of the states:

```
http://api.datausa.io/attrs/geo/?sumlevel=state
```

## <a name="data" href="#data">Finding Datasets</a>

In order to find which datasets contain which attributes, it is possible to perform a call directly to the logic layer of the [Data API](Data API):
```
http://api.datausa.io/api/logic/?show=geo&sumlevel=all
```

## <a name="geo" href="#geo">Locations (geo)</a>

#### Containing (parent) Geographies
```
http://api.datausa.io/attrs/geo/04000US25/parents
```

#### Neighboring Geographies
```
http://api.datausa.io/attrs/geo/04000US25/neighbors/
```

#### Available Sumlevels

sumlevel|prefix|description
---|---|---
nation|010|Aggregate US data
state|040|US States (includin D.C. and Puerto Rico)
county|050|US Counties
place|160|Census Designated Places
msa|310|Metropolitan Statistical Area
puma|795|Public Use Micro Data Sample Area, a census subdivision of US states

#### Geo Containment

We have also included a special mechanism for getting both the counties inside an MSA or the tracts inside a place. To do this, indicate `sumlevel=county` but **also specify the geo ID of an MSA** (e.g. `geo=31000US10420`). Ordinarily this would be an API call that would return no data since `geo=31000US10420` is mutually exclusive to `sumlevel=county`, however when this special case arises the API recognizes the discrepancy between the specified geo and the desired sumlevel, and uses that to return all counties within the `31000US10420` MSA.

```
http://db.datausa.io/api/?show=geo&sumlevel=county&required=pop&geo=31000US10420&year=latest
```

## <a name="cip" href="#cip">Courses (cip)</a>

Course data is based upon the 2010 CIP standard. They represent instructional programs and can be found in both [IPEDS](Data API#ipeds) and [ACS PUMS](Data API#pums) data.

#### Available Sumlevels

sumlevel|description
---|---
0|2 digit course
1|4 digit course
2|6 digit course

## <a name="naics" href="#naics">Industries (naics)</a>

Industry data in Data USA is based around the 2012 NAICS-based codes from ACS PUMS.

#### Available Sumlevels

sumlevel|description
---|---
0|Sector
1|Sub-sector
2|Group

## <a name="soc" href="#soc">Occupations (soc)</a>

Occupation data in Data USA is based around the 2012 SOC-based codes from ACS PUMS.

#### Available Sumlevels

sumlevel|description
---|---
0|Major Group
1|Minor Group
2|Broad Occupation
3|Detailed Occupation

## <a name="university" href="university">University</a>

## <a name="sector" href="sector">Sector</a>

## <a name="acs_occ" href="acs_occ">ACS Occupation Codes</a>
The ACS occupation codes are identifiers created by Data USA to impose a structure on the textual identifiers used in ACS tables.

## <a name="acs_ind" href="acs_ind">ACS Industry Codes</a>
The ACS industry codes are identifiers created by Data USA to impose a structure on the textual identifiers used in ACS tables.
