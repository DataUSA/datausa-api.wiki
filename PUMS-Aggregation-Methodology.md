## How DataUSA Aggregates PUMS Data 

* The default universe for DataUSA aggregations is the "workforce" universe, which includes rows meeting the following criteria:
#### Workforce Universe
    * WAGP > 0
    * AGEP >= 16
    * ESR is one of: 1, 2, 4, 5

Other universes used in aggregation include, "full time", "part time" and "5+".

#### Full-time Universe
    * WAGP > 0
    * AGEP >= 16
    * WKHP >= 35
    * ESR is one of: 1, 2, 4, 5

#### Part-time Universe
    * WAGP > 0
    * AGEP >= 16
    * WKHP < 35
    * ESR is one of: 1, 2, 4, 5

#### 5+ Universe
    * AGEP >= 5

* All wage estimate values are adjusted using the ADJINC variable