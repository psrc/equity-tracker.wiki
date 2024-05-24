These indicators are linked explicitly to equity demographic characteristics, so differences/disparities can be directly interpreted, without the caveats that accompany proxy measures. Estimates at both county and regional levels are stored in the table `Elmer.equity.indicator_facts` and accessed through the view `Elmer.equity.v_tracker_indicators`. Estimates at geographies smaller than the county level are not available.

**[ETL Script for PUMS](https://github.com/psrc/equity-tracker/blob/main/data_development/get_pums_equity_indicators.R)**  
It's good practice to examine the [variable changes and data dictionary](https://www.census.gov/programs-surveys/acs/microdata/documentation.html) for a new year to confirm the names and codes/values line up with the prior year.


**[ETL script for OSPI](https://github.com/psrc/equity-tracker/blob/main/data_development/get_ospi_equity_indicators.R)**  
This uses the Socrata API from data.wa.gov, which is great. However, because each year's URL uses a random code rather than a pattern, for years not already captured, you'll need to search for "Report Card WaKids" at https://data.wa.gov/, find the appropriate year and click "API docs", then look for the API target URL to copy and supply as parameter to the `get_k_readiness()` function.

![image](https://github.com/psrc/equity-tracker/assets/7563683/dbc27b21-0532-48bf-8dfb-c593310c1b96)

![image](https://github.com/psrc/equity-tracker/assets/7563683/e59e51f2-10f3-4caa-8ead-f632c38b210f)
