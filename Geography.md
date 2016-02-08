Geographic data in DataUSA is available at the following levels:

* Nation (nation)
* State (state)
* PUMA (puma)
* County (county)
* MSA (msa)
* Place (place)
* Tract (tract)

## Typical Usage
 
    http://db.datausa.io/api/?show=geo&sumlevel=county&required=pop&year=latest

Here we are getting the population for all counties in the latest available year. To get all counties within a state, we can use:

    http://db.datausa.io/api/?show=geo&sumlevel=county&required=pop&year=latest&where=geo:^05000US25

Since the FIPS code for Massachusetts is 25, all counties within Massachusetts will have their IDs begin with 05000US25. Using `where=geo:^05000US25` tells the API to only return results where the Geo ID begins with 05000US25. 

## Advanced Geo API Usage
The previous example works well when we are dealing with entities whose IDs follow a clean convention, but this is not always the case. We have also included a special mechanism for getting both the counties inside an MSA or the tracts inside a place. To do this you indicate `sumlevel=county` but **also specify the geo ID of an MSA** e.g. `geo=31000US10420`. Ordinarily this would be an API call that would return no data since `geo=31000US10420` is mutually exclusive to `sumlevel=county`, however when this special case arises the API recognizes the discrepency between the specified geo and the desired sumlevel, and uses that to return all counties within the `31000US10420` MSA.

http://nightly-api.datausa.io/api/?show=geo&sumlevel=county&required=pop&geo=31000US10420&year=latest