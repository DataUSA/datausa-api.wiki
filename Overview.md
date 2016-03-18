# Introduction

The DataUSA API allows users to access slices of data across multiple government sources. Data is available in both JSON and CSV formats. 


# Using the API

Let's breakdown an example API call:

    http://api.datausa.io/api/?show=cip&sumlevel=all

In its most basic form, all API calls required two parameters: a show variable and a sumlevel variable. In this example we are showing "cip" (aka CIP, Classification of Instructional Programs) across all sumlevels. CIP codes are available at four basic sumlevels: 2-digit (high level), 4 digit, 6-digit (most detailed) and all (2, 4 and 6).

If we only want the high level CIP codes, we could ask for:

    http://api.datausa.io/api/?show=cip&sumlevel=2

If we look at the response, we are receiveing many columns. If we are only interested an a particular column we can ask for just that:

    http://api.datausa.io/api/?show=cip&sumlevel=2&required=grads_total

If we want multiple columns, we can provide a comma-separated list to required:

    http://api.datausa.io/api/?show=cip&sumlevel=2&required=grads_men,grads_women

## Limitations
The API mirrors the underlying aggregated table structure. Consequently, currently not all possible variables are available for simultaneous retrieval from the API. Check each dataset's table lists to understand supported variable combinations.

## Download data as CSV 

To download the data as a CSV, simply add csv into the URL as follows:

    http://api.datausa.io/api/csv/?show=cip&sumlevel=2&required=grads_men,grads_women