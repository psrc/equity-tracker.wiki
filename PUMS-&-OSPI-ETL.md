These indicators are linked explicitly to equity demographic characteristics, so differences/disparities can be directly interpreted, without the caveats that accompany proxy measures. Estimates at both county and regional levels are stored in the table `Elmer.equity.indicator_facts` and accessed through the view `Elmer.equity.v_tracker_indicators`. Estimates at geographies smaller than the county level are not available.

**[ETL Script for PUMS](https://github.com/psrc/equity-tracker/blob/main/data_development/get_pums_equity_indicators.R)**  
It's good practice to examine the [variable changes and [data dictionary](https://www.census.gov/programs-surveys/acs/microdata/documentation.html) for a new year to confirm the names and codes/values line up with the prior year.


**[ETL script for OSPI](https://github.com/psrc/equity-tracker/blob/main/data_development/get_ospi_equity_indicators.R)**  
Because each year's URL uses a random code rather than a pattern, you must search for "Report Card WaKids" at https://data.wa.gov/

