## Options

For any data table API call you may use the following options:

|Name|Description|Example
|---|---|---|
|limit|Limit the number of rows returned|http://db.datausa.io/api/?show=naics&sumlevel=0&limit=1|
|force|Force the use of a particular data table. Takes the form of schema_name.table_name|[/api/?show=geo&sumlevel=state&force=pums_1yr.ygo&limit=5](http://db.datausa.io/api/?show=geo&sumlevel=state&force=pums_1yr.ygo&limit=5)|
|order|Column to use for ordering the resulting data array|[/api?show=geo&sumlevel=state&required=num_ppl&limit=5&order=num_ppl](show=geo&sumlevel=state&required=num_ppl&limit=5&order=num_ppl)
|sort|Use desc for descending or asc for ascending sorting|[Example](http://db.datausa.io/api/?show=geo&sumlevel=state&required=num_ppl&limit=5&order=num_ppl&sort=desc) _(by default, sort is ascending)_



### Getting latest/oldest year from dataset
For any dataset that has a year component you may retrieve the latest year by using year=latest or year=oldest to get the newest or oldest year.