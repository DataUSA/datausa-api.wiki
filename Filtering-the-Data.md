## Simple filtering

There are two main ways to filter rows in the DataUSA API. One way is through strict equality. For example, if you were looking at all top level NAICS:

    http://api.datausa.io/api?show=naics&sumlevel=0

You could filter the results to only show data from NAICS code 23, by adding `&naics=23` to the URL:

    http://api.datausa.io/api?show=naics&sumlevel=0&naics=23

This is true for any column: you may restrict API results to that column through strict equality by using **column_name**=**value**.



## Advanced Filtering

Sometimes, however, you would like to filter not merely by equality but by other mechanisms. Using the **where** clause in an API call lets us express more complicated expressions. The basic syntax of using where is: &**where**=**column_name**:**condition**

Let's say we wanted to filter the results to only show top-level industries containing more than an estimated 10M people in the workforce. 

Here is how we would write that:

    http://api.datausa.io/api/?show=naics&sumlevel=0&where=num_ppl:>10000000


### Table of Advanced Filters

|Description|Operator|Example Syntax|
|----|----|----|
|Greater than|>|[&where=num_ppl:>10000000](http://api.datausa.io/api/?show=naics&sumlevel=0&where=num_ppl:>10000000)|
|Less than|<|[&where=num_ppl:<10000000](http://api.datausa.io/api/?show=naics&sumlevel=0&where=num_ppl:<10000000)|
|String starts with|^|[&where=naics:^23](http://api.datausa.io/api/?show=naics&sumlevel=0&where=naics:^23)|
|String ends with|$ (placed after text)|[&where=naics:3$](http://api.datausa.io/api/?show=naics&sumlevel=0&where=naics:3$)|
|Not equal (integer)|!|[&where=avg_wage_rank:!1](http://api.datausa.io/api/?show=naics&sumlevel=0&where=avg_wage_rank:!1&order=avg_wage_rank&required=avg_wage_rank)|
|Not equal (string)|str!|[&where=geo:str!04000US25](http://api.datausa.io/api/?show=geo&sumlevel=state&where=geo:str!04000US25)|