## Options

For any data table API call you may use the following options:

|Name|Description|Example
|---|---|---|
|limit|Limit the number of rows returned|http://db.datausa.io/api/?show=naics&sumlevel=0&limit=1|
|force|Force the use of a particular data table. Takes the form of schema_name.table_name|[/api/?show=geo&sumlevel=state&force=pums_1yr.ygo&limit=5](http://db.datausa.io/api/?show=geo&sumlevel=state&force=pums_1yr.ygo&limit=5)|
