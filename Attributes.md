# Introduction

The majority of the data sets contains numeric data, but for visualization purposes, rich attribute data is helpful for explaining the nature of the data. For example, when looking at the courses (CIP codes) offered it is helpful to know the name of the course, or retrieve the icon image for the course. These types of data we refer to as attributes. Below are the list of highlighted attributes (for the full list, [see here](http://db.datausa.io/attrs/list/).

* Course (cip)
* Geography (geo)
* Industry naics
* Occupation (soc)


## Course (cip)

Courses

Courses represent instructional programs and can be found in both IPEDS and ACS PUMS data. 

To access all course attributes:

    http://db.datausa.io/attrs/cip/

or to access attribute data on a particular CIP code

    http://db.datausa.io/attrs/cip/40/

Supported sumlevels:
- 2-digit (_In ACS PUMS data only 2-digit data is available._)
- 4-digit
- 6-digit

# Geography (geo)

Geographies represent the spatial extent of associated data. 

To access all course attributes:

    http://db.datausa.io/attrs/geo/

or to access attribute data on a particular geo code

    http://db.datausa.io/attrs/geo/04000US25/

Supported sumlevels in ACS data:
- Nation
- State
- County
- Metro Area
- Place
- PUMA (Public Use Microdata Area)
- Tract

Supported sumlevels in ACS PUMS data:
- Nation
- State
- PUMA (Public Use Microdata Area)

Supported sumlevels in IPEDS data:
- Nation
- State
- County
- Place
- PUMA (Public Use Microdata Area)
