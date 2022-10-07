This script measures the number of households within a buffer of high-capacity transit (HCT) stations across equity quintiles. 
 
# Usage
### Virtual Environment
Activate the 'equity_tracker' Anaconda virtual environment as follows: 
 - `conda activate equity_tracker`


### Input
The script relies on database tables from Elmer, layers from ElmerGeo, and equity geography definitions specific to the Equity Tracker project. Standard geographic data from ElmerGeo includes 2020 Census block group polygons ("blockgrp2020"), HCT station areas ("hct_station_areas"), and parcel centroids ("parcels_urbansim_2018_pts"). Elmer data tables includes quintile equity geography definitions in the table "equity.blockgroup_shares". This file identifies which quintile every block group is in for all equity categories. This file is produced from the [equity_blockgroups.R](https://github.com/psrc/equity-tracker/blob/main/equity_blockgroups.R) script within this repository. Users can specify which year these quintile defintions are used by the script by changing the `equity_quintiles_year` variable at the top of the [household_proximity_indicator.py](https://github.com/psrc/equity-tracker/blob/main/households/household_proximity_indicator.py#L15) script.

In its current form, the input "parcels_urbansim.txt" is stored on the network at Y:\Equtiy Tracker\access. This will be available as an Elmer table in the future. This file contains total households per parcel in the Soundcast base year of 2018. 


### Script Execution
From the Anaconda prompt within the equity-tracker repository, the script can now be run with `python household_proximity_indicator.py`. Ensure that the equity_tracker conda environment is activated. 


### Output
This script will produce a file in the local working directory titled "household_proximity_indicator.csv." This file provides the total number of households within 1/2 mile of HCT stations ("households_in_buffer") for 6 equity groups and 6 transit submodes. The results also include the total number of households ("total_households") within the equity groups to allow a measure of percent of households within the proximity of HCT stations ("household_shares_in_buffer").


























































