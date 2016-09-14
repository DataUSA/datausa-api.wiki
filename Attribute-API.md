## Contents
* [Basics](#basics)
* [Finding Datasets](#data)
* Profile Attributes
  * [Locations](#geo)
  * [Courses](#cip)
  * [Industries](#naics)
  * [Occupations](#soc)
* Additional Attributes
  * [Genders](#sex)
  * [Skills](#skill)
  * [Birthplaces](#birthplace)
  * [Languages](#language)
  * [Universities](#university)
  * [Sectors](#sector)
  * [Input/Output Industries](#iocode)
  * [BLS Occupations](#bls_soc)
  * [BLS Industries](#bls_naics)
  * [ACS Occupations](#acs_occ)
  * [ACS Industries](#acs_ind)
  * [ACS Races & Ethnicities](#acs_race)
  * [ACS PUMS Races & Ethnicities](#pums_race)
  * [Races & Ethnicities](#race)
  * [Degrees](#degree)
  * [PUMS Degrees](#pums_degree)
  * [Wage Bins](#wage_bin)
  * [Conflicts](#conflict)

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

column name|description
---|---
id|unique ID
name|if there are no conflicts, will be the same as `name_long`, otherwise will be suffixed by addition geography (ex. `Suffolk County, MA`)
name_long|the shortest version of the attribute name (ex. `Suffolk County`)
display_name|cleaned names, used for profile page titles
url_name|slug name used in URL structure
sumlevel|attribute sumlevel
image_path|path to profile image, relative to `http://datausa.io/static/img/splash/`
image_link|link to image source on [flickr](https://www.flickr.com/)
image_author|image credit from [flickr](https://www.flickr.com/)
image_meta|any information about the image's content, if available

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
http://api.datausa.io/api/?show=geo&sumlevel=county&required=pop&geo=31000US10420&year=latest
```

## <a name="cip" href="#cip">Courses (cip)</a>

Course data is based upon the 2010 CIP standard. They represent instructional programs and can be found in both [IPEDS](Data API#ipeds) and [ACS PUMS](Data API#pums) data.

column name|description
---|---
id|unique ID
name|if there are no conflicts, will be the same as `name_long`, otherwise will be suffixed by addition information
name_long|the shortest version of the attribute name
url_name|slug name used in URL structure
level|attribute sumlevel
is_stem|whether or not the course is a STEM course (`1` for yes, `0` for no)
image_path|path to profile image, relative to `http://datausa.io/static/img/splash/`
image_link|link to image source on [flickr](https://www.flickr.com/)
image_author|image credit from [flickr](https://www.flickr.com/)

#### Available Sumlevels

sumlevel|description
---|---
0|2 digit course
1|4 digit course
2|6 digit course

## <a name="naics" href="#naics">Industries (naics)</a>

Industry data in Data USA is based around the 2012 NAICS-based codes from ACS PUMS.

column name|description
---|---
id|unique ID
name|if there are no conflicts, will be the same as `name_long`, otherwise will be suffixed by addition information
url_name|slug name used in URL structure
level|attribute sumlevel
parent|parent attribute grouping, if applicable (otherwise it will reference itself)
grandparent|highest attribute grouping, if applicable (otherwise it will reference itself)
image_path|path to profile image, relative to `http://datausa.io/static/img/splash/`
image_link|link to image source on [flickr](https://www.flickr.com/)
image_author|image credit from [flickr](https://www.flickr.com/)

#### Available Sumlevels

sumlevel|description
---|---
0|Sector
1|Sub-sector
2|Group

## <a name="soc" href="#soc">Occupations (soc)</a>

Occupation data in Data USA is based around the 2012 SOC-based codes from ACS PUMS.

column name|description
---|---
id|unique ID
name|if there are no conflicts, will be the same as `name_long`, otherwise will be suffixed by addition information
url_name|slug name used in URL structure
level|attribute sumlevel
parent|parent attribute grouping, if applicable (otherwise it will reference itself)
grandparent|grandparent attribute grouping, if applicable (otherwise it will reference itself)
great_grandparent|highest attribute grouping, if applicable (otherwise it will reference itself)
image_path|path to profile image, relative to `http://datausa.io/static/img/splash/`
image_link|link to image source on [flickr](https://www.flickr.com/)
image_author|image credit from [flickr](https://www.flickr.com/)

#### Available Sumlevels

sumlevel|description
---|---
0|Major Group
1|Minor Group
2|Broad Occupation
3|Detailed Occupation

## <a name="sex" href="sex">Genders (sex)</a>

column name|description
---|---
id|unique ID
name|full name

## <a name="skill" href="skill">Skills (skill)</a>

column name|description
---|---
id|[unique O*NET ID](Data API#onet)
name|full name
parent|parent group name
avg_value|average value

## <a name="birthplace" href="birthplace">Birthplaces (birthplace)</a>

column name|description
---|---
id|unique ID
name|full country name
adm0_a3|ISO 3166 country code

## <a name="language" href="language">Languages (language)</a>

column name|description
---|---
id|unique ID
name|full language name

## <a name="university" href="university">Universities (university)</a>

column name|description
---|---
sector|[sector ID](#sector)
name|full name
url|main website of university, if available
is_stem|whether or not the university contains STEM majors (`1` for yes, `0` for no)
county|[county ID](#geo)
state|[state ID](#geo)
lat|latitute coordinate reported by [IPEDS](Data API#ipeds)
lng|longitude coordinate reported by [IPEDS](Data API#ipeds)
id|unique ID
msa|[MSA ID](#geo)

## <a name="sector" href="sector">Sectors (sector)</a>

column name|description
---|---
color|unique hexidecimal color
id|unique ID
name|full name

## <a name="iocode" href="iocode">Input/Output Industries (iocode)</a>

column name|description
---|---
id|unique ID
name|full name
parent|unique ID of parent industry
level|integer value representing sumlevel, where `0` is the largest grouping

## <a name="bls_soc" href="bls_soc">BLS Occupations (bls_soc)</a>

column name|description
---|---
id|unique ID
name|full name
level|string value representing sumlevel

## <a name="bls_naics" href="bls_naics">BLS Industries (bls_naics)</a>

column name|description
---|---
id|unique ID
name|full name
level|integer value representing sumlevel, where `0` is the largest grouping

## <a name="acs_occ" href="acs_occ">ACS Occupations (acs_occ)</a>
The ACS occupation codes are identifiers created by Data USA to impose a structure on the textual identifiers used in ACS tables.

column name|description
---|---
id|unique ID
name|full name
level|integer value representing sumlevel, where `0` is the largest grouping

## <a name="acs_ind" href="acs_ind">ACS Industries (acs_ind)</a>
The ACS industry codes are identifiers created by Data USA to impose a structure on the textual identifiers used in ACS tables.

column name|description
---|---
id|unique ID
name|full name
level|integer value representing sumlevel, where `0` is the largest grouping

## <a name="acs_race" href="acs_race">ACS Races & Ethnicities (acs_race)</a>

column name|description
---|---
id|unique ID
name|full name

## <a name="pums_race" href="pums_race">ACS PUMS Races & Ethnicities (pums_race)</a>

column name|description
---|---
id|unique ID
name|full name

## <a name="race" href="race">Races & Ethnicities (race)</a>

column name|description
---|---
id|unique ID
name|full name

## <a name="degree" href="degree">Degrees (degree)</a>

column name|description
---|---
id|unique ID
name|full name

## <a name="pums_degree" href="pums_degree">PUMS Degrees (pums_degree)</a>

column name|description
---|---
id|unique ID
name|full name

## <a name="wage_bin" href="wage_bin">Wage Bins (wage_bin)</a>

column name|description
---|---
id|unique alpha ID
name|full name of bin (ex. `"$10-20K"`)

## <a name="conflict" href="conflict">Conflicts (conflict)</a>

column name|description
---|---
id|unique ID
name|full name
