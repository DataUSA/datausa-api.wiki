# ONET Data

We use the Skills.txt file from the [O*NET Database](http://www.onetcenter.org/dl_files/db_20_0.zip), currently we are using revision 20.0 of the database.


# Skills by Occupation
We use the level values (SCALEID=LV) for each skill. In addition the values provided directly by O*NET we also compute additional values based on parent grouping. This allows to provide reference data for an occupation's parent grouping if it is not available in the O*NET skills database.

# Skills by Course
We crosswalk the O*NET codes to CIP codes using data from the [National Crosswalk Service Center](http://www.xwalkcenter.org/index.php/classifications/crosswalks) and compute mean level values for each CIP at 2, 4 and 6-digit levels.