The Data USA API allows users to access slices of data across multiple government sources. Data is available in both JSON and CSV formats.

**PLEASE NOTE: The existing Data USA API (api.datausa.io) will go into legacy mode starting in September 2018 and will be replaced by a newer version of the API with access to new & expanded data.**

## Endpoints
There are 3 different endpoints for the API, each one fulfilling a different role of extracting data from the site:

1. [Data](Data-API) - retrieves variables from the most suitable database table (the "logic layer"), based on user-defined filters, crosswalking and substituting when necessary.

2. [Attributes](Attribute-API) - matches the entity IDs returned in the [Data API](Data-API) to some base attributes, such as their name and profile image.

3. [Search](Search-API) - returns a list of fuzzy-matched results, based on a string query and optional filters.
